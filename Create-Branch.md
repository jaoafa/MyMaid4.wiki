ここでは、 IntelliJ IDEA を使用したブランチの作成方法について解説します。

ブランチとは、そのリポジトリの作業を並行して同時に行える作業場を作成することです。[第 2 話 ブランチとは？ - itstaffing エンジニアスタイル](https://www.r-staffing.co.jp/engineer/entry/20190719_1) の説明が分かり易いと思います。(全部を読まなくても大丈夫です)

## 1. IntelliJ IDEA を開き、右下のブランチマークをクリックします

![](images/Create-Branch/open-branches.jpg)

IntelliJ IDEA を開き、右下の ブランチマーク ![](images/Create-Branch/branch-icon.png) をクリックして下さい。

## 2. リポジトリをリモートから同期します

![](images/Create-Branch/fetch-branch-btn.jpg)

GitHub 上にある最新状態と同期するためにフェッチボタン ↙ を押してください。

## 3. `upstream/master` を元としてブランチを作成します

同期（フェッチ）が終わったら、「リモートブランチ」の `upstream/master` をクリックして、「選択したブランチからの新規ブランチ」をクリックして下さい。

`upstream/master` がない場合は、次の手順で追加して下さい。

![](images/Create-Branch/define-remote-upstream.jpg)

1. プロジェクトを右クリックし、 `Git` -> `リモート管理` と進む
2. `+` を押し、名前に `upstream` 、 URL に `https://github.com/jaoafa/MyMaid4.git` と打ち込む
3. `OK` を押し登録する

## 4. ブランチ名を入力し、ブランチを作成します

![](images/Create-Branch/create-branch-window.jpg)

表示される `upstream/master からブランチを作成` というウィンドウの `新規ブランチ名` にお好きなブランチ名(英数字・スラッシュ・ハイフン・アンダーバーのみ使用可能？)を入力して下さい。

ブランチ名には様々なつけ方がありますが、基本的には自分が理解できる名称であれば大丈夫です。Tomachi は以下のような付け方をするように心掛けています

- 新規コマンド・機能追加
  - 対応する issue がある場合: `feature/issue-<IssueのId>-<コマンド・機能名>`
  - 対応する issue がない場合: `feature/<コマンド・機能名>`
- コマンド・機能の修正
  - 対応する issue がある場合: `fix/issue-<IssueのId>-<コマンド・機能名>-<端的な修正内容単語>`
  - 対応する issue がない場合: `fix/<コマンド・機能名>-<端的な修正内容単語>`

## 5. ブランチが作成されたことを確認します

![](images/Create-Branch/checkout-branch.jpg)

下のほうに `upstream/master から新規ブランチ <作成したブランチ名> をチェックアウトしました` と表示され、右下のブランチ名が作成したブランチ名に変わっていれば成功です。
