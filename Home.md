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

- git log --stat ：查看每次提交的简略信息统计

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



