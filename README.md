# PlayCanvas Addon Toolkit

이 저장소는 **PlayCanvas** 개발 워크플로우를 가속화하고 반복적인 작업을 자동화하기 위한 도구들의 모음입니다.

두 개의 독립적인 프로젝트가 `subtree`를 통해 통합되어 있으며, 각각 **머티리얼(Material) 동기화**와 **스크립트(Script) 일괄 배포**를 담당합니다.

## 📂 포함된 도구 (Tools Included)

이 저장소는 다음과 같은 두 가지 주요 도구로 구성되어 있습니다.

| 도구 이름 | 주요 기능 | 기술 스택 | 경로 |
| :--- | :--- | :--- | :--- |
| **Material Share** | 여러 프로젝트 간 머티리얼 속성(Texture, Reflectivity 등) 동기화 | Go, Playwright, Tampermonkey | `playcanvas-material-share/` |
| **Script Share** | 공통 스크립트 파일을 수십 개의 프로젝트에 한 번에 배포 | Go, pcsync (Official CLI) | `playcanvas-script-share/` |

-----

## 1\. PlayCanvas Material Share

> **"머티리얼 속성 하나를 바꿀 때마다 모든 프로젝트를 열어서 수정해야 하나요?"**

이 도구는 이러한 단순 반복 작업을 자동화합니다. 브라우저 확장 프로그램(Tampermonkey)과 로컬 자동화 서버(Go + Playwright)를 연결하여 작동합니다.

### 💡 주요 기능

  * **Tampermonkey UI:** PlayCanvas 에디터 내에 "Sync Material" 버튼을 추가하여 현재 머티리얼 데이터를 캡처합니다.
  * **자동 동기화:** 캡처된 데이터를 바탕으로 로컬 서버가 다른 프로젝트의 URL을 순회하며 머티리얼 속성과 텍스처를 자동으로 업데이트합니다.
  * **이름 기반 매칭:** 소스 프로젝트와 타겟 프로젝트 간에 동일한 이름(Name)을 가진 머티리얼과 텍스처를 찾아 동기화합니다.

👉 **자세한 설치 및 사용법은 [playcanvas-material-share/README.md](https://www.google.com/search?q=./playcanvas-material-share/README.md)를 참고하세요.**

-----

## 2\. PlayCanvas Script Share

> **"같은 스크립트를 여러 프로젝트에서 사용하는데, 업데이트할 때마다 복사/붙여넣기가 너무 힘듭니다."**

이 도구는 공식 `pcsync` 유틸리티를 래핑하여, 하나의 소스 폴더(Source Folder)에 있는 스크립트를 설정된 모든 프로젝트에 일괄적으로 Push 합니다.

### 💡 주요 기능

  * **다중 프로젝트 관리:** `Configs` 폴더에 프로젝트별 ID만 넣어두면, 수십 개의 프로젝트를 한 번에 관리할 수 있습니다.
  * **자동 설정 병합:** 전역 API Key 설정과 프로젝트별 설정을 자동으로 병합하여 `pcsync`를 실행합니다.
  * **버전 관리 용이성:** 로컬 폴더 하나만 관리하면 모든 PlayCanvas 프로젝트가 최신 코드를 유지할 수 있습니다.

👉 **자세한 설치 및 사용법은 [playcanvas-script-share/README.md](https://www.google.com/search?q=./playcanvas-script-share/README.md)를 참고하세요.**

-----

## 🚀 시작하기 (Getting Started)

이 통합 저장소를 로컬에 복제하려면 다음 명령어를 사용하세요.

```bash
git clone https://github.com/your-username/playcanvas-automation-toolkit.git
cd playcanvas-automation-toolkit
```

각 도구는 독립적인 의존성(Dependency)을 가지고 있습니다. 사용하려는 도구의 폴더로 이동하여 개별 설정을 진행해야 합니다.

### Material Share 실행 예시

```bash
cd playcanvas-material-share
go mod tidy
go run main.go
# 이후 Tampermonkey 스크립트 설치 필요
```

### Script Share 실행 예시

```bash
cd playcanvas-script-share
# Configs 폴더 설정 및 pcsync 설치 필요
# Windows의 경우 제공된 sync.exe 실행
```

-----

## ⚠️ 주의사항 (Disclaimer)

  * **API Rate Limit:** PlayCanvas API 호출 제한을 준수하기 위해 동시성(Concurrency) 처리는 제한되어 있으며 순차적으로 실행됩니다.
  * **보안:** `auth.json` (세션 정보)이나 `.pcconfig` (API Key) 파일이 유출되지 않도록 주의하세요. 이 파일들은 `.gitignore`에 포함되어야 합니다.
  * **책임:** 이 도구들은 자동화된 브라우저 조작 및 파일 덮어쓰기를 수행합니다. 중요한 프로젝트에 적용하기 전에 반드시 백업을 수행하거나 테스트 프로젝트에서 검증하세요.

-----

## 🤝 기여 (Contributing)

버그 제보나 기능 개선 요청은 Issue를 등록해주시거나 Pull Request를 보내주세요. 각 서브트리(Subtree)에 대한 변경 사항은 해당 폴더 내에서 진행해 주시면 감사하겠습니다.
