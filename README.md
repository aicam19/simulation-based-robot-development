# 시뮬레이션 기반 로봇 개발 방법 — 예제 묶음

전자책 『시뮬레이션 기반 로봇 개발 방법 1권 — 창고와 피킹 AMR 을 코드로 구축하고 원격 조작으로 작업 완수하기』(류홍근, 유페이퍼)의 예제 묶음을 배포하는 곳입니다.

예제 묶음은 책을 구매하신 분께 제공합니다. 압축 파일에 암호가 걸려 있으며, **암호는 책의 부록 D 에 있습니다.**

## 받는 방법

1. 이 저장소의 [Releases](https://github.com/aicam19/simulation-based-robot-development/releases) 를 엽니다.
2. **Assets** 목록에서 이름이 `vol1-v` 로 시작하는 zip 파일을 다운로드합니다.

> **`Source code (zip)` 와 `Source code (tar.gz)` 는 예제 묶음이 아닙니다.** GitHub 가 자동으로 붙이는 파일이며, 이 안내문만 들어 있습니다.

## 압축을 푸는 방법

Ubuntu 22.04 에서 압축 파일을 다운로드한 폴더로 이동한 뒤 실행합니다.

```bash
sudo apt install p7zip-full        # 처음 한 번만
7z x vol1-v<버전>.zip -o$HOME       # <버전> 은 받은 파일 이름에 맞춘다. 암호를 물으면 책의 부록 D 에 있는 암호를 입력한다
```

홈 폴더에 `~/MoMa_ws` 가 생성됩니다. 이후 실습은 책의 2.3절부터 이어집니다.

Ubuntu 기본 `unzip` 으로는 풀리지 않습니다. 압축 파일이 AES-256 으로 암호화되어 있기 때문입니다.

## 묶음에 포함된 것

- 실습 씬과 로봇 조립본(Assets 를 참조하는 USD 파일)
- 시뮬레이터 · ROS2 제어 스택 컨테이너의 Dockerfile 과 compose 파일
- 씬 구축 · 로봇 조립 · ROS2 연결 · 판정 스크립트
- 키보드로 로봇 팔을 움직이는 노드와 RViz 설정

**Isaac Sim 컨테이너 이미지와 NVIDIA Assets 팩은 포함되어 있지 않습니다.** NVIDIA 라이선스 대상이라 직접 받아야 하며, 방법은 책의 2장과 5.2절에 있습니다.

## 기준 환경

Ubuntu 22.04 · Isaac Sim 5.1.0 · ROS2 Humble · NVIDIA 드라이버 580 브랜치. 준비물은 책의 0.4절에 있습니다.

## 이용 조건

예제 묶음은 묶음 안의 `LICENSE`(BSD-3-Clause)를 따릅니다. 책 본문의 이용 조건은 책의 판권에, 제3자 Assets 의 출처는 부록 D 에 있습니다.
