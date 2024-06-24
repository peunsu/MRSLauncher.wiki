<p align="center"><img src="https://github.com/peunsu/MRSLauncher/blob/master/app/assets/images/Icon.png?raw=true" width="150px" height="150px" alt="mystic red space"></p>

<h1 align="center">MRS Launcher Wiki</h1>

<p align="center">MRS 런처 사용자를 위한 도움말을 제공해드려요.</p>

<h3 align="center">본 위키의 내용은 <a href="https://github.com/dscalzi/HeliosLauncher">Helios Launcher</a> 위키의 번역본입니다.</h3>

## 위키 목차

* [다운로드 및 설치](../wiki/Download-and-Install)
* [모드 관리](../wiki/Mod-Management)
* [Java 관리](../wiki/Java-Management)
* [자동 업데이트](../wiki/Auto-Updates)

## 왜 커스텀 런처를 사용해야 하나요?

MRS 런처는 모드 서버 운영자가 간편하게 클라이언트 업데이트를 배포할 수 있도록 도와줘요.

## 런처 데이터 폴더

모든 게임 파일은 데이터 폴더에 저장돼요. 런처 설정에서 폴더 위치를 바꿀 수 있어요.

#### 기본값

* **Windows** `AppData/Roaming/.mrslauncher/`
* **macOS** `~/Library/Application Support/.mrslauncher/`
* **Linux** `/home/.mrslauncher/`

스크린샷과 월드 세이브 파일은 서버 설정에 맞는 인스턴스 폴더에 저장돼요.
`.mrslauncher/instances/{SERVER}`

---

런처 설정 파일 (config.json, distribution.json)은 `userData` 폴더에 저장돼요.

* **Windows** `%APPDATA%/MRS Launcher`
* **macOS** `~/Library/Application Support/MRS Launcher`
* **Linux** `$XDG_CONFIG_HOME/MRS Launcher` or `~/.config/MRS Launcher`