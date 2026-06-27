# Reward App Ontology

리워드(보상형) 앱 도메인의 **LLM/에이전트 참조용 온톨로지**. Claude 같은 에이전트가 리워드앱의 개념·관계·사업 구조를 일관되게 이해하고 추론하도록 설계된 지식 베이스다.

> "벡터DB 없는 파일 기반 RAG" 철학 — 임베딩 대신 잘 구조화된 파일 + LLM 탐색 능력으로 지식을 관리한다.

> ⚠️ **공개 안전 규약**: 이 repo는 **범용 어휘(T-Box) + 가상 예시 인스턴스**만 담는다. 실제 앱 인스턴스(실측 지표·구체적 어뷰징 방어 디테일 포함)는 공개하면 어뷰저에게 공격 정보를 주거나 사업 기밀을 노출하므로 **비공개 repo에만** 둔다. 새 실앱 인스턴스를 추가할 땐 반드시 비공개 위치에.

## 구조 (계층 분리)

| 계층 | 파일 | 포맷 | 내용 |
|------|------|------|------|
| **T-Box (범용 어휘)** | [`vocab/reward-app.ontology.jsonld`](vocab/reward-app.ontology.jsonld) | JSON-LD (RDFS/OWL) | 어떤 리워드앱에도 적용되는 클래스·속성·관계 정의 |
| **검증 스키마** | [`schema/reward-app.schema.json`](schema/reward-app.schema.json) | JSON Schema 2020-12 | 인스턴스 데이터의 형상·enum 검증 |
| **A-Box (가상 예시)** | [`instances/example-app.jsonld`](instances/example-app.jsonld) | JSON-LD | 구조 데모용 가상 인스턴스 (모든 값 픽션) |

새 앱을 추가하려면 `instances/<app>.jsonld` 하나만 만들면 된다. T-Box/스키마는 공유. **실앱은 비공개 repo에.**

## 네임스페이스

| Prefix | IRI | 용도 |
|--------|-----|------|
| `ra:`  | `https://rewardapp.dev/ontology#` | 범용 어휘 (T-Box) |
| `ex:`  | `https://example.com/reward-app/id#` | 가상 예시 인스턴스 |

`category` / `revenueModel` 등 enum 문자열은 **온톨로지 클래스 local name과 1:1 대응**한다.
예: 인스턴스의 `"category": "RewardedVideo"` → `ra:RewardedVideo`.

## 핵심 모델 (한눈에)

```
User ──earns──▶ SoftCurrency ──convertsTo──▶ RealValue
  │                  ▲
  └─belongsToSegment │ via
                     │
              EarnSource ──generatesRevenue──▶ RevenueStream   (Ad/Offerwall/Affiliate/Survey만)
                     │                                            (Mission/Game/Checkin/Referral = 비용)
                     └──gatedBy──▶ AbusePattern
```

**리워드앱 설계의 두 가지 핵심 추론**
1. **사업성**: `generatesRevenue=true` 적립원(Ad/Offerwall/CPS/Survey)이 `=false` 적립원(Mission/Game)의 보상 비용을 덮는가? → `metrics`(ARPDAU·eCPM) vs `exchangeRate`·`dailyCap`.
2. **어뷰징 노출**: 어뷰저는 "수익 없는 고보상" 적립원을 노린다. `generatesRevenue=false` + 높은 `reward` + 약한 `gatedBy` 조합이 위험.

## 에이전트 소비 가이드

질문 유형별 진입 파일:

- **"이 적립원이 돈을 버나?"** → 인스턴스 `earnSources[].generatesRevenue` / `revenueModel`
- **"어디를 어뷰징 방어해야 하나?"** → `gatedBy` 비어있고 `generatesRevenue=false`인 항목 + `abusePatterns[].defense`
- **"보상/한도 실제 수치는?"** → 인스턴스에 리터럴이 없으면 `ssot` 포인터를 따라 해당 코드 파일(예: `balance.json`)을 읽는다. **인스턴스의 수치는 스냅샷일 수 있으므로 ssot가 진실.**
- **"개념 정의는?"** → `vocab` 파일의 `definition`(skos:definition).

## SSOT 규약 (드리프트 방지)

변동하는 수치(보상량·일일 한도·환율·레벨 공식)는 인스턴스에 **중복 기재하지 않고** `ssot` 포인터(`파일#경로`)로 참조한다. 진실은 항상 코드 SSOT(`balance.json` 등)에 있고, 온톨로지는 *구조와 관계*를 기술한다. `metrics`는 시점 의존이므로 `asOf` 날짜를 필수로 둔다.

## 검증

```bash
# JSON 유효성
node -e "['vocab/reward-app.ontology.jsonld','schema/reward-app.schema.json','instances/example-app.jsonld'].forEach(f=>JSON.parse(require('fs').readFileSync(f,'utf8')))"

# 스키마 검증 (ajv 필요: npm i -g ajv-cli ajv-formats)
ajv validate -c ajv-formats -s schema/reward-app.schema.json -d instances/example-app.jsonld
```

## 확장

- **새 앱(가상/공개용)**: `instances/<app>.jsonld` 추가 (스키마 준수 + `@context`에 vocab 참조).
- **새 앱(실앱)**: 비공개 repo에 인스턴스를 두고, 이 repo의 T-Box/스키마를 참조만 한다. 실측 지표·어뷰징 방어 디테일을 공개 repo에 커밋하지 않는다.
- **새 개념**: `vocab`에 클래스/속성 추가 → 필요 시 스키마 `enum` 갱신.
- **GitHub 공개**: 이 디렉토리에서 `git init` 후 push. 범용 어휘(T-Box)는 다른 앱·팀이 재사용 가능.
