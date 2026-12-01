# Nexus Repository Community Edition 소개

> 초심자 과정 · 모듈 1 · 소요 시간 약 11분
>
> 빌드에 필요한 모든 패키지를 한 곳에서 관리하는 저장소 관리자, 무엇이고 왜 쓰는가

## 목차

1. [왜 필요한가](#1-왜-필요한가)
2. [Nexus Repository란](#2-nexus-repository란)
3. [어디에 위치하나](#3-어디에-위치하나)
4. [지원 포맷](#4-지원-포맷)
5. [핵심 개념: Proxy · Hosted · Group](#5-핵심-개념-proxy--hosted--group)
6. [구조와 운영 기능](#6-구조와-운영-기능)
7. [Community Edition](#7-community-edition)
8. [Community vs Pro](#8-community-vs-pro)
9. [Sonatype 플랫폼: 세 제품의 역할](#9-sonatype-플랫폼-세-제품의-역할)
10. [시작하기](#10-시작하기)
11. [참고 자료](#참고-자료)

---

## 1. 왜 필요한가

**패키지를 인터넷에서 바로 받으면 생기는 문제**

| 문제 | 설명 |
|---|---|
| 느리고 불안정한 빌드 | 빌드할 때마다 Maven Central·npmjs·Docker Hub에서 직접 받습니다. 외부 장애나 다운로드 제한이 곧 빌드 실패가 됩니다. |
| 폐쇄망 개발 환경 | 인터넷이 막힌 내부망에서는 패키지를 받아올 공식 통로가 필요합니다. |
| 내부 산출물 공유 | 팀이 만든 라이브러리·컨테이너 이미지를 버전별로 보관하고 배포할 곳이 필요합니다. |
| 통제와 가시성 부족 | 어떤 오픈소스가 어디서 들어오는지 한눈에 파악하고 관리하기 어렵습니다. |

<details>
<summary>발표 노트 (약 1분)</summary>

저장소 관리자가 없는 상황을 먼저 떠올려 봅니다. 개발자 PC와 CI 서버가 각자 인터넷에서 패키지를 받으면 속도·안정성·보안·공유 네 가지 문제가 생깁니다. 특히 금융·공공처럼 망분리된 환경에서는 저장소 관리자가 사실상 필수입니다.
</details>

---

## 2. Nexus Repository란

**빌드에 쓰이는 모든 컴포넌트를 한 곳에서 저장 · 캐시 · 배포하는 범용 저장소 관리자**

언어나 패키지 형식마다 서버를 따로 두지 않고, 하나의 서버에서 Maven·npm·Docker 등 여러 포맷을 함께 관리합니다. 이런 제품군을 바이너리 저장소 관리자(Binary Repository Manager)라고 부릅니다.

| | |
|---|---|
| **Sonatype** | 개발사. Java 생태계의 중앙 저장소인 Maven Central을 운영하는 회사 |
| **100,000+** | 전 세계에서 Nexus Repository를 사용하는 조직 수 (Sonatype 발표) |
| **Self-hosted** | Community Edition은 우리 서버나 Kubernetes에 직접 설치해 운영 |

<details>
<summary>발표 노트 (약 1분)</summary>

Nexus Repository는 Sonatype이 만든 저장소 관리자입니다. Sonatype은 Java 개발자라면 매일 쓰는 Maven Central을 운영하는 회사이기도 해서, 패키지 저장소 분야에서 오래된 경험을 가진 곳입니다. 핵심은 "범용"이라는 점입니다. Java 팀은 Maven, 프론트엔드 팀은 npm, 인프라 팀은 Docker·Helm을 쓰더라도 하나의 Nexus에서 모두 관리할 수 있습니다.
</details>

---

## 3. 어디에 위치하나

**개발자와 인터넷 사이의 단일 관문**

```mermaid
flowchart LR
    subgraph Clients["내부 사용자"]
        DEV["개발자 PC<br/>의존성 다운로드"]
        CI["CI 서버 (Jenkins, GitLab CI)<br/>빌드 결과물 업로드"]
        OPS["운영 환경 (Kubernetes 등)<br/>컨테이너 이미지 pull"]
    end

    subgraph Nexus["Nexus Repository"]
        G["Group: 하나의 접속 주소"]
        H["Hosted: 우리 조직의 산출물"]
        P["Proxy: 외부 패키지 캐시"]
        G --> H
        G --> P
    end

    subgraph Public["외부 공개 저장소"]
        MC["Maven Central"]
        NP["npmjs · PyPI"]
        DH["Docker Hub"]
    end

    DEV -->|모든 요청| G
    CI -->|모든 요청| G
    OPS -->|모든 요청| G
    P -->|캐시에 없을 때만| MC
    P --> NP
    P --> DH
```

한 번 받아온 패키지는 Nexus에 남아 있어, 이후 요청은 외부로 나가지 않고 내부에서 바로 응답합니다.

<details>
<summary>발표 노트 (약 1분 30초)</summary>

개발자 PC, CI 서버, 운영 환경은 더 이상 인터넷에 직접 나가지 않고 Nexus만 바라봅니다. Nexus는 처음 요청된 패키지만 외부에서 받아오고 이후로는 저장된 사본을 제공합니다. 그래서 빌드가 빨라지고, 외부 저장소 장애나 Docker Hub의 다운로드 제한에도 영향을 덜 받습니다. 폐쇄망 환경이라면 Nexus 한 대만 외부 접근을 허용하는 식으로 설계할 수 있습니다.
</details>

---

## 4. 지원 포맷

**하나의 서버로 여러 생태계를 함께 관리**

| 분류 | 포맷 |
|---|---|
| 언어 · 빌드 패키지 | Maven / Gradle, npm, PyPI, NuGet, Go, RubyGems, Cargo (Rust), Conan (C/C++), Composer (PHP) |
| 컨테이너 · 배포 | Docker / OCI, Helm |
| OS · 데이터 과학 패키지 | APT, YUM, Conda, R |
| 기타 | Raw (일반 파일), Git LFS, Hugging Face (AI 모델) |

> 포맷마다 Proxy·Hosted 지원 범위가 다릅니다. 예: Composer, Hugging Face는 Proxy만 지원. 상세는 공식 문서 Formats 항목을 참고하세요.

<details>
<summary>발표 노트 (약 1분)</summary>

Cargo, Conan 2, Composer, Hugging Face는 원래 유료 버전에만 있던 포맷인데 Community Edition부터 무료로 쓸 수 있게 되었습니다. 다만 포맷별로 Proxy만 되거나 Hosted만 되는 경우가 있으니, 실제 도입 전에는 공식 문서의 포맷별 지원 범위를 확인하세요.
</details>

---

## 5. 핵심 개념: Proxy · Hosted · Group

| 유형 | 역할 | 설명 | 기본 예시 |
|---|---|---|---|
| **Proxy** | 외부 저장소의 캐시 | 원격 저장소를 대신 호출하고, 받아온 컴포넌트를 저장해 다음부터는 내부에서 제공 | `maven-central` |
| **Hosted** | 우리 조직의 저장소 | 팀이 직접 배포(deploy)한 라이브러리·이미지를 보관 | `maven-releases` |
| **Group** | 하나의 접속 주소 | 여러 저장소를 묶어 URL 하나로 제공. 클라이언트는 Group만 바라보면 됨 | `maven-public` |

**요청 처리 흐름**

```text
개발자 · CI  →  Group  →  Hosted에서 먼저 찾기  →  없으면 Proxy가 외부 조회 후 캐시
```

<details>
<summary>발표 노트 (약 1분 30초)</summary>

Proxy는 외부 저장소의 캐시, Hosted는 우리가 직접 올리는 저장소, Group은 이 둘을 묶은 단일 창구입니다. 개발자의 settings.xml이나 .npmrc에는 Group 주소 하나만 넣으면 되고, Group은 등록된 순서대로 멤버 저장소를 조회합니다. Group 안의 순서를 Hosted 먼저, Proxy 나중으로 두는 것이 일반적입니다.
</details>

---

## 6. 구조와 운영 기능

**파일은 Blob Store에, 정보는 데이터베이스에**

### 저장 구조

- **Blob Store** — 실제 파일(jar, tgz, 이미지 레이어)이 저장되는 곳. 로컬 파일시스템 또는 S3
- **데이터베이스** — 컴포넌트 메타데이터·설정. 기본은 내장 H2, 규모가 커지면 외부 PostgreSQL
- **Component / Asset** — 패키지 한 버전과 그것을 이루는 개별 파일

### 운영 기능

- **접근 제어** — User · Role · Privilege 기반, 익명 접근 설정
- **Cleanup Policy** — 오래되거나 쓰지 않는 컴포넌트 자동 정리
- **Tasks** — 정리·압축·백업 등 예약 작업
- **REST API** — 저장소 생성·검색을 CI와 자동화

<details>
<summary>발표 노트 (약 1분)</summary>

실제 바이너리는 Blob Store에, 어떤 컴포넌트가 어디 있는지에 대한 정보는 데이터베이스에 저장됩니다. 기본은 내장 H2 DB이고, 3.77 버전부터는 Community Edition에서도 외부 PostgreSQL을 쓸 수 있습니다. Cleanup Policy는 사용 한도를 지키는 핵심 도구입니다. Cleanup Policy로 삭제해도 디스크 공간은 Compact blob store 작업을 돌려야 실제로 회수됩니다.
</details>

---

## 7. Community Edition

**무료로 쓰되, 사용 한도가 있습니다**

| 저장 컴포넌트 수 | 하루(24시간) 요청 수 |
|:---:|:---:|
| **40,000** | **100,000** |

- 2025년 2월(3.77) 기존 OSS 에디션을 대체해 출시. 외부 PostgreSQL, Cargo·Conan 2·Composer·Hugging Face 포맷이 무료로 추가
- 한도를 넘으면 유예 기간 후 **신규 컴포넌트 추가가 차단**되고, 기존 컴포넌트는 계속 내려받을 수 있음. 사용량이 한도 아래로 내려가면 해제
- 사용량은 관리 화면의 Usage Center에서 확인

> 출시 당시 한도는 컴포넌트 10만 개 · 일 요청 20만 건이었고, 3.87 버전(2025년 12월)부터 현재 수치로 조정되었습니다. 한도와 정책은 바뀔 수 있으니 최신 내용은 공식 문서를 확인하세요.

<details>
<summary>발표 노트 (약 1분 30초)</summary>

Community Edition은 2025년 2월 3.77 버전과 함께 기존 OSS 에디션을 대체해 나온 무료 에디션입니다. OSS 시절에는 유료였던 외부 PostgreSQL 연결과 몇몇 포맷이 무료로 풀린 대신 사용 한도가 생겼습니다. 한도를 넘어도 즉시 멈추지는 않고 유예 기간이 있으며, 차단되더라도 새 컴포넌트를 올리는 것만 막히고 기존 컴포넌트는 그대로 내려받을 수 있습니다.
</details>

---

## 8. Community vs Pro

**어디까지 무료이고, 무엇이 Pro인가**

| 항목 | Community | Pro |
|---|---|---|
| Proxy · Hosted · Group, 접근 제어, REST API, Cleanup Policy | 지원 | 지원 |
| 외부 PostgreSQL 데이터베이스 | 지원 | 지원 |
| 사용 한도 | 4만 컴포넌트 · 일 10만 요청 | 한도 없음 |
| 고가용성(HA) | 미지원 | 지원 |
| SAML SSO · User Token | 미지원 | 지원 |
| Staging · Tagging · Content Replication | 미지원 | 지원 |
| Repository Health Check | 요약 정보 | 상세 정보 |
| 기술 지원 | 커뮤니티 | Sonatype 엔터프라이즈 지원 |

<details>
<summary>발표 노트 (약 1분)</summary>

핵심 저장소 기능은 Community에서도 그대로 쓸 수 있습니다. 차이는 규모와 운영 수준입니다. 이중화(HA), SSO, 스테이징·프로모션 같은 엔터프라이즈 기능과 공식 기술지원이 Pro 영역입니다. 초심자 과정에서는 Community만으로 충분히 실습할 수 있습니다.
</details>

---

## 9. Sonatype 플랫폼: 세 제품의 역할

**보관하고, 막고, 관리한다**

| | Nexus Repository | Repository Firewall | Lifecycle |
|---|---|---|---|
| **역할** | 보관 · 배포 | 유입 차단 | 개발 전 과정 관리 |
| **한 줄 소개** | 컴포넌트를 저장하고 전달하는 기반 | 저장소 입구에서 오픈소스를 검사 | 애플리케이션이 쓰는 오픈소스를 관리 |
| **주요 기능** | • Proxy · Hosted · Group으로 외부 패키지 캐시와 내부 산출물 관리<br>• 개발자 · CI · 운영 환경의 단일 패키지 창구<br>• Community(무료) · Pro 에디션 | • Proxy 저장소로 들어오는 컴포넌트를 정책으로 실시간 평가<br>• 악성 · 취약 컴포넌트 자동 격리, 무해하면 자동 해제<br>• AI/ML로 알려지지 않은 악성 패키지까지 탐지 | • IDE · PR · CI 빌드에서 취약점 · 라이선스 정책 점검<br>• 구성 리포트 · SBOM과 안전한 버전 권고<br>• 배포 후에도 신규 취약점 지속 모니터링 |

> Firewall과 Lifecycle은 IQ Server(정책 엔진)와 Sonatype의 취약점 데이터(Nexus Intelligence)로 동작하는 상용 제품입니다.

<details>
<summary>발표 노트 (약 1분)</summary>

Nexus Repository는 Sonatype 플랫폼의 기반입니다. 저장소가 컴포넌트를 "보관하고 전달"한다면, Repository Firewall은 그 저장소의 입구에서 "들어오는 것을 검사해 막고", Lifecycle은 개발자가 코드를 쓰고 빌드하고 배포하는 전 과정에서 "애플리케이션이 쓰는 오픈소스를 관리"합니다. 두 제품 모두 IQ Server라는 정책 서버에서 규칙을 관리합니다. 초심자 과정에서는 이런 확장이 있다는 정도만 알아두면 됩니다.
</details>

---

## 10. 시작하기

**Docker로 5분 만에 띄워보기**

```bash
docker run -d --name nexus \
  -p 8081:8081 \
  -v nexus-data:/nexus-data \
  sonatype/nexus3

# 초기 admin 비밀번호 확인
docker exec nexus \
  cat /nexus-data/admin.password
```

1. 브라우저에서 http://localhost:8081 접속 (기동에 1~2분 소요)
2. `admin` 계정과 초기 비밀번호로 로그인
3. 설정 마법사에서 비밀번호 변경, 익명 접근 허용 여부 선택
4. 기본 생성된 `maven-public`(Group) 주소를 빌드 도구에 등록

> Docker 없이 압축 파일로 설치할 때는 Java 21이 필요합니다(3.87 이상). 운영 환경에서는 데이터 볼륨 백업, JVM 메모리, HTTPS 리버스 프록시를 함께 구성합니다.

<details>
<summary>발표 노트 (약 1분)</summary>

`/nexus-data` 볼륨에 Blob Store, DB, 설정이 모두 들어가므로 반드시 볼륨을 분리해 둡니다. 첫 로그인 비밀번호는 `admin.password` 파일에 있으며, 마법사를 마치면 이 파일은 삭제됩니다. 최신 버전(3.98)에서는 새 Nexus One UI가 기본 화면이고, 필요하면 Classic UI로 전환할 수 있습니다. 다음 실습 시간에 직접 저장소를 만들고 Maven·npm·Docker 클라이언트를 연결해 봅니다.
</details>

---

## 참고 자료

- [Nexus Repository Tiers and Feature Availability](https://help.sonatype.com/en/nexus-repository-tiers-and-feature-availability.html)
- [Introducing Nexus Repository Community Edition (Sonatype Blog)](https://www.sonatype.com/blog/sonatype-nexus-repository-community-edition)
- [Sonatype Nexus Repository 3.87.0 Released](https://community.sonatype.com/t/sonatype-nexus-repository-3-87-0-released/15852)
- [Nexus Repository 3.71.0 – 3.77.x 업그레이드 안내](https://www.sonatype.com/products/sonatype-nexus-repository/upgrade/3.71.0-to-3.77.x)
- [Nexus Repository Community Edition 다운로드](https://sonatype.com/download-oss-sonatype)
- [How to restore Nexus Repository usage (PDF)](https://www.sonatype.com/hubfs/How-to-restore-Nexus-Repository-usage.pdf)

> 내용 기준일: 2026년 12월. 사용 한도 등 정책은 변경될 수 있습니다.
