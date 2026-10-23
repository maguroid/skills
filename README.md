# skills

エージェント中立なグローバルスキルの正本リポジトリ。各ディレクトリが1スキルで、
エージェント向けの定義は各 `SKILL.md`、人間向けの説明は各スキル内の `README.md`
（あるもののみ）を参照。

- エージェント中立スキルは `$HOME/.agents/skills` と `$HOME/.claude/skills`、
  Claude Code 専用スキルは `$HOME/.claude/skills`、Codex 専用スキルは
  `$HOME/.codex/skills` へのシンボリックリンクで発見させる。新しい端末では
  `./bootstrap.sh` を実行（冪等）。
- スキルの追加・更新・移行の手順は `global-skill-workflow` スキルが定義元。
