# claude-marketplace-plugin

Claude Code **team-tools** 마켓플레이스 허브.

## 플러그인 목록

| 이름 | 설명 | repo |
|---|---|---|
| si-project | SI 프로젝트 산출물 생성 (7 skills, 106 templates) | [romis9724/si-project](https://github.com/romis9724/si-project) |

## 팀 등록 방법

새 SI 프로젝트의 `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "team-tools": {
      "source": {
        "source": "github",
        "repo": "romis9724/claude-marketplace-plugin"
      }
    }
  },
  "enabledPlugins": {
    "si-project@team-tools": true
  }
}
```

또는 수동:
```
/plugin marketplace add romis9724/claude-marketplace-plugin
/plugin install si-project@team-tools
```
