<picture>
  <source media="(max-width: 600px)" srcset="assets/portfolio-banner-mobile.svg">
  <img src="assets/portfolio-banner.svg" width="100%" alt="DotasPlus — 위협 정보와 보호 자산의 연결">
</picture>

<p align="right"><strong>한국어</strong> / <a href="README.en.md">English</a></p>

# DotasPlus — 자산 맞춤형 위협정보 알림 서비스

**Cyber Threat Intelligence · Asset Monitoring · Automated Telegram Alerts**  
**확인된 개발·테스트 활동:** 2025.12–2026.09

## 프로젝트 소개

보호할 도메인·IP·이메일 등을 등록하면, 수집된 위협정보에서 IOC(침해 지표) 후보를 추출하고 등록 자산과 관련된 사건을 선별하여 Incident로 기록하는 방어형 CTI 서비스입니다. Telegram 연동 시 새 Incident를 메신저 알림으로 전달하도록 구현했습니다.

| 초기 DOTAS | DotasPlus |
|---|---|
| 공개 위협정보 수집 · IOC 추출 | 원문·출처·IOC 관계 보존 |
| CSV 기록 · 중복 제거 | PostgreSQL 기반 Incident 관리 |
| Telegram 경보 전송 | 보호 자산 매칭 후 선별 알림 |
| Python 스크립트 | FastAPI · Celery · Redis · Docker Compose |

