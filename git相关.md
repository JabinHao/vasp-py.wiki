# git基本操作
# git基本命令
***
# git常见问题
## 1. push到远程分支被拒绝
错误提示：
```
 ! [rejected]        master -> master (non-fast-forward)
error: 无法推送一些引用到 'git@gitee.com:hao_ji_peng/super_computing.git'
提示：更新被拒绝，因为您当前分支的最新提交落后于其对应的远程分支。
提示：再次推送前，先与远程变更合并（如 'git pull'）。详见
提示：'git push --help' 中的 'Note about fast-forwards' 小节。
```  
原因一般是远程分支修改，与本地不匹配，解决方法如下：
```
git fetch origin
git merge origin/master
***

```
*** 
## 2. fatal: 远程 origin 已经存在。
原因: git远程地址配错，执行以下命令删除并重新配置
```
git remote rm origin
git remote add origin <url>
``` 