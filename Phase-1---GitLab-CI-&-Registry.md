# 🚀 Phase 1: GitLab CI & Container Registry

![Rocky Linux](https://img.shields.io/badge/Rocky_Linux-10B981?style=for-the-badge&logo=rocky-linux&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-330F63?style=for-the-badge&logo=gitlab&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

> [!NOTE]
> **목표 (Objective):** K8s 클러스터와 물리적으로 분리된 플랫폼 서버(Platform Server)에 소스 코드 저장소(GitLab), 빌드 에이전트(Runner), 그리고 컨테이너 저장소(Registry)를 구축하여 **독립적인 CI 환경**을 완성합니다.

---

## 1. Prerequisites (사전 준비)
플랫폼 서버 인프라 환경 구성 및 필수 패키지 설치 상태입니다.

* **OS:** Rocky Linux 9 (Platform Server)
* **Network:** 고정 IP 할당 및 사설 도메인 매핑 (예: `gitlab.lab.local`)
* **Dependencies:** Docker Engine, Docker Compose

---

## 2. Implementation Steps (구축 절차)

### Step 2.1: GitLab Server 설치
Docker Compose를 활용하여 GitLab 인스턴스를 컨테이너 환경에 배포합니다.

1. `docker-compose.yml` 파일 작성 (GitLab CE 이미지 지정)
2. 호스트 머신의 볼륨(Volume) 마운트를 통해 데이터 영속성(Persistence) 보장
3. `docker-compose up -d` 명령어로 백그라운드 실행 및 초기 `root` 패스워드 획득

### Step 2.2: Container Registry 활성화 및 TLS 설정
GitLab 내장 컨테이너 레지스트리를 활성화하여 자체 도커 이미지 저장소를 구축합니다.

1. `gitlab.rb` 설정 파일 수정 (`registry_external_url`에 도메인 및 포트 지정)
2. 보안 통신을 위한 Self-Signed TLS 인증서 생성 및 마운트 (또는 Let's Encrypt 연동)
3. `gitlab-ctl reconfigure` 명령어로 변경된 설정 적용

### Step 2.3: GitLab Runner 등록 및 연동
실제 파이프라인(Build & Push) 작업을 수행할 워커 노드(Runner)를 연결합니다.

1. 플랫폼 서버에 `gitlab-runner` 바이너리 또는 컨테이너 설치
2. GitLab 웹 UI의 `Admin Area > CI/CD > Runners`에서 발급받은 **Registration Token** 확인
3. `gitlab-runner register` 명령어로 토큰 입력 및 `docker` Executor 모드로 등록 완료

---

## 3. Validation (검증 포인트)
구축 완료 후 정상 동작 여부를 확인하는 테스트 절차입니다.

✅ **Check 1: GitLab 웹 접속 및 로그인**
* 브라우저에서 설정한 도메인으로 접속하여 로그인 및 프로젝트(Project) 정상 생성 확인

✅ **Check 2: Registry Login 테스트**
* 터미널에서 아래 명령어를 통해 레지스트리 인증 성공 여부 확인
* `docker login <registry-domain>:<port>` ➔ **"Login Succeeded"** 출력 확인

✅ **Check 3: CI/CD Runner 상태 확인**
* GitLab UI에서 등록된 Runner의 상태 아이콘이 **초록색(Online)**인지 확인

---

## 🔗 Next Step
* ⏭️ **진행 단계:** [Phase 2 - Kubernetes Cluster (kubeadm) 구축 가이드](Phase-2---Kubernetes-Cluster-(kubeadm))
* 🏠 **돌아가기:** [Build & Deploy 허브](Build-&-Deploy)