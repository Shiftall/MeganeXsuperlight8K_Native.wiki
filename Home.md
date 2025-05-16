Welcome to the MeganeXsuperlight8Knative wiki!
# 開発向け
本家リポジトリを「upstream」という別名で登録する
```
git remote add upstream https://github.com/sboys3/CustomHeadsetOpenVR.git
```
本家の最新のブランチ・コミット情報を取得、リベース
```
git fetch upstream
git checkout main
git rebase upstream/main
```