### 🧬GitHub Process

**1. GitHub Repository 생성**

1. GitHub에서 새로운 레포지토리 생성
    - [[GitHub]](https://github.com/)에서 새로운 레포지토리를 생성한다.
    - 레포지토리 이름은 프로젝트와 관련된 이름을 사용하고, private 또는 public으로 설정한다.
2. **초기 설정**:
    - `README.md`, `.gitignore`, `LICENSE` 파일을 추가한다.

**2. 로컬 환경에 레포지토리 클론**

```bash
# 레포지토리 클론
git clone https://github.com/visvaden7/project_fandom_back.git
cd project_fandom_back

```

**3. 폴더 구조 설정 및 커밋**

[//]:# (- 클론한 레포지토리 안에서 위에서 설명한 폴더 구조를 설정하고, 초기 커밋을 진행한다.)
클로한 레포지토리 안에서, 모듈을 설치 시작한다.

```bash

# 라이브러리 설치
npm i

```

**4. 브랜치 전략 및 협업**

- **Main 브랜치 보호**: GitHub에서 main 브랜치를 보호하여, PR(Pull Request)을 통해서만 main 브랜치에 병합할 수 있도록 설정한다.
- **기능 브랜치**: 각 팀원은 자신의 기능별 브랜치에서 작업을 진행한다.   
  예를 들어, 새로운 기능 추가 시 `feature/positive-word-suggestion` 같은 브랜치를 만들어 작업할 수 있다.
- **Pull Request(PR)**: 작업이 완료되면 GitHub에서 PR을 생성해 리뷰를 요청하고, 다른 팀원의 검토를 받은 후 main 브랜치에 병합한다.

**5. 이슈 및 프로젝트 관리**

- **GitHub Issues**: 기능 추가, 버그 수정 등의 작업을 관리하기 위해 GitHub Issues를 사용한다. 각 이슈는 브랜치와 연결되어 추적할 수 있다.
- **GitHub Projects**: 칸반 보드 스타일로 프로젝트를 관리할 수 있다. 작업 상태를 쉽게 확인할 수 있고, 팀원 간 협업이 더 효율적으로 이루어진다.