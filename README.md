# admrule-kr

대한민국 **중앙행정기관 행정규칙**(훈령·예규·고시·공고·지침·기타)을 Git 저장소로 관리하는 프로젝트입니다.
[legalize-kr](https://github.com/legalize-kr/legalize-kr)(법령) 및 [precedent-kr](https://github.com/legalize-kr/precedent-kr)(판례)의 자매 프로젝트로, 동일한 "Git을 법률 개정 이력 DB로 사용" 규약을 따릅니다.

> **공지**: 현재 이 저장소는 **부트스트랩 단계**입니다. 데이터 커밋은 아직 포함되어 있지 않으며, 수집·변환 파이프라인(`legalize-pipeline/admrules/`)이 도입된 뒤 각 행정규칙의 **발령일자**가 Git commit date로 기록된 상태로 채워질 예정입니다. 파이프라인 개선 시 전체 히스토리를 재구성하기 위해 **force-push**가 발생할 수 있습니다. fork/참조 시 `git fetch --all && git reset --hard origin/main` 동기화를 준비해 주세요.

## 왜 이 저장소인가

행정규칙은 법률·시행령·시행규칙 같은 법규명령과 달리 "행정기관 내부의 일반·추상적 명령"에서 출발하지만, 특히 **고시(告示)** 는 위임 입법의 형식을 빌려 사실상 법규성을 가지는 경우가 많습니다 (이른바 "법규 보충적 행정규칙"). 식품위생·세무·건축·화재안전·노무·환경 같은 **소상공인과 일선 공무원의 실무 기준**이 바로 행정규칙에 있습니다.

국가법령정보센터 [OpenAPI](https://open.law.go.kr)는 17,000건 이상의 중앙행정규칙을 제공하지만, OC 키·XML 파싱·rate limit 같은 진입장벽이 있습니다. 본 저장소는 `git clone` 한 번으로 전수를 로컬에서 검색·비교·시계열 추적할 수 있도록 공공데이터의 "열려 있음"과 "사용 가능함" 사이의 간극을 메웁니다.

## 대상 사용자와 탐색 방식

행정규칙을 자주 찾는 사람은 크게 두 부류입니다.

### 소상공인 (자영업자, 창업자, 중소기업 운영자)
자기 업종·사업장에 직접 적용되는 기준을 빠르게 확인하고 싶은 페르소나입니다. 자주 보는 카테고리:

| 관심 분야 | 관련 중앙기관 예시 | 대표 행정규칙 종류 |
|---|---|---|
| 식품위생·식품표시 | 식품의약품안전처 | 고시 |
| 부가세·소득세·원천징수 | 국세청·기획재정부 | 고시, 예규 |
| 4대보험 (건강·국민연금·고용·산재) | 보건복지부·고용노동부·국민건강보험공단 | 고시, 지침 |
| 건축·소방·화재안전기준 | 국토교통부·소방청 | 고시 |
| 표시·광고·소비자 | 공정거래위원회 | 고시 |
| 환경·폐기물·화학물질 | 환경부 | 고시, 지침 |
| 전자상거래·개인정보 | 개인정보보호위원회·방송통신위원회 | 고시 |
| 노무·안전보건 | 고용노동부 | 고시, 예규 |

### 관련 업무 공무원 (부처·지자체·공공기관)
특정 부처 또는 소관 업무에 묶여 행정규칙을 장기 추적합니다. 자주 하는 탐색:

- "우리 부처의 최근 개정 훈령·예규"
- "인접 부처가 비슷한 주제를 어떻게 규율하는가"
- "현행 고시의 과거 버전은 어떻게 달랐는가" (→ Git `git log` / `git diff`)

## 저장소 구조

1차 파티션 축은 **기관코드**(발령기관)입니다. 동일 이름의 행정규칙이 부처별로 독립 존재할 수 있고, 부처 통폐합·명칭변경이 발생해도 기관코드는 안정 키로서 잔존하기 때문입니다. 페르소나 기반 주제 태그(`subject_tags`)는 데이터 근거가 확보된 뒤(F3, RESOURCE_ADMRULE.md §6 참조)에 프런트매터와 파생 인덱스 형태로 추가될 예정입니다.

```
{기관코드}/{행정규칙종류}/{NFC(행정규칙명)}/본문.md
```

예시 (실데이터 도입 후):
- `1741000/훈령/공공데이터 관리지침/본문.md` (행정안전부)
- `1613000/고시/건축물의 구조기준 등에 관한 규칙/본문.md` (국토교통부)
- `1471000/고시/식품의 기준 및 규격/본문.md` (식품의약품안전처)

### 행정규칙 종류

국가법령정보 공동활용 OpenAPI `knd` 파라미터 분류에 따라 6종입니다.

| 코드 | 종류 | 성격 |
|---|---|---|
| 1 | 훈령 | 상급기관이 하급기관에 발하는 일반적·반복적 명령 |
| 2 | 예규 | 반복 사무 처리 기준 (행정선례) |
| 3 | 고시 | 법규성 있는 사항을 일반에 알림. 위임 입법 보충 다수 |
| 4 | 공고 | 일정한 사항을 일반에 알림 (법규성 약함) |
| 5 | 지침 | 업무수행 가이드라인 |
| 6 | 기타 | 위 5종에 속하지 않는 행정규칙 |

### 기관코드 예시

| 기관코드 | 부처 |
|---|---|
| `1741000` | 행정안전부 |
| `1613000` | 국토교통부 |
| `1471000` | 식품의약품안전처 |
| `1051000` | 기획재정부 |
| `1352000` | 국세청 |
| `1492000` | 고용노동부 |
| `1480000` | 환경부 |
| `1352100` | 공정거래위원회 |

전체 기관코드 목록은 데이터 도입 시 `id-index.json`과 `README.md`에 함께 추가됩니다.

## 각 행정규칙 파일 구조 (예정)

각 파일은 YAML frontmatter + Markdown 조문으로 구성됩니다. 첨부(별표·서식)는 **파일 바이너리가 아닌 메타데이터(sha256 + URL)** 로만 보존됩니다 (HARD INVARIANT).

```yaml
---
행정규칙ID: '2100000123456'
행정규칙일련번호: '1234567'
행정규칙명: 예시 고시
행정규칙종류: 고시
기관코드: '1741000'
발령기관: 행정안전부
발령일자: '2024-03-15'
발령번호: 제2024-12호
시행일자: '2024-04-01'
출처: https://www.law.go.kr/LSW/admRulInfoP.do?admRulSeq=1234567
body_source: api-text       # or parsing-failed
subject_tags_reserved: []   # F3 이후 채움
attachments:
  - kind: 별표
    no: 별표 1
    title: 신청서식
    source_url: https://www.law.go.kr/LSW/admRulBylInfoP.do?...
    pdf_url: https://www.law.go.kr/LSW/admRulBylInfoPdfP.do?...
    file_type: hwp
    sha256: <측정값>
    size_bytes: 12345
    fetched_at: '2026-04-09'
---

# 예시 고시

## 제1조 (목적)
...
```

## 현재 상태 (부트스트랩)

이 저장소는 지금 **구조와 문서만** 포함합니다. 실제 행정규칙 데이터는 다음 단계에서 추가됩니다.

- [x] 저장소 생성, 레이아웃 합의, 페르소나 분류 방침 문서화
- [ ] `legalize-pipeline/admrules/` Python 파이프라인 구현
- [ ] `core/git_engine.py` 공유 프리미티브를 통한 발령일자 author-date 커밋
- [ ] 17K~20K 행정규칙 초기 import
- [ ] 별표·서식 metadata-only 검증기(`validate.py`) 통과
- [ ] `9bow/compiler-for-admrule` (Rust)로 bare repo 재구성 경로 확보
- [ ] F3: `subject_tags` 기계 판독 축 승격 (gate 통과 조건 충족 시)

자세한 로드맵과 결정 로그는 워크스페이스 루트의 [`RESOURCE_ADMRULE.md`](https://github.com/legalize-kr/legalize-kr/blob/main/RESOURCE_ADMRULE.md)를 참조하세요 (상류 리서치 문서).

## 데이터 출처

모든 행정규칙 데이터는 [국가법령정보센터 OpenAPI](https://open.law.go.kr) `target=admrul` 엔드포인트에서 수집됩니다. 원문은 대한민국 정부 공공저작물이며 [공공누리 제1유형](https://www.kogl.or.kr/info/license.do) (출처표시)에 해당합니다.

## 라이선스

- 행정규칙 원문(예정): 공공저작물 (공공누리 제1유형)
- 저장소 구조 및 메타데이터: MIT

## 관련 저장소

| 저장소 | 설명 |
|---|---|
| [legalize-kr/legalize-kr](https://github.com/legalize-kr/legalize-kr) | 국가법령 데이터 |
| [legalize-kr/precedent-kr](https://github.com/legalize-kr/precedent-kr) | 판례 데이터 |
| [legalize-kr/legalize-pipeline](https://github.com/legalize-kr/legalize-pipeline) | 수집·변환·검증 파이프라인 |
| [legalize-kr/legalize-web](https://github.com/legalize-kr/legalize-web) | 웹사이트 ([legalize.kr](https://legalize.kr)) |
| [9bow/compiler-for-admrule](https://github.com/9bow/compiler-for-admrule) | `.cache/admrule` → bare git repo 컴파일러 (Rust) |
