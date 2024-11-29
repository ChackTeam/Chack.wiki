## 목차
1. [개발 환경 설정](#개발-환경-설정)
2. [프로젝트 설정](#프로젝트-설정)
3. [빌드 프로세스](#빌드-프로세스)
4. [배포 프로세스](#배포-프로세스)
5. [문제 해결](#문제-해결)

## 개발 환경 설정

### 필수 설치 항목
```bash
# Flutter SDK 설치
flutter --version  # 3.4.3 이상 필요

# iOS 개발을 위한 설정
xcode-select --install
sudo xcodebuild -license

# Android 개발을 위한 설정
# Android Studio 및 SDK 설치
```

### 환경 검증
```bash
# Flutter 환경 검사
flutter doctor
```

## 프로젝트 설정

### 1. 의존성 설치
```bash
# 패키지 설치
flutter pub get

# iOS 의존성 설치
cd ios && pod install && cd ..
```

### 2. 환경변수 설정
```bash
# .env 파일 생성
cp .env.example .env

# 필수 환경변수
LIBRARY_API_KEY=your_key
VWORLD_API_KEY=your_key
```

### 3. Firebase 설정

#### Android
```bash
# google-services.json 파일을 다음 위치에 복사
android/app/google-services.json
```

#### iOS
```bash
# GoogleService-Info.plist 파일을 다음 위치에 복사
ios/Runner/GoogleService-Info.plist
```

## 빌드 프로세스

### Debug 빌드

```bash
# Debug APK 생성 (Android)
flutter build apk --debug

# Debug IPA 생성 (iOS)
flutter build ios --debug

# 디버그 번들 생성 위치
# Android: build/app/outputs/flutter-apk/app-debug.apk
# iOS: build/ios/iphonesimulator/Runner.app
```

### Release 빌드

#### Android
```bash
# Release APK 생성
flutter build apk --release

# App Bundle 생성 (Play Store 배포용)
flutter build appbundle
```

#### iOS
```bash
# Release Archive 생성
flutter build ipa

# 또는 Xcode에서 빌드
cd ios
xcodebuild -workspace Runner.xcworkspace -scheme Runner -configuration Release clean archive -archivePath build/Runner.xcarchive
```

### 빌드 최적화

```bash
# 앱 크기 분석
flutter build apk --analyze-size

# 트리 쉐이킹 활성화
flutter build apk --release --tree-shake-icons

# 특정 아키텍처만 빌드
flutter build apk --release --target-platform android-arm64
```

## 배포 프로세스

### Android 배포

1. Play Store 배포 준비
```bash
# 키스토어 생성
keytool -genkey -v -keystore upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload

# key.properties 설정
android/key.properties 파일 생성
```

2. 버전 업데이트
```bash
# pubspec.yaml 수정
version: 1.0.0+1  # <버전명>+<빌드번호>
```

### iOS 배포

1. App Store Connect 설정
```bash
# 인증서 및 프로비저닝 프로파일 설정
open ios/Runner.xcworkspace
```

2. 배포 준비
```bash
# iOS 빌드
flutter build ipa

# 또는 Xcode에서 Archive
Product > Archive
```

## 자동화된 빌드 스크립트

### build.sh
```bash
#!/bin/bash

# 환경 변수 로드
source .env

# 의존성 업데이트
flutter pub get
cd ios && pod install && cd ..

# 빌드 타입 확인
BUILD_TYPE=$1
PLATFORM=$2

case $PLATFORM in
  "android")
    case $BUILD_TYPE in
      "debug")
        flutter build apk --debug
        ;;
      "release")
        flutter build appbundle
        ;;
    esac
    ;;
  "ios")
    case $BUILD_TYPE in
      "debug")
        flutter build ios --debug --no-codesign
        ;;
      "release")
        flutter build ipa
        ;;
    esac
    ;;
esac
```

## 문제 해결

### 일반적인 빌드 에러

1. Pods 관련 에러 (iOS)
```bash
# Pods 초기화
cd ios
pod deintegrate
pod cache clean --all
pod install
```

2. Gradle 에러 (Android)
```bash
# Gradle 캐시 정리
cd android
./gradlew clean
cd ..
flutter clean
```

3. 빌드 캐시 문제
```bash
# Flutter 클린 빌드
flutter clean
flutter pub get
```

### 성능 최적화

1. 릴리즈 모드 성능 분석
```bash
# 성능 프로파일링
flutter run --profile

# 메모리 사용량 분석
flutter run --release --dump-app-size
```

2. 앱 크기 최적화
- 사용하지 않는 에셋 제거
- 이미지 최적화
- 코드 축소 활성화

## 배포 체크리스트

### 릴리즈 전 확인사항

1. 버전 관리
- pubspec.yaml 버전 업데이트
- 변경사항 문서화

2. 환경 설정
- Firebase 설정 확인
- API 키 검증
- 환경변수 설정

3. 테스트
- 단위 테스트 실행
- 통합 테스트 확인
- UI 테스트 수행

4. 성능
- 메모리 누수 확인
- 배터리 소비 테스트
- 네트워크 요청 최적화

## 유용한 팁

1. 디버그 키스토어 관리
```bash
# 디버그 키스토어 백업
cp ~/.android/debug.keystore ./debug.keystore.backup
```

2. 빌드 번호 자동화
```bash
# 빌드 번호 자동 증가 스크립트
agvtool next-version -all
```

3. 배포 자동화
- Fastlane 설정
- CI/CD 파이프라인 구성
- 자동 버전 관리