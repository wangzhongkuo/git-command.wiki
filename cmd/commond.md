## 常用命令

- git status -s : 紧凑格式状态报告

```
$ git status -s
   M README             //该文件被修改了，但是没有add
  MM Rakefile           //修改后add，add后又修改了
  A  lib/git.rb         //新添加的文件，并且已经add
  M  lib/simplegit.rb   //该文件修改了，并且已经add
  ?? LICENSE.txt        //新创建的文件，还没有被git跟踪         
```

- git diff : 比较已经add之前与add之后的区别，并不能比较commit后的


```
 public class VivoTest extends Adapter {
-       String uri = "/api/PayNotify/VV/500006/";
+       String uri = "/api/PayNotify/VV/500006/" ;
        String game_id = "500006";
        Validator v;

```

- git rm --cached README.MD ：从暂存区移除，但不删除文件

- git rm README.MD ：从暂存区移除，并且删除磁盘文件

- git mv ：移动文件

```
 git mv conf/games.properties doc/

 renamed:    conf/games.properties -> doc/games.properties //需要commit

```

- git log -p -2 ：显示最近两次提交的内容差异

- git log -p file : 查看file文件的历史就该记录

- gitk file : 图形化查看file文件的历史修改记录

- git log --pretty=oneline file : 单行显示file文件的历史提交记录

- git log --stat ：查看每次提交的简略信息统计

- git show <commit_id> : 查看某个提交版本的具体修改内容

- git show <commit_id> <test.java> : 查看某个提交版本中指定file的修改内容

- git commit --amend ：覆盖最近一次提交

```
$ git commit -m 'commit 1.txt'
$ git add 2.txt
$ git commit --amend
```

- git reset HEAD 3.txt : 取消暂存，即取消add，但不会影响任何时间对该文件的修改

- git checkout -- conf/3.txt ：撤销队3.txt的修改到，真正修改了文件

```
$ cat 3.txt
333

$ vim 3.txt
333
333

$ git status
modified:    con/3.txt

$ git checkout -- con/3.txt

$ cat 3.txt
333
```

- git remote -v : 会显示需要读写远程仓库使用的 Git 保存的简写与其对应的 URL

```
$ git remote -v
origin  ssh://wangzhongkuo@172.16.100.90:29418/users/wangzhongkuo (fetch)
origin  ssh://wangzhongkuo@172.16.100.90:29418/users/wangzhongkuo (push)
```

- git remote add pb https://github.com/paulboone/ticgit 添加一个远程Git仓库，并且以pd为alias

- git remote set-url origin ssh://wangzhongkuo@172.16.***.***:***/sdk-agent 修改远程仓库地址

- git clone "url" : 添加为远程库，并且默认以origin为简写，自动设置本地 master 分支跟踪克隆的远程仓库的 master 分支

- git fetch origin ：会从origin远程库抓取所有最新推送的内容，并不能自动合并

- git pull 通常会从最初克隆的服务器上抓取数据并自动尝试合并到当前所在的分支

- git push origin master 推送到远程仓库

- git remote show origin 查看远程仓库

- git tag -a v1.0 -m 'my version 1.0' : 打标签

- git tag : 显示历史标签

- git show v1.0 : 显示指定标签内容

- git reset --hard <commit_id> : 回退本地库版本，会修改文件，即所有文件内容将回到回退版本

- git reflog : 显示版本号变更记录

```
$ git reflog
43561d1 HEAD@{0}: reset: moving to 43561d1c0d0f47edcadc3de0d1c0aec2df80cb23
516e3a2 HEAD@{1}: reset: moving to 516e3a24aa73be9e4e192d7f5885624cf6ae6af2
43561d1 HEAD@{2}: reset: moving to 43561d1c0d0f47edcadc3de0d1c0aec2df80cb23
516e3a2 HEAD@{3}: reset: moving to 516e3a24aa73be9e4e192d7f5885624cf6ae6af2
516e3a2 HEAD@{4}: reset: moving to HEAD
516e3a2 HEAD@{5}: reset: moving to HEAD
516e3a2 HEAD@{6}: commit: 提交4.txt修改
bcd31a9 HEAD@{7}: commit: 修改3.txt
fe97ce5 HEAD@{8}: commit: commit 3.txt
5d1ffd4 HEAD@{9}: commit (amend): commit the 1.txt
62a5f34 HEAD@{10}: commit: commit the 1.txt
dd7c1d7 HEAD@{11}: commit: after mv
43561d1 HEAD@{12}: commit: commit 1
11b4bdb HEAD@{13}: commit (initial): 初始导入，hello world

$ git reset --hard HEAD@{6}
HEAD is now at 516e3a2 提交4.txt修改

```

- git config --global user.name "github's Name" : Git全局配置用户名

- git config --global user.email "github@xx.com" ：Git全局配置邮箱
  
- git config user.name "github's Name" : Git当前仓库配置用户名 

- git config user.email "github@xx.com" ：Git当前仓库配置邮箱

### 本地修改未提交时如何pull

- git stash save "message" : Save your local modifications to a new stash and roll them back to HEAD (in the working tree and in the index)将本地未提交的文件进行保存,并且所有文件回滚到HEAD版本（即本地的最后commit版本）

- git pull : 更新远程库所有最新提交到本地(默认自动合并)

- git stash list : 查看所有stash

- git stash pop : 合并最新的stash 即stash@{0}

- git stash pop --index stash@{3} ：合并指定的stash

- git stash pop stash@{3} : 合并指定的stash

- git pull -X theres : 远程库内容覆盖本地内容

### 回退单个文件
- git reset ea0a19c86012861468f822d1a47e5850d019a92c src/main/java/com/feiliu/sdk/adapter/Validator_Tencent.java
- git checkout src/main/java/com/feiliu/sdk/adapter/Validator_Tencent.java
- git reset 单个文件时，是将该文件的指定commit版本回退至缓存区，但工作目录中的内容并不会回退（修改为回退版本）
- git checkout 单个文件，将工作目录中文件的修改更新为缓存区内的文件内容（相当于撤销相对于缓存区文件的修改）


### 如何回滚已经push到远程仓库的commit
- git revert HEAD : 撤销最近一次提交，但是HEAD会继续向前，即：将最后一次修改还原并提交
- 修改、再次提交本地
- git push origin master:master

