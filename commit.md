## 拉取最新代码
```shell
git stash push -m "Temp save before rebase"
git pull --rebase

git stash pop

```

## 提交代码

```shell
git add .
git commit -a -m 'init'

output=$(git pull --rebase 2>&1)
echo "$output"
if echo "$output" | grep -q "CONFLICT"; then
  echo "❗️出现冲突，请手动解决冲突后执行："
  echo "  git add <file>"
  echo "  git rebase --continue"
  exit 1
fi

git push origin main

```