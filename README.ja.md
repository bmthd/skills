# skills

エージェント CLI (Claude Code / OpenCode / Cursor) 向けのスキル集。

[English version here](README.md)

## Install

```bash
npx skills add bmthd/skills
```

特定のスキルだけ入れる場合は `-s` で指定します。

```bash
npx skills add bmthd/skills -s worktree -s fix-pr
```

更新は `npx skills update` で行えます。

## Skills

スキルは対象読者で分けています。`dev/` はソフトウェア開発向け、`utility/` は開発とは無関係な日常作業向けで、そのうち macOS 用が `utility/mac/` です。

### Development

| Skill | 日本語訳 | 用途 |
| --- | --- | --- |
| [`assure-review`](skills/dev/assure-review/SKILL.md) | [日本語](skills/dev/assure-review/SKILL.ja.md) | 約束した挙動を実行で確かめ、壊すとテストが落ちるかを見て、足りないテストを渡す |
| [`break-review`](skills/dev/break-review/SKILL.md) | [日本語](skills/dev/break-review/SKILL.ja.md) | 使い捨ての作業ツリーで差分を壊しに行き、再現できた不具合だけを指摘する |
| [`commander`](skills/dev/commander/SKILL.md) | [日本語](skills/dev/commander/SKILL.ja.md) | メインセッションを指揮に徹させ、実作業をすべてサブエージェントに委譲する |
| [`dispatch-issues`](skills/dev/dispatch-issues/SKILL.md) | [日本語](skills/dev/dispatch-issues/SKILL.ja.md) | GitHub Issue を検索・トリアージし、並列作業用に振り分ける |
| [`fix-pr`](skills/dev/fix-pr/SKILL.md) | [日本語](skills/dev/fix-pr/SKILL.ja.md) | レビュー指摘・CI 失敗・コンフリクトを解消し、PR をマージ可能にする |
| [`fork-to-worktree`](skills/dev/fork-to-worktree/SKILL.md) | [日本語](skills/dev/fork-to-worktree/SKILL.ja.md) | この会話を新しい worktree に移し、文脈をすべて持ったまま resume して続ける |
| [`look-review`](skills/dev/look-review/SKILL.md) | [日本語](skills/dev/look-review/SKILL.ja.md) | 差分が触る画面をブラウザで撮り、スクショで再現できた崩れだけを指摘する |
| [`merge-queue`](skills/dev/merge-queue/SKILL.md) | [日本語](skills/dev/merge-queue/SKILL.ja.md) | 複数の PR を GitHub Merge Queue 相当の手順で順にマージする |
| [`pair-dev`](skills/dev/pair-dev/SKILL.md) | [日本語](skills/dev/pair-dev/SKILL.ja.md) | 動いているアプリを 共有の画面で一緒に見て指摘を直し、CI・マージ・調査・横展開は裏で進める |
| [`pr-anywhere`](skills/dev/pr-anywhere/SKILL.md) | [日本語](skills/dev/pr-anywhere/SKILL.ja.md) | 任意の GitHub リポジトリを、チェックアウトしていない端末からでも変更して PR を出す |
| [`worktree`](skills/dev/worktree/SKILL.md) | [日本語](skills/dev/worktree/SKILL.ja.md) | 新しいブランチと git worktree を作り、隔離された作業場所を用意する |

### Mac utilities

| Skill | 日本語訳 | 用途 |
| --- | --- | --- |
| [`import-youtube-music`](skills/utility/mac/import-youtube-music/SKILL.md) | [日本語](skills/utility/mac/import-youtube-music/SKILL.ja.md) | YouTube の楽曲をダウンロードし、タグとカバーアートを付けて macOS の Music.app ライブラリに取り込む |

各スキルには日本語訳 `SKILL.ja.md` が併置されています。frontmatter も訳してあるので、
エージェントがスキルを読み込む前に提示する `description` まで日本語で読めます。
エージェントが実際に読み込むのは英語版の `SKILL.md` だけで、日本語訳は内容を把握するための参考用です。

## License

MIT
