# git基本操作
## git基本命令
***
## git常用操作
### 1. 创建仓库并推送到github/gitee

## 2. clone远程仓库到本地

### 3. 从远程仓库复制某些文件/文件夹

1）复制文件

```
wget <url>
example:
        wget https://gitee.com/hao_ji_peng/super_computing/raw/master/test/test.sh
```
2）复制文件夹
Git1.7.0以后加入了Sparse Checkout模式，因此以下操作需要git版本1.7.0以上。
具体实现如下：
1. 首先创建空仓库：
```
mkdir new_folder 
cd new_folder 
git init 
git remote add -f origin <url>
```
2. 将远程Git Server URL加入到Git Config文件中：
```
git config core.sparsecheckout true # 也可直接修改 .git/config文件  
```

3. 将要Check Out的文件或文件夹添加到 .git/info/sparse-checkout 文件中（文件不存在的话就创建一个）
```
echo your_dir >> .git/info/sparse-checkout 

# your_dir为要下载的文件或文件夹，要填写完整路径，如 LSTHF/final_structure/1.CONTCAR.vasp
```
4. 从想要的分支中将项目拉下来：
```
git pull origin master
```
相关链接：[git官网-Sparse checkout](https://git-scm.com/docs/git-sparse-checkout#_sparse_checkout)
***
## git常见问题
### 1. push到远程分支被拒绝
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
### 2. fatal: 远程 origin 已经存在。
原因: git远程地址配错，执行以下命令删除并重新配置
```
git remote rm origin
git remote add origin <url>
``` 