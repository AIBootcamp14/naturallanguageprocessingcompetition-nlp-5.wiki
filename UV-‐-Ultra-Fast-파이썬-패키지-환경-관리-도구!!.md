# UV Guide


<br>


## **1. What is a UV?**
  최근 빠르게 주목받고 있는 Ultra Fast Package/환경 관리 도구로서 Astral에서 Rust로 개발되었다. `pip`, `virtualenv`, `pip-tools`, `poetry`의 기능들을 골고루 합쳐놓은 듯한 도구

<br>

## **2. UV 특징**

1. 가상환경 관리
    - `uv venv .venv` 명령어를 통해 초고속으로 가상환경 생성
    - `uv init` ➡ 새로운 프로젝트(Directory, pyproject.toml, main.py, .venv, README.md)까지 한 번에 생성
    - `uv run` ➡ `.venv` 안의 Python을 직접 실행(가상환경을 굳이 Activate 하지 않아도 됨!!)
2. 패키지 설치
    - `uv pip install [Package name]` ➡ `pip install [Package name]`보다 훨씬 훨씬 빠름(Rust 기반 + 캐시 활용)
    - `uv pip list`, `uv pip show` 등 `pip` sub command 대부분을 지원한다.
3. 의존성 관리
    - `uv lock` ➡ lock 파일 생성(재현 가능한 환경 자동 생성 및 입력 ➡ 따로 `requirements.txt`를 만들어서 관리할 필요가 없음)
    - `uv sync` ➡ lock 파일 기반으로 환경 동기화 가능 `uv.lock` 파일의 기입되어 있는 환경을 바로 구축
    - `pyproject.toml`과 연계해서 `poetry`처럼 프로젝트 의존성 관리 기능 
    > `uv.lock`은 내가 구성해 놓은 환경을 컴퓨터가 읽기 쉽게 만들어 놓은 파일, `pyproject.toml`은 내가 구성해 놓은 환경을 사람이 읽기 쉽게 만들어 놓은 파일
    - `python-version`에 작성되어져 있는 python version을 통해 쉽게 가상환경 python version 변경 가능
4. 속도
    - Rust로 짜여 있어서 설치/빌드 속도가 pip/poetry 대비 수십 배 빠르다.(**⚡Ultra Fast**)

<br>

## **3. How to install UV?**

1. On macOS and Linux
    - `curl -LsSf https://astral.sh/uv/install.sh | sh`

2. With pip
    - `pip install uv`

3. With pipx
    - `pipx install uv`

4. etc..
    - `brew install uv`, `pacman -S uv`, `powershell -c "irm https://astral.sh/uv/install.ps1 | iex"`

<br>

## **4. How to use UV?**

