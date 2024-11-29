# Flutter 프로젝트 사용 가이드

## 시작하기

### 1. 프로젝트 설정
```bash
# 의존성 설치
flutter pub get

# Firebase 설정
firebase init

# 환경변수 설정
# .env 파일 생성
LIBRARY_API_KEY=your_library_api_key
VWORLD_API_KEY=your_vworld_api_key
```

## 아키텍처 개요

프로젝트는 서비스 기반 아키텍처를 사용하며, 각 기능은 독립적인 서비스로 구현되어 있습니다.

### 핵심 서비스
1. 인증 (AuthService)
2. 위치 (LocationService)
3. 독서 통계 (StatisticsService)
4. 도서 추천 (RecommendedBooksService)
5. 알림 (NotificationService)

## 주요 기능 구현 가이드

### 1. 인증 구현
```dart
// 로그인 화면에서
final authService = AuthService();

// 이메일 로그인
try {
  await authService.signInWithEmail(
    email: email,
    password: password
  );
} catch (e) {
  // 에러 처리
}

// 구글 로그인
try {
  await authService.signInWithGoogle();
} catch (e) {
  // 에러 처리
}
```

### 2. 위치 기반 기능 구현
```dart
// 위치 서비스 초기화
final locationService = LocationService();

// 현재 위치 가져오기
try {
  final position = await locationService.getCurrentLocation();
  // 위치 기반 기능 구현
} catch (e) {
  // 에러 처리
}
```

### 3. 독서 시간 추적
```dart
final readingTimeService = BookReadingTimeService();

// 독서 시간 업데이트
await readingTimeService.updateReadingTime(
  userId: userId,
  isbn: book.isbn,
  elapsedSeconds: elapsedSeconds,
);

// 독서 통계 확인
final statistics = StatisticsService();
final todayReading = statistics.getTodayReadingStream(userId);
```

## 데이터 캐싱 전략

### 1. 도서 정보 캐싱
```dart
final cacheService = BookCacheService();

// 캐시된 도서 확인
final cachedBooks = await cacheService.getCachedBooks(ageGroup);

// 새로운 데이터 캐싱
await cacheService.cacheBooks(ageGroup, books);
```

### 2. 위치 정보 캐싱
- 캐시 유효 기간: 10분
- 거리 임계값: 10m
- 자동 갱신 구현됨

## 알림 시스템 사용

### 1. 알림 초기화
```dart
await NotificationService.initialize();
```

### 2. 알림 전송
```dart
// 독서 완료 알림
await NotificationService.showReadingCompleteNotification(
  elapsedSeconds
);

// 휴식 시간 알림
await NotificationService.showBreakCompleteNotification();
```

## 성능 최적화 가이드

### 1. 데이터 로딩
- 페이지네이션 구현
- 캐싱 활용
- 불필요한 네트워크 요청 최소화

```dart
// 추천 도서 로딩 예시
final books = await recommendedBooksService.fetchRecommendedBooks(
  age,
  pageSize: 10,
  page: currentPage,
);
```

### 2. 리소스 관리
```dart
// 서비스 정리
@override
void dispose() {
  locationService.dispose();
  bookCacheService.dispose();
  super.dispose();
}
```

## 에러 처리 가이드

### 1. 네트워크 에러
```dart
try {
  final result = await networkCall();
} on TimeoutException {
  // 타임아웃 처리
} on SocketException {
  // 네트워크 연결 오류 처리
} catch (e) {
  // 기타 에러 처리
}
```

### 2. 위치 서비스 에러
```dart
try {
  final location = await locationService.getCurrentLocation();
} catch (e) {
  // 기본 위치(서울시청) 사용
  handleLocationError(e);
}
```

## 테스트 및 디버깅

### 1. 로그 확인
```dart
final logger = Logger();
logger.d('디버그 메시지');
logger.i('정보 메시지');
logger.e('에러 메시지');
```

### 2. Firebase 디버깅
- Firebase Console에서 실시간 로그 확인
- Authentication 상태 모니터링
- Firestore 데이터 검증

## 배포 체크리스트

1. 환경변수 확인
   - API 키 설정
   - Firebase 설정

2. 권한 설정
   - 위치 권한
   - 알림 권한
   - 저장소 권한

3. 성능 테스트
   - 메모리 누수 체크
   - 배터리 소비 확인
   - 네트워크 사용량 확인

## 문제 해결 가이드

### 자주 발생하는 문제

1. 위치 서비스 불안정
   - 권한 재확인
   - GPS 활성화 확인
   - 캐시된 위치 사용

2. 동기화 문제
   - Firestore 트랜잭션 사용
   - 낙관적 업데이트 구현
   - 오프라인 지원 확인

3. 메모리 문제
   - 이미지 캐싱 최적화
   - 불필요한 리소스 해제
   - 페이지네이션 구현

## 주의사항

1. Firebase 사용
   - 읽기/쓰기 할당량 주의
   - 인증 상태 관리
   - 오프라인 지원 구현

2. 위치 서비스
   - 배터리 소모 최적화
   - 권한 처리 주의
   - 오차 범위 고려

3. 캐시 관리
   - 정기적인 캐시 정리
   - 만료 시간 설정
   - 메모리 사용량 모니터링