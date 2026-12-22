# tennis-hawkeye releases (공개 APK 배포 전용)

이 저장소는 **테니스 호크아이 Android APK 배포 전용**입니다. 소스 코드는 포함하지 않습니다.

- 소스 저장소: https://github.com/brian9210-sudo/tennis-hawkeye (비공개)
- 최신 APK: 이 저장소의 [Releases](https://github.com/brian9210-sudo/tennis-hawkeye-releases/releases/latest) 에서 받을 수 있습니다.
- `version.json`: 앱이 새 버전을 확인할 때 읽는 파일입니다. (`version`, `tag`, `apk`, `apk_url`, `size`, `sha256`, `published_at`, `html_url`)

## 앱 내 업데이트

테니스 호크아이 앱은 시작할 때 이 저장소의 최신 릴리즈(GitHub API `releases/latest`, 실패 시 `version.json`)를 확인하고,
새 버전이 있으면 준비 화면 상단과 설정 화면에 **새 버전 vX.X.X 업데이트** 버튼을 보여 줍니다.
버튼을 누르면 APK를 내려받아 Android 설치 확인 창을 띄웁니다.

## 배포 방법

`brian9210-sudo/tennis-hawkeye` 저장소의 GitHub Actions `Build Android APK` 워크플로가
`master`에 푸시될 때마다 APK를 빌드해 이 저장소의 Releases(`vX.Y.Z` 태그)와 `version.json`으로 자동 업로드합니다.
