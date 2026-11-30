# 입결 지도 (Android)

웹앱(app/src/main/assets/index.html)을 WebView로 감싼 안드로이드 앱이에요.

## GitHub에서 APK 만들기 (PC 없이 가능)
1. GitHub에 새 저장소를 만들고 이 폴더의 파일을 모두 올려요(.github 폴더 포함).
2. 올리면 Actions 탭에서 "Build APK"가 자동으로 돌아가요(3~5분).
3. 끝난 실행을 눌러 아래 Artifacts의 `ipgyeol-map-apk`를 받아 압축을 풀면 `app-debug.apk`가 나와요.
4. 휴대폰에서 APK를 열어 설치해요(출처를 알 수 없는 앱 허용 필요).

## Android Studio로 만들기
폴더를 열고 Build > Build APK(s).

## 앱 내용 고치기
`app/src/main/assets/index.html`만 바꾸고 다시 빌드하면 돼요.
