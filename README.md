# claude-marketplace-plugin

Claude Code **romis** 마켓플레이스 허브.

## 플러그인 목록

| 이름 | 설명 | repo |
|---|---|---|
| si-project | AI 에이전트 기반 SI 프로젝트 산출물 생성 | [romis9724/si-project](https://github.com/romis9724/si-project) |

### si-project (v2.3.1)

표준 SI 프로젝트 산출물을 자동 생성하는 AI 에이전트 플러그인.

- **7개 스킬**: 프로젝트 초기화, 단계별 문서 생성, 현황 추적, 결정 기록, 준비도 점검 등
- **106개 표준 템플릿**: 7단계 × 12~23건 문서 (착수 → 요구분석 → 아키텍처 → 상세설계 → 구현 → 시험 → 인도)
- **검토자 Subagent** (v2.3.1): 산출물 자동 검토 + review-history 피드백

## 팀 등록 방법

새 SI 프로젝트의 `.claude/settings.json`:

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
    "si-project@romis": true
  }
}
```

또는 수동:
```
/plugin marketplace add romis9724/claude-marketplace-plugin
/plugin install si-project@romis
```