[초기 DOTAS 공개 구현](https://github.com/rasasoe/DarkWeb_Alarm) · [개발자 프로필](https://github.com/rasasoe)

## 실제 동작 시연

<p align="center">
  <a href="https://github.com/user-attachments/assets/d627117c-b599-4b57-834a-d9bb4155cfcd"><img src="https://github.com/user-attachments/assets/d627117c-b599-4b57-834a-d9bb4155cfcd" width="100%" alt="OSINT Alarm 공동 프로젝트 실제 동작 시연 GIF"></a>
</p>
<p align="center"><sub>초기 DOTAS와 연계된 OSINT_Alarm 공동 프로젝트의 실제 시연 · <a href="https://github.com/suhyeon514/OSINT_Alarm/blob/3d421d94364d1a362ec614b92e56794116a10d7b/README.md">원본 README</a> · <a href="https://github.com/suhyeon514/OSINT_Alarm/tree/rasasoe">김민건 작업 브랜치</a></sub></p>

이 영상은 공동 프로젝트의 당시 구현 기록이며, 현재 DotasPlus 버전의 별도 종단 간 테스트 결과와 구분합니다.

## 주요 기능과 시연 흐름

| 01 · 자산 등록 | 02 · 위협정보 분석 | 03 · 결과 전달 |
|---|---|---|
| Domain / IP / Email | IOC 정규화 및 자산 매칭 | Incident · Telegram |
| FastAPI | Celery · PostgreSQL | Telegram Bot API |

### Telegram 알림

초기 DOTAS에서 구현한 메신저 알림 기능을 DotasPlus에서는 자산 연관 Incident와 연결했습니다. 다음은 [현재 알림 전송 코드](app/tasks.py)의 메시지 형식을 보여주는 **예시**이며 실제 수신 화면이 아닙니다.

```text
[DotasPlus] New CTI incident
ID: 1
Title: Indicator matched protected asset: Corporate Domain
Severity: 4/5
Source: osint
```

실제 수신 화면은 초기 DOTAS와 DotasPlus를 구분하여 보관하는 것을 원칙으로 합니다. 초기 프로젝트의 실제 Telegram 캡처 원본은 현재 공개 저장소에서 확인되지 않아 첨부하지 않았습니다.

### 로컬 시연 재현

1. 아래 빠른 시작에 따라 Docker Compose를 실행합니다. Telegram을 사용할 경우 `.env`에 `TELEGRAM_BOT_TOKEN`과 `TELEGRAM_CHAT_ID`를 설정하고 봇에 먼저 메시지를 보냅니다. 토큰은 저장소에 커밋하지 않습니다.
2. Swagger UI에서 `example.com` 보호 자산과 `http://fixture/sample.html` Source를 등록합니다.
3. 반환된 Source ID로 crawl을 요청하고 Incident 및 Finding 조회 결과를 확인합니다.
4. Telegram 수신 여부와 중복 알림 방지를 확인합니다. 이미 처리된 동일 원문은 재수집 시 건너뛸 수 있습니다.

[로컬 시연 입력 원문](fixtures/sample.html) · [파이프라인 구현](app/tasks.py) · [자산 매칭 코드](app/pipeline.py) · [테스트](tests/test_pipeline.py)

**검증 기록:** 2026-09-16 로컬 HTML·SQLite fixture 기반 단위 테스트 9개 통과. 위 시연 절차는 현재 코드 기준으로 정리한 재현 방법이며, 별도의 실환경 Telegram 수신 테스트 완료를 의미하지 않습니다.

---

## 기여와 검증 근거

- **변경 근거:** [PR #2](https://github.com/rasasoe/DotasPlus/pull/2/files)에서 ORM/API/task 계약 통일, IOC·Incident 영속화와 중복 방지, 수집 범위 통제, Finding export를 정리했습니다.
- **재검증:** 2026-09-16 단위 테스트 **9개 통과**. 로컬 HTML·SQLite fixture 기반 IOC 추출·자산 매칭·중복 방지와 수집 경계를 확인했습니다.
- **검증하지 않은 범위:** 실제 PostgreSQL·Redis·Celery worker를 연결한 Docker Compose 종단 간 실행과 외부 위협 소스 수집은 이번 검증에 포함하지 않았습니다.
- **해석 한계:** IOC 일치는 조사 신호이며 침해 확정이나 탐지 정확도 수치가 아닙니다.

## 보안 포트폴리오에서의 역할

| 프로젝트 | 관찰 대상 | 역할 |
|---|---|---|
| **DotasPlus** | 외부 위협 문서·IOC | CTI 수집·정규화·자산 연관 분석 |
| [Python ASM Framework](https://github.com/rasasoe/python-asm-framework) | 운영 자산의 서비스·노출·CVE 맥락 | Attack Surface Management |
| [VSH](https://github.com/rasasoe/VSH) | 소스 코드·의존성·SBOM | AppSec 대표 프로젝트 |

세 저장소는 책임을 분리하고, 각 결과를 `schema_version: "1.0"` 기반 Finding 계약으로 맞춘 뒤 향후 별도 통합 뷰가 소비하는 방향으로 발전시킵니다.

## 처리 워크플로우

```mermaid
flowchart TD
    A["Source 등록"] --> B["HTTP 또는 설정된 SOCKS5h로 수집"]
    B --> C["RawDocument·출처·해시 저장"]
    C --> D["본문 정리·IOC 추출·정규화"]
    D --> E["IOC와 등록 Asset 매칭"]
    E --> F["중복 제거된 Incident 생성"]
    F --> G["REST 조회·Finding export·선택적 알림"]
```

| 단계 | 핵심 동작 | 남는 근거 |
|---|---|---|
| 수집 | Source 설정에 따라 HTTP 요청 | URL, HTTP 상태, 원문, SHA-256 |
| 정규화 | URL·도메인·IPv4·이메일 추출 | RawDocument별 IOC 레코드 |
| 매칭 | IOC 유형에 맞춰 Asset 식별자 비교 | Asset–IOC–RawDocument 관계 |
| Incident | 자산 중요도로 심각도 산정 | dedup key, 설명, evidence |
| 내보내기 | 공통 Finding 계약으로 변환 | source, asset, severity, confidence, references |

## 현재 구현 범위

- FastAPI 기반 Source·Asset 등록, 비동기 task 상태 및 Incident 조회
- Celery 큐 기반 `crawl → normalize → match → alert` 처리
- PostgreSQL 원문·IOC·Incident 영속화
- 동일 Source의 동일 본문 SHA-256 중복 수집 방지
- Asset와 정규화 IOC 매칭 및 Incident 중복 방지
- Telegram 설정이 있을 때만 알림 전송, 그 외 콘솔 기록
- `GET /api/v1/incidents/findings` 공통 Finding JSON 내보내기
- SQLite 메모리 DB와 로컬 HTML fixture를 사용한 네트워크 없는 테스트
- Docker Compose에 포함된 Nginx fixture로 승인된 로컬 수집 흐름 재현
- Source host allowlist와 redirect 차단으로 서버 측 임의 URL 요청 범위 제한

## 데이터 관계

```mermaid
erDiagram
    SOURCE ||--o{ RAW_DOCUMENT : collects
    RAW_DOCUMENT ||--o{ IOC : extracts
    ASSET ||--o{ INCIDENT : affected
    IOC ||--o{ INCIDENT : triggers
    RAW_DOCUMENT ||--o{ INCIDENT : evidences
```

## 빠른 시작

### 1. 환경 설정

```bash
cp .env.example .env
docker compose up --build -d
```

아래 초기화는 **폐기 가능한 로컬 실습 DB에만** 사용합니다. `down -v`는 볼륨의 기존 데이터를 삭제하므로, 보존할 데이터가 있으면 백업·마이그레이션을 먼저 수행하고 실행하지 마세요.

```bash
docker compose down -v
docker compose up --build -d
```

API 문서는 `http://localhost:8000/docs`에서 확인할 수 있습니다.

### 2. 보호 자산 등록

```http
POST /api/v1/assets
Content-Type: application/json

{
  "name": "Corporate Domain",
  "identifier": "example.com",
  "asset_type": "domain",
  "criticality": 4
}
```

지원하는 대표 Asset 유형은 `domain`, `email`, `ip`, `url`, `keyword`입니다.

### 3. 수집 Source 등록

일반 웹이나 로컬 실습 Source:

```http
POST /api/v1/sources
Content-Type: application/json

{
  "name": "Local OSINT Fixture",
  "type": "osint",
  "url": "http://fixture/sample.html",
  "use_tor": false
}
```

`fixture`는 Compose 내부에서만 해석되는 서비스 이름이며, 호스트에서는 `http://localhost:8088/sample.html`로 같은 문서를 확인할 수 있습니다.

등록 후 다음 요청으로 비동기 작업을 시작합니다.

```http
POST /api/v1/sources/1/crawl
```

응답의 `task_id`는 다음 경로에서 진행 상태를 확인합니다.

```http
GET /api/v1/tasks/{task_id}
```

외부 Source를 수집하려면 먼저 `.env`의 허용 목록에 정확한 호스트나 상위 도메인을 추가해야 합니다.

```env
SOURCE_HOST_ALLOWLIST=fixture,localhost,127.0.0.1,feeds.example.org
```

자동 HTTP redirect는 따라가지 않습니다. 목적지가 바뀌면 새 호스트를 검토·허용한 뒤 Source URL을 직접 갱신하는 방식입니다.

### 4. Incident와 공통 Finding 조회

```http
GET /api/v1/incidents
GET /api/v1/incidents/findings
```

Finding은 ASM과 같은 상위 필드 구조를 사용합니다.

```json
{
  "schema_version": "1.0",
  "generated_at": "2026-01-01T00:00:00+00:00",
  "findings": [
    {
      "source": "DotasPlus",
      "asset": {"type": "domain", "value": "example.com"},
      "finding_type": "threat_intelligence.asset_indicator_match",
      "severity": "high",
      "score": 80,
      "confidence": 0.9,
      "evidence": {},
      "references": [],
      "detected_at": "2026-01-01T00:00:00+00:00"
    }
  ]
}
```

## Tor 사용 원칙

DotasPlus는 Tor 데몬이나 프록시를 자체 설치·실행하지 않습니다. `.onion` Source는 반드시 `use_tor: true`여야 하며, `TOR_PROXY_URL`이 비어 있거나 `socks5h://`가 아니면 **일반 인터넷으로 우회 접속하지 않고 실패**합니다.

명시적으로 승인된 연구 환경에서 별도 SOCKS5h 프록시를 준비한 경우에만 다음처럼 설정합니다.

```env
TOR_PROXY_URL=socks5h://approved-proxy:9050
```

## 테스트

```bash
python -m unittest discover -s tests -v
```

테스트는 다음 계약을 검증합니다.

- 모든 ORM 모델이 하나의 `app.database.Base`에 등록됨
- 로컬 HTML fixture에서 IOC가 정규화됨
- IOC가 보호 Asset과 매칭되어 Incident로 저장됨
- 동일 Asset–IOC 조합이 중복 Incident를 만들지 않음
- Tor Source가 프록시 미설정 시 fail-closed로 중단됨
- 허용 목록 밖의 Source와 자동 redirect가 차단됨
- Incident가 `schema_version: "1.0"` Finding으로 변환됨

## 안전 경계

- 본인 또는 조직이 소유하거나 명시적으로 수집이 허용된 Source만 등록해야 합니다.
- 인증 우회, 침투, 페이로드 전달, 유출 데이터 구매·배포 기능은 포함하지 않습니다.
- IOC 매칭은 조사 우선순위를 만들기 위한 신호이며 실제 침해를 확정하지 않습니다.
- 크롤링 대상의 이용약관, 접근 정책, 개인정보·저작권·보관 요건을 준수해야 합니다.

## 현재 상태와 다음 단계

- 현재: 로컬 fixture 기반 검증이 완료된 CTI 파이프라인 프로토타입
- 완료: ORM/API/task 계약 통일, IOC 영속화, 자산 매칭, Incident 중복 제거, 공통 Finding export
- 다음: Alembic migration, Source별 parser plugin, 재시도·rate limit 정책, VSH/ASM Finding을 함께 읽는 별도 통합 뷰

DotasPlus의 목표는 “다크웹을 많이 긁는 도구”가 아니라, **위협 정보의 출처와 판단 근거를 보존하면서 조직 자산에 연결하는 방어형 CTI 워크플로우**를 보여주는 것입니다.
