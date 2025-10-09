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

    ![uv](https://github.com/astral-sh/uv/assets/1309177/629e59c0-9c6e-4013-9ad4-adb2bcf5080d#only-light)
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

1. Python versions 관리 관련
    - `uv python install`: Python 다운로드
    - `uv python list`: 사용 가능한 Python version 확인
    - `uv python find`: 다운로드 가능한 Python version 확인
    - `uv python pin`: 현재 프로젝트를 특정 Python version만 사용하도록 고정
    - `uv python uninstall`: Python version 제거

2. Py scripts 관련
    - `uv run [script_file.py]`: Script 실행 **가상환경을 activate하지 않아도 자동으로 가상환경에서 실행**
    > 추가로 구성되어있는 가상환경 python version, packages 없다면 환경구성을 위해 자동으로 다운로드!! ➡ ⚠ 주의! 단 `pyproject.toml`, `uv.lock`이 작성되어져 있는 경우에만 자동으로 다운로드
    - `uv add --script [script_file.py]`: 해당 [script_file.py]을 분석하여 script에 사용된 패키지를 자동으로 추출하고 설치하는 기능!!
    - `uv add --script [script_file.py]`: 해당 [script_file.py]을 분석하여 script에 사용된 패키지를 자동으로 추출하여 dependency에서 제거!!

3. Project 관리 관련
    - `uv init`: 현재 위치하고 있는 곳에서 Python project 생성 ➡ `pyproject.toml`, `README.md`, `.python-version`, `main.py`, `.gitignore`, `.git` 등이 설치된다.(경우에 따라 다름)
    >* `pyproject.toml`: project에서 사용하는 dependency package를 사람이 읽기 쉽게 작성해 놓은 파일. 해당 파일로 프로젝트 패키지 의존성을 관리한다.
    >* `uv.lock`: project에서 사용하는 dependency package를 컴퓨터가 읽기 쉽게 작성해 놓은 파일. 해당 파일로 프로젝트 패키지 의존성을 관리한다.
    >* `python-version`: 해당 project에서 사용하는 python version이 작성되어져있다. 해당 파일에 작성되어져있는 python version을 변경하면 쉽게 project 가상환경 python version을 변경할 수 있다.
    >* `uv run main.py`: 일반적으로 `uv init`을 통해 첫 프로젝트 파일을 만들고 주어져있는 `main.py`를 `uv run main.py`를 통해 실행하게 된다면, 자동으로 default python version이 설치되고 이에 따른 가상환경도 자동으로 설치하게 된다.
    - `uv init /path/project_name`: path에 project_name을 만들고 python project 생성
    - `uv add [packages name]`: project에서 사용하는 packages를 `pyproject.toml`과 `uv.lock`에 자동으로 작성하고 가상환경에 설치한다.
    - `uv pip install [packages name]`: project에서 dependency에 추가하고 싶지 않고 임시로 확인하기 위해서 설치하는 패키지를 해당방법으로 설치한다면 의존성관리파일의 추가되지 않고 설치가능하다.
    - `uv sync`: 새로운 local에서 project에서 사용한 환경을 자동으로 구축하고 싶을 때 해당 명령어를 통해 `uv.lock`과 `pyproject.toml` 파일의 작성되어져 있는 내용을 기반으로 환경을 구성한다. 일반적으로 `uv.lock`과 `pyproject.toml`이 있고 새로운 환경에서 `uv run script.py`을 실행하면 `uv sync`가 실행된 후 script가 실행되므로 직접 명령어를 작성하는 경우는 적다.
    - `uv lock`: `uv.lock`파일을 생성하는 명령어 일반적으로 `uv add [package_name]`을 통해 자동으로 생성되므로 해당 명령어를 사용할 일이 적다.
    - `uv venv`: 새로운 가상환경을 생성한다. `uv run main.py`를 통해 일반적으로 자동으로 생성되므로 사용할 일이 적다

4. pip cli tool & uv pip interface etc ...
    - 그 외에 일반적인 pip 명령어는 앞에 uv를 붙여서 실행하면 uv 환경에서 pip 명령어를 실행할 수 있다.
    >* ex.) `uv pip list`: project 가상환경안에 설치되어진 패키지 목록 확인(dependency 파일의 작성된 패키지외에 local에서 사용하려고 설치한 package모두 볼 수 있다.)
    >* ex2.) `uv pip freeze`: project 가상환경안에 설치되어진 패키지의 목록과 버전을 확인 가능

    - `uvx` or `uv tool run`: 임시 환경에서 python cli tool들을 실행한다. 즉 설치하지 않는다. `ruff`, `black`, `pytest` etc...
    - `uv tool install`: 프로젝트 의존성과는 별개로 전역/유저 단위로 설치 하는 명령어


## **5.Quick Start Guides🚀**

1. `uv init nlp_project`: project directory 생성
2. `cd ./nlp_project`: 경로 변경
3. `uv run main.py`: 예제 파일 실행
>* `python main.py`과의 차이는 `uv run main.py`로 실행하면 가상환경 안에서 script를 실행하지 않아도 알아서 가상환경 상에서 실행을 하지만, `python main.py`는 가상환경을 활성화(`source /nlp_project/.venv/bin/activate) 하고 실행을 해야한다는 점에 있다.
4. `uv add [필요한 패키지1] [필요한 패키지2]`: project에 필요한 package 설치

4-1. `uv add -r requirements.txt`: `requirements.txt`파일을 통한 package 설치도 가능


## Reference.
[uv docs](https://docs.astral.sh/uv/)


 
