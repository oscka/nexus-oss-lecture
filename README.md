# Nexus Repository OSS 실무 초급 과정

Sonatype **Nexus Repository OSS(Community Edition)** 를 처음 접하는 분들을 위한 실습 중심 교육 저장소입니다.
설치와 스토리지 설계부터 언어별 패키지 저장소 구성, Docker Registry 운영까지 현업에서 바로 쓸 수 있는 구성을 단계별로 다룹니다.

---

## 과정 소개

### 이런 분들께 추천합니다

* 사내 아티팩트 저장소(Maven, npm, PyPI, Docker 등)를 새로 구축해야 하는 인프라/DevOps 엔지니어
* 외부 저장소 의존도를 줄이고 빌드 속도와 안정성을 높이고 싶은 개발팀
* Nexus를 이미 쓰고 있지만 구조(Hosted / Proxy / Group, Blob Store 등)를 체계적으로 이해하고 싶은 분

### 과정 목표

과정을 마치면 다음을 직접 할 수 있습니다.

1. 인프라 규모에 맞는 DB(H2 / PostgreSQL)와 스토리지(File·NFS / S3)를 선택하고 Nexus를 배포한다.
2. Nginx 리버스 프록시로 HTTPS를 적용한다.
3. Hosted, Proxy, Group 저장소의 역할을 이해하고 Maven, npm, PyPI 저장소를 구성·연동한다.
4. Docker Registry를 구성하고 사설 인증서, 멀티 Registry 프록시(GHCR, Quay), 포트 분리 전략을 적용한다.

---

## 커리큘럼

| 모듈 | 주제 | 주요 내용 |
| --- | --- | --- |
| [Lecture 1](lecture1/README.md) | **기본 구성 및 스토리지 설계** | 시스템 요구사항과 규모별 권장 사양, H2 vs PostgreSQL 배포, Nginx 리버스 프록시와 SSL, Blob Store 설계(NFS / AWS S3) |
| [Lecture 2](lecture2/README.md) | **아티팩트 저장소 아키텍처 구성** | Hosted / Proxy / Group 저장소의 역할, Maven(`settings.xml`), npm, PyPI 저장소 구성과 클라이언트 연동 |
| [Lecture 3](lecture3/Readme.md) | **Docker Registry 실무 적용** | Docker Registry 아키텍처, Nginx vs Keytool(Direct SSL), 사설 인증서와 Trust Chain, GHCR·Quay 프록시와 Group 구성, 포트 분리를 통한 인증 격리 |

모듈은 앞 모듈에서 만든 환경을 이어서 사용하므로 **순서대로 진행하는 것을 권장**합니다.

각 모듈은 다음 흐름으로 구성되어 있습니다.

1. **Pain Point** — 현장에서 실제로 겪는 문제
2. **Solution & 이론** — 해결 방안과 판단 기준
3. **[실습]** — 직접 따라 하는 구성 및 검증

---

## 저장소 구조

```
nexus-oss-lecture/
├── README.md                      # 과정 소개 (현재 문서)
├── lecture1/                      # 모듈 1. 기본 구성 및 스토리지 설계
│   ├── README.md
│   ├── docker-compose-h2.yml      # H2 내장 DB 기반 Nexus
│   ├── docker-compose-pg.yml      # PostgreSQL 연동 Nexus
│   ├── docker-compose-nginx.yml   # Nginx 리버스 프록시 (SSL)
│   └── nginx/conf.d/nginx.conf
├── lecture2/                      # 모듈 2. 아티팩트 저장소 아키텍처 구성
│   ├── README.md
│   └── files/settings.xml         # Maven 클라이언트 설정 예시
└── lecture3/                      # 모듈 3. Docker Registry 실무 적용
    └── Readme.md
```

---

## 실습 환경 준비

### 필수

| 항목 | 권장 사항 |
| --- | --- |
| OS | Linux(권장) 또는 macOS / Windows(WSL2) |
| Docker | Docker Engine과 Docker Compose v2 (`docker compose` 명령) |
| 메모리 | 8GB 이상 (Nexus JVM에 가용 메모리의 약 2/3 할당) |
| 디스크 | 여유 공간 20GB 이상 (4GB 미만이면 Nexus가 읽기 전용으로 전환됨) |
| Nexus 이미지 | `sonatype/nexus3:3.94.1` |

### 모듈별 추가 도구

* **Lecture 1:** [mkcert](https://github.com/FiloSottile/mkcert) (SSL 인증서 생성), NFS 서버(선택), AWS 계정(S3 실습 시 선택)
* **Lecture 2:** Maven / JDK, Node.js / npm, Python / pip (실습할 언어에 맞게 설치)
* **Lecture 3:** Docker CLI, Java `keytool` (Nexus 컨테이너 내장 도구 사용 가능)

### 빠른 시작

```bash
git clone git@github.com:oscka/nexus-oss-lecture.git
cd nexus-oss-lecture/lecture1

# Nexus 데이터 디렉터리 준비 (컨테이너 내부 nexus 계정 UID/GID = 200)
mkdir -p ./nexus-h2-data
sudo chown -R 200:200 ./nexus-h2-data

# Nexus 실행
docker compose -f docker-compose-h2.yml up -d

# 초기 admin 비밀번호 확인 후 http://localhost:8081 접속
docker exec -it nexus-h2 cat /nexus-data/admin.password
```

> Nexus는 처음 기동할 때 1~3분 정도 걸립니다. 접속이 안 되면 `docker logs -f nexus-h2`로 `Started Sonatype Nexus` 메시지를 확인하세요.

---

## 수강 시 유의사항

* 실습의 계정, 비밀번호, IP 주소(`192.168.41.x` 등)는 **교육용 예시**입니다. 각자 환경에 맞게 바꾸고, 운영 환경에서는 반드시 강력한 비밀번호를 사용하세요.
* AWS Access Key 같은 자격 증명은 저장소에 커밋하지 마세요.
* Blob Store 디렉터리의 파일을 직접 삭제하거나 옮기지 마세요. DB 메타데이터와 어긋나 데이터가 손상될 수 있습니다.
* 실습이 끝나면 `docker compose -f <파일명> down`으로 컨테이너를 정리합니다. 데이터까지 지우려면 바인드한 데이터 디렉터리를 삭제하세요.

---

## 참고 자료

* [Sonatype Nexus Repository 공식 문서](https://help.sonatype.com/en/sonatype-nexus-repository.html)
* [System Requirements](https://help.sonatype.com/en/sonatype-nexus-repository-system-requirements.html)
* [sonatype/nexus3 Docker Hub](https://hub.docker.com/r/sonatype/nexus3)
