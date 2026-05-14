---
name: git-branch-inspector
description: >
  現在のGitブランチの変更内容を調査・分析するスキル。
  「ブランチの変更を調べて」「このブランチで何を変えた？」「差分を見せて」
  「コミット履歴を確認して」「変更内容をまとめて」「レビュー準備をして」
  「PRの説明を書いて」「何が変わったか教えて」などのフレーズが出たときは必ずこのスキルを使うこと。
  Gitリポジトリ内での変更調査・差分分析・コミット要約に関するあらゆるタスクで積極的に活用すること。
---

# Git Branch Inspector スキル

現在いるブランチの変更内容を多角的に調査し、わかりやすくまとめるスキル。

---

## 調査の全体フロー

```
1. リポジトリ状態の確認
2. ベースブランチの特定
3. コミット履歴の取得
4. 差分（diff）の分析
5. 変更サマリーの生成
```

---

## Step 1: リポジトリ状態の確認

```bash
# 現在のブランチ名
git branch --show-current

# リポジトリのルートを確認
git rev-parse --show-toplevel

# 未コミットの変更があるか確認
git status --short
```

---

## Step 2: ベースブランチの選択

**必ずユーザーにリストから選ばせること。自動決定しない。**

まず選択肢となるブランチ一覧を収集する：

```bash
# ローカルブランチ一覧（現在のブランチを除く）
git branch | grep -v "^\*" | sed 's/^[[:space:]]*//'

# リモート追跡ブランチ一覧（HEAD を除く）
git branch -r | grep -v "HEAD" | sed 's/^[[:space:]]*//'

# リモートのデフォルトブランチ（参考情報として取得）
git remote show origin 2>/dev/null | grep "HEAD branch" | awk '{print $NF}'
```

収集したブランチ一覧をユーザーに提示し、**`ask_user_input_v0` ツールで選択させる**：

- ローカルブランチと `origin/` プレフィックス付きリモートブランチを合わせてリストアップ
- リモートのデフォルトブランチ（main/master 等）が判明している場合は先頭に表示
- 選択肢が多い場合（10件超）は `main`, `master`, `develop`, `origin/main`, `origin/master` など一般的なものを優先して上位に並べる
- 「その他（直接入力）」も選択肢に加える

例：
> ベースブランチを選んでください：
> - main
> - master
> - develop
> - origin/main
> - その他（直接入力）

ユーザーが「その他」を選んだ場合はブランチ名を直接入力してもらう。
選択されたブランチが存在しない場合はエラーを伝え、再選択を促す。

---

## Step 3: コミット履歴の取得

```bash
BASE=<特定したベースブランチ>

# このブランチのコミット一覧（新しい順）
git log ${BASE}..HEAD --oneline --no-merges

# コミット数
git rev-list --count ${BASE}..HEAD

# 著者・日時も含む詳細
git log ${BASE}..HEAD --pretty=format:"%h %ad %an: %s" --date=short --no-merges
```

---

## Step 4: 差分の分析

### ファイル単位のサマリー（必ず実行）

```bash
# 変更ファイル一覧と追加/削除行数
git diff ${BASE}...HEAD --stat

# 変更の種類別ファイル一覧（Added/Modified/Deleted/Renamed）
git diff ${BASE}...HEAD --name-status
```

### 詳細 diff（大きすぎる場合は省略）

```bash
# 全差分（300行を超える場合はファイルごとに分割して確認）
git diff ${BASE}...HEAD

# 特定ファイルの差分
git diff ${BASE}...HEAD -- <filepath>

# ファイルが多い場合は拡張子ごとにグループ化して確認
git diff ${BASE}...HEAD --stat | sort -k3 -rn | head -20
```

### 未コミット変更も含める場合

```bash
# ステージ済み
git diff --cached

# 未ステージ
git diff
```

---

## Step 5: 変更サマリーの生成

調査結果を以下の形式でまとめる：

```
## ブランチ変更サマリー

**ブランチ名**: <branch>
**ベースブランチ**: <base>
**コミット数**: N件
**変更ファイル数**: N件（追加: N / 変更: N / 削除: N）

### コミット一覧
- <hash> <message>
- ...

### 変更の概要
（変更内容を日本語で3〜5文で説明）

### 主な変更ファイル
| ファイル | 変更種別 | +行 | -行 |
|---------|---------|-----|-----|
| ...     | ...     | ... | ... |

### 注目ポイント
（大きな変更、リファクタリング、新機能、削除など特記事項）
```

---

## よくある追加調査コマンド

```bash
# 特定のキーワードが変更されているか検索
git diff ${BASE}...HEAD -S "keyword"

# 関数/メソッドの変更を追跡
git diff ${BASE}...HEAD -G "def |function |class "

# バイナリファイルの変更確認
git diff ${BASE}...HEAD --name-only --diff-filter=A | xargs file 2>/dev/null | grep -v text

# コンフリクトマーカーが残っていないか確認
git diff ${BASE}...HEAD | grep -E "^[+](<<<<<<<|>>>>>>>|=======)"
```

---

## 注意事項

- `git diff A..B`（2ドット）は B の変更のみ、`git diff A...B`（3ドット）は A から分岐後の変更。ブランチ調査には **3ドット** を使うこと。
- diff が大きい場合（500行超）は、ファイルごとに分割して調査し、要点を絞って提示する。
- ユーザーが「PRの説明を書いて」「変更内容をドキュメント化して」と言った場合は、このサマリーをベースに文書を生成する。
- リポジトリが見つからない場合は、作業ディレクトリを確認してユーザーに報告する。
