## 開発の流れ
1. ブランチを作成する
    1. mainブランチを最新にする
        1. mainブランチに切り替える  
        `git checkout main`
        1. mainブランチを最新にする  
        `git pull `
    1. ブランチを作成する  
    `git checkout -b [作成するブランチ名]` ※作成するブランチ名は [ブランチ名について](#ブランチ名について) を参照  
    例. `git checkout -b feature/profile_page`
1. 実装する
1. リモートに反映する
    1. カレントブランチを確認  
    `git branch` ※上記で作成した作業ブランチ内にいればOK
    1. 変更を確認する  
    `git status`
    1. コミットしたいものをインデックスに登録する  
    `git add [登録したいファイル/ディレクトリ名]` ※  
    参考: [サル先生のGit入門-ワークツリーとインデックス](https://backlog.com/ja/git-tutorial/intro/04/)
    1. コミットする  
    `git commit -m "内容がわかるコメント"`  
    例. `git commit -m "プロフィールページ追加"`  
    1. リモートに反映する  
        - 作成したブランチを初めてpushする場合  
        `git push --set-upstream origin [ブランチ名]` 
        - 2回目以降  
        `git push`


## ブランチ名について
ブランチ名は`feature/[作業箇所がわかるような名称]`にしてください。  
例. プロフィールページを作成する場合 -> feature/profile_page

## コミットの粒度について
コミットの粒度はできる限り小さく (1機能単位に) してください。  
例.  
`git status`

```
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   routes/index.js

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	routes/login.js

no changes added to commit (use "git add" and/or "git commit -a")

```
=> routes/index.js と routes/login.js がインデックスへ登録されていないものとして表示されている  

routes/index.js はトップページに関する機能、routes/login.js はログインページ関する機能なので、機能単位でコミットする場合以下のようになる  

1. `git add routes/index.js`

1. `git commit -m "トップページ"`