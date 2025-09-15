## Node.js & MongoDB 개발 환경 (Dev Containers)

이 프로젝트는 Visual Studio Code의 Dev Containers 기능을 사용하여 **Node.js, MongoDB** 를 위한 격리되고 일관된 개발 환경을 제공하기 위해 만들었습니다.

Docker 를 통해 개발에 필요한 모든 환경 구성(Node.js 버전, MongoDB, CLI 도구 등)이 코드화되어 있어, 어떤 컴퓨터에서든 동일한 개발 환경을 신속하게 구축할 수 있습니다.

### 주요 특징

- **`격리된 환경`**: 로컬 컴퓨터에 Node.js나 MongoDB를 직접 설치할 필요가 없습니다. 모든 개발은 컨테이너 안에서 이루어져 로컬 환경을 깔끔하게 유지합니다.
- **`일관성 유지`**: 모든 팀원이 정확히 동일한 버전의 도구와 설정으로 개발할 수 있어 "제 컴퓨터에서는 됐는데..." 하는 문제를 원천적으로 방지합니다.
- **`간편한 설정`**: VS Code와 Docker만 설치되어 있다면, 이 프로젝트를 열고 "**`Reopen in Container`**"를 클릭하는 것만으로 모든 준비가 끝납니다.
- **`DB 데이터 유지`**: Docker 볼륨을 사용하여 개발 컨테이너를 종료하거나 재생성해도 MongoDB의 데이터는 안전하게 보존됩니다.
- **`VS Code 최적화`**: 개발에 유용한 **`MongoDB for VS Code`** 확장 프로그램이 컨테이너 환경에 자동으로 설치됩니다.

### 사전 준비

아래의 프로그램들이 로컬 환경에 필수로 설치되어 있어야 합니다.

- [Visual Studio Code](https://code.visualstudio.com/)
- [Docker Desktop](https://www.docker.com/get-started/)
- VS Code 확장 프로그램: [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

### 사용 방법

1.이 프로젝트를 로컬 컴퓨터에 복제(Clone)합니다.
   
   ```bash
   git clone <repository-url>
   ```

2. VS Code에서 복제한 프로젝트 폴더를 엽니다.
3. VS Code 우측 하단에 나타나는 "**`Reopen in Container`**" 알림을 클릭합니다.
   
   - 만약 알림이 나타나지 않으면, **`F1`** 키를 누른 후 **`Dev Containers: Reopen in Container`** 를 검색하여 실행하세요.

4. 최초 실행 시 Docker 이미지를 빌드하고 컨테이너를 생성하므로 몇 분 정도 소요될 수 있습니다.
5. 빌드가 완료되면 VS Code가 컨테이너 환경에 자동으로 연결됩니다. 이제 코딩을 시작할 준비가 되었습니다!

   - VS Code의 터미널은 컨테이너 내부의 Shell 에 연결됩니다. 여기서 **`npm`**, **`node`**, **`mongosh`** 등의 명령어를 사용할 수 있습니다.
   - 소스 코드는 로컬 컴퓨터와 컨테이너 내부의 **`/workspaces`** 디렉토리에 실시간으로 동기화됩니다.

### 환경 구조

이 개발 환경은 **`docker-compose.yml`** 에 정의된 두 개의 서비스(컨테이너)로 구성됩니다.

#### **`app`** 서비스 (Node.js 애플리케이션)

- 개발자가 주로 작업하는 메인 컨테이너입니다.
- **`베이스 이미지`**: **`mcr.microsoft.com/devcontainers/javascript-node:1-22-bookworm`** **(Node.js v22)**
- **`소스 코드`**: 로컬 프로젝트 폴더가 컨테이너 내부의 **`/workspaces`** 경로에 마운트됩니다.
- **`포트 포워딩`**: 컨테이너의 **`3000`**번 포트가 로컬 컴퓨터의 **`3000`**번 포트로 연결됩니다. 웹 서버 실행 시 **`http://localhost:3000`** 으로 접속할 수 있습니다.
- **`DB 접속`**: **`db`** 서비스의 네트워크를 공유하므로, 애플리케이션 코드 내에서 **`mongodb://localhost:27017`** 주소로 MongoDB 에 접속할 수 있습니다.

#### **`db`** 서비스 (MongoDB 데이터베이스)

- MongoDB 서버가 실행되는 컨테이너입니다.
- **`이미지`**: **`mongo:latest`** (공식 MongoDB 이미지)
- **`데이터 보존`**: **`mongodb-data`** 라는 Docker 볼륨을 사용하여 컨테이너를 삭제해도 데이터가 유지됩니다.
- **`포트 포워딩`**: 컨테이너의 **`27017`**번 포트가 로컬 컴퓨터의 **`27017`**번 포트로 연결됩니다. **MongoDB Compass** 와 같은 GUI 툴을 사용하여 **`mongodb://localhost:27017`** 로 접속하고 데이터를 직접 확인할 수 있습니다.

### 터미널에서 DB 접속 테스트

VS Code에서 터미널을 열고 아래 명령어를 입력하여 **`db`** 컨테이너의 MongoDB 에 정상적으로 접속되는지 확인할 수 있습니다.

```bash
# 'app' 컨테이너 터미널에서 실행
mongosh
```