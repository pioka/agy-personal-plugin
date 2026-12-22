# agy-personal-plugin

個人用の Antigravity カスタマイズ（ルール・スキル）をまとめたプラグインリポジトリ。

## 構成

- `plugin.json`: プラグインマニフェスト
- `rules/AGENTS.md`: 常時適用するルール定義
- `skills/`: スキル配置用ディレクトリ

## ローカルへの読み込み

`~/.gemini/config/plugins.json` に以下を追加すると読み込まれます。

```json
{
  "entries": [
    {
      "path": "~/repo",
      "include_only": ["agy-personal-plugin"]
    }
  ]
}
```
