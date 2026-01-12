# 目次
- [基本方針](#基本方針)
- [Gitの作業フロー: 新規ブランチ作成～PRのmerge](#Gitの作業フロー-新規ブランチ作成PRのmerge)
- [Git チートシート](#git-チートシート)
- [FAQ](#FAQ)
- [Githubについて](#Githubについて)

# 基本方針

- **CLI(コマンド)でGitを操作しましょう**
  - GUIでGit操作できるツールは色々あります
  - しかし、今回はGitの仕組みを理解するという意味でも積極的にコマンドで操作をしていきましょう
- **VSCodeの機能も活用しましょう**
  - CLI中心で操作と言いましたが、今回使用するVSCodeにもGUIの機能はあります
  - プラグインを入れることで出来ることを増やせますが、慣れるまでは「現在のブランチ確認・選択」「add」「commit」くらいまでにしましょう(授業で習った範囲)
  - 色々便利に出来るので気になったら調べてみましょう
      - ~~別に、CLIだけで操作しても構わんのだろう？~~
- **ブランチの命名は「どんな作業内容かわかる」程度でOK**
  - ブランチ名は自由につけられます
  - ただ、機能がわかる範囲でつけましょう
  - 単語の区切りは**ケバブケース(xxx-yyy-zzz)**
  - **feature/XXX**、**fix/YYY**など意味や機能で階層化して区切っていく記載方法もあります
    - 現場によっては厳密にルール化されているところもあったりします。~~私は出会ったことないです~~

***

# Gitの作業フロー: 新規ブランチ作成～PRのmerge

チームでGitの作業をするうえで **"最低限"** 把握しておくべき流れを記載しておきます。  
※リモートリポジトリがある前提

## ① 個人の開発環境で作業を始めるその前に

1. mainブランチの内容を**最新状態**にする : mainブランチを選択（`git switch main`）している状態で `git pull origin main (もしくは git pull)`
2. mainブランチから**新規の個人作業用のブランチ（以下、作業ブランチ）** を作成 : `git branch feature/new-branch`
3. 作業ブランチに**切り替える** : `git switch feature/new-branch`

以下のコマンドで「新規作成＋切り替え(2と3)」がまとめて実行できます

```
// 新規作成と切り替えをまとめて実行
git switch -c feature/new-branch
```

```
// main最新化
git switch main
git pull origin main

// mainから作業ブランチ作成＋切替
git branch feature/new-branch
git switch feature/new-branch
もしくは
git switch -c feature/new-branch
```

以上が準備のために必要になるコマンドです。  
作業ブランチに切り替わっていることを確認して作業を進めましょう。

## ② 作業が進んだのでコミット・プッシュがしたい

1. 作業ブランチで編集したファイルを **ステージング** : `git add .`(← 新規・編集の内容を全部Addするコマンド)
2. ステージングした編集ファイルを **コミット** : `git commit -m "コメントを入れてください"`
3. 作業が終わったら作業ブランチを **プッシュ** : 初回：`git push -u origin feature/new-branch` 2回目以降：`git push`

```
git status    // 編集ファイルが存在する＋作業ブランチを選択しているか確認
git add .     // 全ファイルをステージング（特定のファイルを選ぶ場合は直接指定）
git status    // コミットしたいファイルがステージされていることを確認
git commit -m "コメントを入れてください"
git push -u origin feature/new-branch
（2回目以降は git push でOK）
```

無事に push ができていれば、Github上でも作業ブランチが確認できるはずです。  
※合間で `git status` などで状態確認をすると安全です。積極的にやっていきましょう。  
以下は Github上の作業手順になります。

## ③ Github上での作業（PR作成）

1. Githubで作業するリポジトリを開く
2. 画面上部に **"作業ブランチ名 had recent pushes less than a minute ago"** 的な黄色い枠が出ているので `Compare&Pull request` ボタンを押す
3. Pull Request作成画面が出てくるので、「タイトル」「説明文」を記入して `Create Pull Request` ボタンを押す
4. 中身を確認して問題ない（作業内容が適切に入っている、コンフリクトしていない）状態であれば　`Merge pull request` ボタンを押す

これでリモート上にあるmainブランチ（origin/main）に作業内容が反映されました。  
この時点で（必要であれば）メンバーへ周知しましょう。

## ④ 作業内容が反映された リモートmain(`origin/main`) をローカルに落としてくる

1. mainブランチに切り替え(①-1の手順)を行い、最新化をしておく
1. マージされて不要になった作業ブランチを削除する : `git branch -d feature/new-branch`
1. （もし作業中のブランチ `feature/new-branch-2` があれば）作業ブランチに切り替える : `git switch feature/new-branch-2`
1. 作業ブランチに 最新化されたmain を取り込む : `git merge main`

```
// mainに切り替えて最新化する
git switch main
git pull origin main

// 取り込み終わった作業ブランチを削除
git branch -d feature/new-branch

// 作業ブランチにmainを取り込む（途中の作業ブランチがあった場合。無ければ気にしなくてOK）
git switch feature/new-branch-2
git merge main
```

ローカルの mainブランチ にも作業内容が反映されました。  
**これで安心して次の作業ができるね！！！！！！！！！！！！！！！！！！！！！！！！！(①に戻る)**

## 番外編：作業③ PRでコンフリクトしてしまった！


---

# Git チートシート

とりあえず開発でよく出てくるものを抜粋して書いておきます。   
↓のように他にもたくさんコマンドはあるのでざっと見ておくとどんなことができるか分かるかしれません。分からないかもしれません。  
（現時点で使う必要は無いです。後学のために）  
https://qiita.com/TaaaZyyy/items/b2b68aec99789374a204

## ステータス確認
```
git status
```

### ログ確認
```
git log
git log --oneline  // 一行表示
```

### ブランチ確認
ローカル環境にあるブランチ一覧と現在のブランチが分かります 
```
git branch
```

### ブランチ作成
```
git branch <ブランチ名>
```

### ブランチを切り替える
```
git switch <ブランチ名>
```

### ブランチ作成＋ブランチ切り替え
```
git switch -c <ブランチ名>  // 一行で作成、切り替えを同時にできる
```

### 変更したファイルをすべてステージングして、ファイルをコミットする
```
git add .
git status
git commit -m "コミットメッセージ"
```

### プッシュ
```
git push origin <ブランチ名>
もしくは
git push -u origin <ブランチ名>　// -u を付けたら以降は git push でOK
```

### マージ（A に B を取り込む）
```
git switch <取り込む先ブランチ(A)>    // Aに切り替える
git merge <取り込みたいブランチ(B)>   // AにBをマージ
```

コマンドでのマージは「ローカルにある最新状態の main の差分を作業ブランチに反映させること」を想定しています。  
作業ブランチの内容を main ブランチへマージしたい場合は `Pull Request` を使用してください。  

### 打ち消しコミット
```
git revert <コミットのハッシュ値>
```
特定のコミットで変更になった内容を消すように追加でコミットを作ってくれます。  

#### **※ハッシュ値: コミットを識別するためのID**  
git log や Github で確認できます。  
48文字の長いバージョンと7文字の短縮バージョンがあり、基本的でどちらを使ってもOK  

例）ハッシュ値: 11700d671ef5dc569f47c11b44cc4e0e73daa8d6
- **`git log` で探したい場合**
  - コマンド実行後、該当コミットの `commit xxxxxxxx~` の部分
```
$ git log
commit 11700d671ef5dc569f47c11b44cc4e0e73daa8d6 (HEAD -> feature/add-news-css-2, origin/feature/add-news-css-2)
Author: nagata-t <nagata.takahisa19@gmail.com>
Date:   Mon Jan 12 03:13:15 2026 +0900

    コメント追加
```

- **PRで探したい場合**
  - 該当コミットのURLにアクセスして確認（PushしてPRを作っている前提。作る前でも確認はできるけど今回は省略）  
1. 確認したいコミットを含むPRにアクセス  
  例）https://github.com/TamakiRyotaro/gyoza-fes_c/pull/88  
1. タイトル一覧の下にある Commits タブをクリック  
  以下の様なURLに遷移します。  
  例）https://github.com/TamakiRyotaro/gyoza-fes_c/pull/88/commits  
1. 該当コミットを選択  
  IDを確認したいコミットをクリックして遷移  
  例）[コメント追加](https://github.com/TamakiRyotaro/gyoza-fes_c/pull/88/commits/11700d671ef5dc569f47c11b44cc4e0e73daa8d6) に遷移されます  
1. コミットのページ内に `commit 11700d671ef5dc569f47c11b44cc4e0e73daa8d6` という表示があるのでそれがIDになります  
  
PR経由以外に、ブランチ毎のコミット一覧から確認する等、他の方法もありますが、  
ひとまずプッシュ済み・PR作成済みであれば上記方法で簡単に確認できます。

# FAQ
## リモートにあるブランチをローカル環境へ落としたい
Giた君「Gitえも～ん！リモートだけにあるブランチを手元に落としたいよ〜！」  
Gitえもん「しかたないなぁGiた君。じゃあ switch で落としてくるからよく見るんだよ」

1. `git fetch origin` で最新のリモートの内容を取得する（念のためしておきましょう）
2. `git branch -r` でリモートに落としたいブランチがあるか確認できます（しなくてもOK）
3. `git switch -c feature/new-branch --track origin/feature/new-branch` でリモートブランチと同じ名前のローカルブランチを作成＋切り替え

## コミットした内容を消したい
Giた君「Gitえも～ん！commitする内容間違っちゃったよ〜！」  
Gitえもん「しかたないなぁGiた君。基本的にcommitは消すんじゃなくて上書きするんだよ。そっちの方が安全なんだ」

1. 消したいcommitのハッシュ値を調べる
2. git revert <コミットのハッシュ値> で打ち消しコミットを作成(revertなんたらってコミットが生成されます)
3. 生成されたコミットをプッシュ

他にも消す・やり直す方法はありますが↑だけで問題ないです。  
（詳細についてはチートコードに記載しています）

---

# Githubについて

## Pull Requerst について

### `Compare&Pull request` ボタンがリポジトリのページに出てこない（黄色枠）
作業フローの中で、PRの作成方法は  
**リポジトリページの画面上部に出てくる「黄色い枠の `Compare&Pull request` ボタンをクリックして作成する」**  
という手段をとっていますが、状況によっては出てこないケースがあります。  

出てこない場合は以下の手順でPRを作成してください。  
- 画面上部の `Pull Request` → `New pull request` をクリック
- base は mainのまま、compare を <マージしたい作業ブランチ> に変更
- 画面下に出ている内容が想定通りであれは、 `Create pull request` をクリック

あとは通常通り「タイトル」「説明」を追加してください。

## その他
### ファイル最終行で警告が出ている
Githubではファイルの最終行に改行をいれないと警告が出ます。  
赤色の通行止めマークみたいなものがファイルの一番下に出ているはずです。  
[※理由はこちら（気にしなくていいです）](https://qiita.com/raiga0310/items/8a0df87ecb3e0b0c676a)    
  
本来は気にしたほうが良いですが、現在の開発環境（VSCode）のオートフォーマットで最終行を削ってしまいます。  
そのため今回の運用では「気にしない！」方針で進めます。  

  

