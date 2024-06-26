<p align="center"><img src="https://github.com/peunsu/MRSLauncher/blob/master/app/assets/images/Icon.png?raw=true" width="150px" height="150px" alt="mystic red space"></p>

<h1 align="center">Java 관리</h1>

<p align="center">Java 실행 파일, RAM 할당량, JVM 인수 설정을 커스터마이징하세요.</p>

<p align="center"><img src="https://i.imgur.com/lKIApi9.png" alt="Java Settings"></p>
<p align="center"><em>Java 관리 화면. 설정 메뉴에서 들어갈 수 있어요.</em></p>

---

런처에서 Java 설정을 조정할 수 있어요. Java 관리 탭에서 간단한 설정부터 고급 설정까지 모두 관리해보세요.

---

## 런처가 알아서 다 해드려요

런처는 실행할 때마다 선택된 Java 실행 파일을 검증해요. 만약 유효한 Java 버전이 선택되지 않았다면 컴퓨터가 유효한 버전을 스캔하기 시작해요. 유효한 버전이 설치되어 있지 않으면 게임이 실행되지 않아요. 마인크래프트 버전 1.16.5 이하에서는 Java 8을, 버전 1.17 이상에서는 Java 17이 필요해요.

#### Java 자동 설치

런처가 유효한 버전의 Java를 찾지 못하면 자동으로 설치하는 옵션을 제공해요. 런처는 `.mrslauncher/runtime/x64`에 Java를 다운로드하고, 런처 실행 시에만 사용돼요. **이 방법으로 Java를 설치하는 것을 권장해요.**

<img src="https://i.imgur.com/YqbEd2C.png" width="75%" height="75%" alt="Automatic Java Install">

#### Java 수동 설치

런처에서 제공하는 방법 대신 직접 Java를 설치하려면 아래 방법을 따르세요.

* Java 8 x64 다운로드 (마인크래프트 버전 1.16.5 이하)
  * Windows/macOS
     * [Oracle](https://www.oracle.com/java/technologies/downloads/#java8)에서 다운로드
     * Windows: Windows x64 (`jre-8uVERSION-windows-x64.exe`)
     * macOS: Mac OS X x64	(`jre-8uVERSION-macosx-x64.dmg`)
  * Linux:
    * OpenJDK (권장): `$ sudo apt-get install openjdk-8-jre`
    * Oracle: [설명서](https://java.com/en/download/help/linux_x64_install.xml)
* Java 17 x64 다운로드 (마인크래프트 버전 1.17 이상)
  * Windows/macOS
     * [Oracle](https://www.oracle.com/java/technologies/downloads/#java17)에서 다운로드
     * Windows: Windows x64 (`jdk-17_windows-x64_bin.exe`)
     * macOS: Mac OS X x64	(`jdk-17_macos-x64_bin.dmg`)
  * Linux:
    * OpenJDK (권장): `$ sudo apt-get install openjdk-17-jdk`
    * Oracle: [설명서](https://java.com/en/download/help/linux_x64_install.xml)
* 프로그램 화면의 지시에 따르세요.
* 게임을 재실행하면 런처가 설치된 자바를 자동으로 탐색해요. 자동으로 자바가 감지되지 않는다면 직접 자바 실행 파일을 설정하세요.

<img src="https://i.imgur.com/ULTPlew.png" width="75%" height="75%" alt="Manual Java Install">

---

## Java 관리

### 최대/최소 RAM 조절

RAM 할당량은 슬라이더를 원하는 값으로 이동하여 쉽게 조절할 수 있어요. 0.5GB 단위로 값을 조절할 수 있어요.

<img src="https://i.imgur.com/jSskdiV.gif" width="75%" height="75%" alt="RAM Sliders">

#### 기술적 참고 사항
* 최소 4GB의 RAM을 할당해야 원활하게 실행돼요.
* **최솟값과 최댓값을 똑같이 설정하는 것을 권장해요.**
  * JVM이 메모리 사용률을 추적하며 힙 사이즈를 조절하는 것은 비용이 많이 발생하며 랜덤 렉 스파이크를 발생시킬 수 있어요.
* 전체 RAM의 1/2 이상 할당하지 마세요.
* 슬라이더는 할당한 RAM의 양에 따라 색깔이 변해요.
  * 초록색: 전체 RAM의 1/4 미만
  * 노란색: 전체 RAM의 1/4 이상
  * 빨간색: 전체 RAM의 1/2 이상
* 최소 RAM 할당량은 아래와 같이 설정돼요.
  * 전체 RAM < 6GB : 2G
  * 전체 RAM ≥ 6GB : 3G
* 최대 RAM 할당량은 아래와 같이 설정돼요.
  * 전체 RAM ≤ 16GB : (전체 RAM) - (OS 1GB) - (RAM 4GB 당 1GB)
  * 전체 RAM > 16GB : (전체 RAM) - (OS 1GB) - (16GB 초과인 RAM에 대하여 8GB 당 1GB) - (RAM 4GB 당 1GB)

---

### Java 실행 파일 변경

* **파일 선택**을 누르세요.
* 사용하고자 하는 JRE/JDK를 찾으세요.
* 실행 파일을 선택하세요.
  * Windows: `bin\javaw.exe`
  * macOS/Linux: `bin/java`

<img src="https://i.imgur.com/t0j9iOp.png" width="75%" height="75%" alt="Java Executable">

---

### JVM 인수 설정

고급 사용자를 위한 설정이예요. 여기에서는 `-Xmx` 또는 `-Xms` 인수를 사용하면 안돼요. 메모리 할당량은 위쪽의 슬라이더를 이용해서 조절하세요.

<img src="https://i.imgur.com/vO2eWku.png" width="75%" height="75%" alt="JVM Arguments">

사용 가능한 인수:
* Java 8
  * [Windows](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/java.html)
  * [macOS/Linux](https://docs.oracle.com/javase/8/docs/technotes/tools/unix/java.html)
* [Java 17](https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html#extra-options-for-java)