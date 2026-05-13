# claude-marketplace-plugin

Claude Code **romis** 마켓플레이스 허브.

## 플러그인 목록

| 이름 | 설명 | repo |
|---|---|---|
| si-project | AI 에이전트 기반 SI 프로젝트 산출물 생성 | [romis9724/si-project](https://github.com/romis9724/si-project) |
| si-devops | 개발 인프라 단계별 구축 (Bastion·GitLab·Nexus·Jenkins·보안·관측성·앱) | [romis9724/si-devops](https://github.com/romis9724/si-devops) |

### si-project (v2.3.1)

표준 SI 프로젝트 산출물을 자동 생성하는 AI 에이전트 플러그인.

- **7개 스킬**: 프로젝트 초기화, 단계별 문서 생성, 현황 추적, 결정 기록, 준비도 점검 등
- **106개 표준 템플릿**: 7단계 × 12~23건 문서 (착수 → 요구분석 → 아키텍처 → 상세설계 → 구현 → 시험 → 인도)
- **검토자 Subagent** (v2.3.1): 산출물 자동 검토 + review-history 피드백

### si-devops (v1.0.0)

개발 인프라를 단계적으로 구축하는 AI 에이전트 플러그인. 한국 SI / 온프레미스 환경 친화.

- **4개 스킬**: devenv-core(Bastion·GitLab·Nexus·Jenkins), devenv-security(SonarQube·ZAP·Trivy), devenv-observe(Prometheus·Grafana·Loki·SkyWalking), devenv-app(앱·DB·CI/CD)
- **권장 순서**: core → security(선택) → observe(선택) → app
- **단일/멀티 서버** 모드 지원, 포트 충돌 자동 회피

## 팀 등록 방법

새 프로젝트의 `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "romis": {
      "source": {
        "source": "github",
        "repo": "romis9724/claude-marketplace-plugin"
      }
    }
  },
  "enabledPlugins": {
    "si-project@romis": true,
    "si-devops@romis": true
  }
}
```

필요한 플러그인만 골라서 활성화해도 됩니다.

또는 수동:
```
/plugin marketplace add https://github.com/romis9724/claude-marketplace-plugin
/plugin install si-project@romis
/plugin install si-devops@romis
```
