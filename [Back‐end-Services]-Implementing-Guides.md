# Cloud Functions Implementing Guides

## 목차
1. [개요](#개요)
2. [기능 구성](#기능-구성)
3. [외부 API 연동](#외부-api-연동)
4. [주요 기능 설명](#주요-기능-설명)
5. [에러 처리](#에러-처리)
6. [캐싱 전략](#캐싱-전략)

## 개요
본 프로젝트의 Cloud Functions는 도서 정보 수집 및 도서관 위치 검색 기능을 제공합니다. Firebase Functions를 기반으로 구현되었으며, 외부 API들과 연동하여 서비스를 제공합니다.

## 기능 구성

### 1. 인기 도서 수집 (fetchAndStoreHotBooks)
- **용도**: 연령대별 인기 도서 정보를 수집하여 Firestore에 저장
- **실행 주기**: 매주 월요일 업데이트
- **저장 위치**: `hotBooks` 컬렉션
- **연령대 구분**:
  - 영유아(0), 유아(6), 초등(8), 청소년(14)
  - 20대, 30대, 40대, 50대, 60세 이상

### 2. 도서관 검색 서비스 (LibraryService)
- **용도**: 사용자 위치 기반 가까운 도서관 검색
- **주요 기능**:
  - 도서관 검색
  - 도서 보유 여부 확인
  - 대출 가능 여부 확인

### 3. 지역 코드 관리 (RegionCodeMapper)
- **용도**: VWorld 지역 코드와 도서관 정보나루 지역 코드 간 매핑
- **기능**:
  - 지역 코드 변환
  - 유효성 검증
  - 캐싱 처리

## 외부 API 연동

### 1. 도서관 정보나루 API
- **Base URL**: `http://data4library.kr/api`
- **주요 엔드포인트**:
  - `/loanItemSrch`: 인기 대출 도서 검색
  - `/libSrchByBook`: ISBN 기반 도서관 검색
  - `/bookExist`: 도서관별 도서 보유/대출 가능 여부 확인
- **인증**: API 키 필요 (환경변수 `LIBRARY_API_KEY`)

### 2. VWorld API
- **Base URL**: `https://api.vworld.kr/req/data`
- **용도**: 좌표 기반 행정구역 정보 조회
- **주요 파라미터**:
  - `service`: "data"
  - `request`: "GetFeature"
  - `data`: "LT_C_ADSIGG_INFO"
- **인증**: API 키 필요 (환경변수 `VWORLD_API_KEY`)

## 주요 기능 설명

### 1. 인기 도서 수집 프로세스
```typescript
// 실행 예시
await fetchAndStoreHotBooks(process.env.LIBRARY_API_KEY);
```
- 7일간의 인기 도서 데이터 수집
- 연령대별로 각각 API 호출 및 데이터 저장
- 요청 간 5초 간격 유지 (API 부하 방지)

### 2. 도서관 검색 프로세스
```typescript
const library = await libraryService.findNearestLibraryWithBook(isbn, userLocation);
```
1. VWorld API로 사용자 위치의 행정구역 정보 조회
2. 행정구역 코드를 도서관 정보나루 코드로 변환
3. 해당 지역 내 도서관 검색
4. 거리 기준 정렬 및 도서 보유/대출 가능 여부 확인

## 에러 처리

### 1. API 타임아웃 설정
- VWorld API: 10초
- 도서관 정보나루 API: 
  - 도서관 검색: 50초
  - 도서 보유 확인: 3초

### 2. 실패 시 대체 로직
- 시군구 검색 실패 시 광역시도 전체 검색
- 캐시된 지역 코드 활용

## 캐싱 전략

### 1. 지역 코드 캐싱
- **유효 기간**: 30분
- **거리 기준**: 100m 이내 동일 위치로 간주
- **캐시 조건**: 
  - 시간 유효성
  - 위치 유효성

### 2. Firebase 초기화 캐싱
- 글로벌 변수로 Firebase 인스턴스 재사용
- 앱 시작 시 1회 초기화

## 환경 변수 설정
```plaintext
LIBRARY_API_KEY=도서관 정보나루 API 키
VWORLD_API_KEY=VWorld API 키
```

## 배포 및 업데이트
1. 환경 변수 설정 확인
2. Firebase Functions 배포
   ```bash
   firebase deploy --only functions
   ```
3. 로그 모니터링
   ```bash
   firebase functions:log
   ```