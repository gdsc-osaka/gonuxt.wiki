現在gonuxt開発への参加は、GDSC 阪大支部主催　　Marketing Study Jam参加者に限定させていただいております。ご了承ください。 (2022.02.27現在)

ES = Engineering Staff, Admin = Engineering Manager & MSJ Staff


# 全体の流れ

1. (ES) 担当したい[コンポーネント](https://docs.google.com/presentation/d/13BA7Ol3sZFcLYRL2Gw9d5YMDgsymD20LJo8S_rJViAM/edit?usp=sharing)をSlackで提案
1. (Admin) 実装の難しさと技量を考慮して担当をAssign 
1. (ES) feat-xxブランチを作成、空コミット作成、Push し、[Pull Request](https://github.com/gdsc-osaka/gonuxt/pulls) を Draftで作成
1. (ES) Pull Requestを作成したことを、Adminに連絡
1. (Admin) [GitHub Project](https://github.com/orgs/gdsc-osaka/projects/1) に登録
1. (ES) 実装 !!  (定期的なPush & Issueに実装メモ)
1. (ES) 実装完了 --> Review Request
1. (Admin) Code Review
1. (ES) (Reviewに基づいて修正)
1. (Admin) Approve & Merge

## Step.1 & Step.2: コンポーネントの割り当て

### 実装予定のコンポーネントのリスト
Components&Layout  (順次追加, アクセス権未設定)

### 割り当ての手順

- 上記スライドから担当したいコンポーネントの番号 (No.??) を、Slack #prj-msj-eng に提案してください。
- Engineering Manager (@shirai) が難度と技量を勘案して最終決定をします。
  - 確定したら、スライドに名前を記入します。

## Step.3 & Step.4: 作業ブランチとPull Requestの作成 

### 例: No.1 (PhotoTileLayout)  のコンポーネントの実装

ローカルでの作業:

```bash
# 最新のdevブランチからfeatブランチを分岐
$ git fetch origin -p
$ git checkout -b feat-01 origin/dev

# 空コミットを作成 & Push
$ git commit -m "start: feat-01 (PhotoTileLayout)" --allow-empty
$ git push origin feat-01
```

GitHub上での作業:

1. [Pull Request](https://github.com/gdsc-osaka/gonuxt/pulls)タブを開く
1. `New pull request` から　Pull Requestを作成
  1. テンプレートは以下の通り。
  1. ドラフトとして登録することを忘れずに。

```md
# タイトル: "feat 10: PhotoTile Layout"

## 担当コンポーネント
- [ ] PhotoTileA (m)
- [ ] PhotoTileLST (temp)

## 参考
- https://www.apple.com/
```

Pull requestを作成してから実装を開始し、完了したらreview requestを送ってください。


## 参考: Pull Request
(いずれもマージ済みのもの)

- https://github.com/gdsc-osaka/gonuxt/pull/12
