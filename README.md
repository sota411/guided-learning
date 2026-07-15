# guided-learning

`guided-learning` は、Dan Taylorによる[良いレベルデザインの10原則](https://www.gamedeveloper.com/design/ten-principles-of-good-level-design-part-1-)を学習へ応用したCodex skillです。

学ぶ目的と直近の道筋を示し、説明、想起、応用、フィードバックを一つずつ進めます。難しいときは補助、慣れてきたら挑戦を選べます。学習履歴は `${CODEX_HOME:-$HOME/.codex}/state/guided-learning` に保存され、別のセッションから続けられます。

## インストール

Codexで次のように依頼してください。

```text
$skill-installer を使って https://github.com/sota411/guided-learning/tree/main/guided-learning をインストールしてください。
```

インストール後の次のターンから利用できます。スキルが表示されない場合は、Codexを再起動してください。

## 使い方

テーマだけを指定して始められます。

```text
$guided-learning を使って、Gitのrebaseを基礎から学びたいです。初心者で、今日は20分使えます。
```

資料を渡して学ぶこともできます。

```text
$guided-learning を使って、このURLを教材に統計学を一歩ずつ教えてください: https://example.com/material
```

続きから始める場合は、次のように依頼してください。

```text
$guided-learning で前回の続きを始めてください。
```
