# 프로젝트 사용 OpenAPI 가이드

## 목차
1. [개요](#개요)
2. [VWORLD API](#vworld-api)
3. [NAVER 책 검색 API](#naver-책-검색-api)
4. [도서관 정보나루 API](#도서관-정보나루-api)
5. [에러 처리 가이드](#에러-처리-가이드)

## 개요
본 문서는 프로젝트에서 사용된 외부 OpenAPI들의 사용 방법과 주의사항을 설명합니다.

## VWORLD API

### 기본 정보
- **API 제공자**: 국토교통부
- **사용 목적**: 지도 및 주소 정보 제공
- **API 문서**: [VWORLD API 문서 링크]
- **Base URL**: `http://api.vworld.kr/`

### 인증 정보
```plaintext
API KEY 발급 방법:
1. VWORLD 회원가입
2. API 키 신청
3. 사용 승인 후 키 발급
```

### 주요 사용 엔드포인트
1. 주소 검색 API
   - 엔드포인트: `/req/address`
   - HTTP 메서드: GET
   - 주요 파라미터:
     - `service`: [파라미터 설명]
     - `request`: [파라미터 설명]
     - `format`: [파라미터 설명]

### 사용 예시
```javascript
const response = await fetch(`${BASE_URL}?service=${SERVICE}&request=${REQUEST}`);
```

## NAVER 책 검색 API

### 기본 정보
- **API 제공자**: NAVER
- **사용 목적**: 도서 정보 검색
- **API 문서**: [NAVER 개발자 센터 링크]
- **Base URL**: `https://openapi.naver.com/v1/search/book`

### 인증 정보
```plaintext
필요한 인증 정보:
- Client ID
- Client Secret
```

### 주요 헤더
```plaintext
X-Naver-Client-Id: [클라이언트 ID]
X-Naver-Client-Secret: [시크릿 키]
```

### 사용 예시
```javascript
const headers = {
  'X-Naver-Client-Id': process.env.NAVER_CLIENT_ID,
  'X-Naver-Client-Secret': process.env.NAVER_CLIENT_SECRET
};
```

## 도서관 정보나루 API

### 기본 정보
- **API 제공자**: 국립중앙도서관
- **사용 목적**: 도서관 정보 및 도서 대출 정보 조회
- **API 문서**: [도서관 정보나루 API 문서 링크]
- **Base URL**: `https://data4library.kr/api`

### 인증 정보
```plaintext
API KEY 발급 방법:
1. 도서관 정보나루 회원가입
2. API 키 신청 및 발급
```

### 주요 엔드포인트
1. 도서관 정보 조회
   - 엔드포인트: `/libSrch`
   - 응답 형식: XML/JSON
   
2. 도서 대출 정보 조회
   - 엔드포인트: `/loanItemSrch`
   - 응답 형식: XML/JSON

## 에러 처리 가이드

### 공통 에러 코드
- 400: 잘못된 요청
- 401: 인증 실패
- 429: 요청 한도 초과
- 500: 서버 에러

### API별 특이사항
1. VWORLD
   - [특이사항 기재]
   
2. NAVER 책 검색
   - [특이사항 기재]
   
3. 도서관 정보나루
   - [특이사항 기재]