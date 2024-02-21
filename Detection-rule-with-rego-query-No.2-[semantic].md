## Rules to point out when environment variables are embedded inside the shell of `jobs.<job_id>.steps.run`

### Problematic code:
```yaml
name: Auto Label Issue
on:
  issue_comment:
    types: [created]

jobs:
  label:
    runs-on: ubuntu-latest
    if: github.event.issue.pull_request
    steps:
      - name: Label issue
        run: |
          COMMENT_BODY="${{ github.event.comment.body }}"
          if [[ "$COMMENT_BODY" == *"bug"* ]]; then
            echo "Labeling as bug"
            # Command to label the issue as a bug
          fi
```

### Correct code:
```yaml

```

Analysis:
```
[
  "Warning: Direct usage of ${{ ... }} in run script detected at jobs.label.steps.0. Use env to set variables.[security-hardening]"
]
```

### Rationale:
`run` スクリプトで `${{ ... }}` を直接使用している場合に警告を発するためのものです。以下のような状況を検出し、警告を出力します

1. スクリプト内で `${{ ... }}` が直接使用されている。
2. スクリプトで環境変数タグ (`env`) を使用していない。

スクリプト内で直接 `${{ ... }}` を使用するのではなく、`env` を使用して変数を設定することを推奨しています。`${{ ... }}` を直接使用すると、COMMENT_BODYが適切にサニタイズまたは検証されていない場合、攻撃者はコメントにコマンドを挿入し、ワークフローが実行されるときに実行することで環境変数をアウトバウンドに持ち出すことができる可能性や重要な情報を削除することができる可能性などがあります。例えば、`"bug; rm -rf /"`というコメントが`rm -rf /`の実行につながる可能性があります。

### Exceptions:

https://www.paloaltonetworks.com/blog/prisma-cloud/github-actions-worm-dependencies/
