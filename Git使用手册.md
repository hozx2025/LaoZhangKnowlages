# Git使用手册

## GitHub.com注册
1、在GitHub.com上注册name "hozx2025"、email "1276696410@qq.com" 

## 配置本地
1、安装本地git和汉化  
（1）Git Bash 设置中文
- 安装 Git：首先需要安装 Git，可以从 Git 官方网站 下载。
- 打开 Git Bash：安装成功后，在开始菜单中找到 Git Bash 并打开。
- 设置语言：在 Git Bash 界面中，右键点击黑色空白区域，选择 Options。在弹出的窗口中，点击左侧的 Window 选项卡，然后在 UI language 下拉框中选择 zh_CN。最后点击 Save 保存设置。

（2）Git GUI 设置中文
Git GUI 本身没有直接的语言设置选项，通过安装汉化包来实现中文界面：
- 下载汉化包：可以从 GitHub 下载 Git GUI 的汉化包。
- 解压汉化包：将下载的汉化包解压，找到 zh_cn.msg 文件。
- 复制文件：将 zh_cn.msg 文件复制到 Git 安装目录下的 mingw64/share/git-gui/lib/msgs 文件夹中。如果没有 msgs 文件夹，需要手动创建一个。
- 重新打开 Git GUI：关闭并重新打开 Git GUI，界面就会变成中文。 

2、配置你的本地git  
强烈建议为每台计算机在本地生成独立的 SSH Key。并将每个SSH Key公钥都添加到 GitHub 账户中，即hozx2025下有对应不同开发机有多SSH Key，并形成多对一的模式。
原文链接：https:# blog.csdn.net/EliasChang/article/details/136561863

（1）生成本地 SSH Key

	ssh-keygen -t rsa -C "1276696410@qq.com"  

执行后，会在C:\Users\ZhangXin\.ssh\中生成id_rsa.pub公钥文件。  
注意：每台机器不同的公钥文件，存储于本地目录中，不存于GitHub.com中。


（2）配置本地用户名和邮箱

>邮箱是你github的注册邮箱，用户名是你github的用户名  

在GitBash中运行：  

	git config --global user.email "1276696410@qq.com"  # 配置邮箱
	git config --global user.name "hozx2025"  # 配置用户
	git config --global push.autoSetupRemote true  # 设置链接远程
	git config --global credential.helper store # 设置账号密码全局有效

	git config --global user.name # 查看配置的用户名
	git config --global user.email # 查看配置的用户邮箱

（2）配置GitHUB SSH Key  
	
	ssh -T git@github.com # 测试ssh链接

（3）Git链接远程GitHub
Git链接远程GitHub有2个协议：https和Git，https每次连接需输入账户密码，git协议不需要，将Push的连接协议由https改为Git协议，否则不能Push（看情况）。  
如 ssh -T git@github.com 正常，但push 报“Could not read from remote repository” 。表明目前协议为 只有git协议才可以使用ssh-keys文件，从而实现一键git push。https协议只支持账户密码输入。  
Windows github使用ssh密钥访问出现error in libcrypto等问题https:# blog.csdn.net/Wxx1213383851/article/details/137590435


检查当前协议：

	git remote -v  # 查询协议
	如应答：https:# github.com/hozx2025/MyGit 则表明为https协议
	如应答：git@github.com:hozx2025/MyGit 则表明git协议


修改协议：    

    git remote set-url origin git@github.com:hozx2025/MyGit 
  

    git  config --get remote.MyGit.url   # 查询协议
	   	答：https:# github.com/hozx2025/MyGit # https协议
    
    再次查询后
	    答：git@github.com:hozx2025/MyGit # git协议,此时可以Push


（4）Git编辑配置文件保存密码

Windows 配置项写入到 "C:\用户\.gitconfig" 文件中（本用户有效）。 使用文本编辑器直接加入password

    git config --list --show-origin # 查看本机所有配置

## 分支管理策略  
链接：https://www.zhihu.com/question/383986945/answer/2228385085
### 主分支：  
代码库有且只能有一个主分支，所有提供给用户使用的正式版本，都在这个主分支上发布
### 开发分支：
日常开发要在开发分支上完成。开发完成经测试可以发布后，合并到主分支。一般命名为Develop
### 临时性分支：
临时创建的分支，一般命名为temp-* 
### 功能分支：
从开发分支检出，开发完某个功能后，合并回开发分支，一般命名为feature-* 
### 预发布分支：
正式发布版本之间（合并到主分支之前），可能需要一个预发布的版本进行测试。预发布分支从Develop分支上检出，预发布结束后，合并回开发分支，随后合并到主分支，命名一般采用release-*
### 修补Bug分支：
软件正式发布后，难免会出现bug，这时就需要创建一个分支，进行Bug修补。修补Bug分支从主分支检出，修补结束后合并进开发分支，随后合并到主分支。命名一般采用fixbug-*

## Git使用规范
每次开发新功能都要新建一个分支，并在新分支上开发 分支修改后，提交commit，撰写提交信息。  
分支开发的过程中，要经常与主干保持同步合并commit：分支开发完成后，很可能有一堆commit，但是合并到主干的时候，往往希望只有一个（或最多两三个）commit，这样不仅清晰，也容易管理推送到远程仓库 发出Pull Request请求，等待管理员合并代码。

## 常用命令
链接：https://www.zhihu.com/question/594294987/answer/1962603849362682244

### 目录 
- 开始一个新任务
- 提交和推送改动
- 合并别人的改动到我本地
- 解决冲突
- 回滚和保命操作
- 多人协作提测上线

### 场景一：开始一个新任务在真实公司开发里，常见的流程：
1、拉取最新代码（保证你的起点是全新的主分支）  
    
	git checkout main
	git pull origin main
2、新建你的任务（功能）分支（名字加需求号或关键字）  

	git checkout -b feature/user-login
就是这两步，你已经进入新任务编程状态。别去纠结git init、.gitignore、各种 config，这些在公司都是配置好的。  
### 场景二：提交和推送改动做完代码改动（或者阶段性改动）
你需要提交到本地，然后推到远程。  
1、查看改动文件  

    git status
看到红色的是未跟踪文件，绿色是已经 staged 的。

2、添加到暂存区   

	git add file1.py file2.py
    或者直接全部
    git add .
	git status
3、提交到本地仓库   
 
    git commit -m "feat: 用户登录接口添加校验逻辑"
4、推到远程分支  
    
	git push origin feature/user-login
到这一步，你已经能把代码推到公司 GitLab/GitHub/Bitbucket 上，等别人 Code Review。日常工作里，这就是日常循环操作。  
### 场景三：合并别人的改动到我本地别人的代码被合到主分支了
你需要同步过来更新自己的开发分支。  
     
	git checkout main
	git pull origin main
	git checkout feature/user-login
	git merge main
如果有冲突 Git 会告诉你文件名，你手工改，然后：  
    git add conflicted_file.py
	git commit
其实我们在团队里，这个场景用的比教程里那些复杂的 fetch/rebase 还多，因为它简单直观。
### 场景四：救命操作（回滚、撤销）
这是新人最怕但是必须备着的技能。因为在真实项目里，一不小心就把别人的改动覆盖，或者提交了错误代码。撤销本地未提交的改动：  
	
	git checkout -- filename
这个用来还原某个文件到上一次提交的状态。撤销本地提交但没推送：
	
	git reset --soft HEAD~1
或者彻底删掉改动
	
	git reset --hard HEAD~1
回滚到某个历史版本（本地）：
	
	git reset --hard <commit-id>
紧急撤销远程分支上的坏版本（慎用，通知团队）：  

	git revert <commit-id>
这个会生成一个新的提交，反向操作坏的提交，安全性更高。  
真实项目里，这些是救命技能，比起学一堆历史原理，它可以保证你上班不背锅。  
### 场景五：上线/提测集成团队在上线或提测时,通常是合分支到主分支或者某个 release 分支。
常见做法：  

    git checkout main
	git pull origin main
	git merge feature/user-login
	git push origin main
上线分支通常是由 DevOps 或版本管理同事操作，你只需要确保提交是干净的、冲突都解决了。
### 我在团队里推行的三个习惯我带团队时，为了减少 Git 引发的线上事故，推了三个习惯，这对任何开发团队都通用：
1、提交信息必须规范用前缀feat、fix、refactor、docs等，让别人一眼看到你改了什么。feat: 实现用户密码加密存储,fix: 修复登录接口 token 失效问题。  
2、每次合并前必须拉最新主分支避免推送旧代码覆盖线上改动。  
3、推送前本地跑一遍测试数据科学项目里就是跑一下主流程脚本，后端项目就是跑 test case。  

## 命令集
参考https:# www.cnblogs.com/anding/p/16987769.html

	          ∕------add-------↘       ∕------commit-------↘     ∕------push-------↘             
	工作区-------(status)----暂存区-------(log)---------本地库-------------------远程库
	         ↖----rm cached---∕                                             ↖---fetch/clone---∕ 
	         ↖---------------checkout---------------------∕  
	         ↖----------------------------------pull--------------------------------∕  

### 指定一个目录，右键使用GIT BASH
    git init  # 在当前目录下初始化,创建一个新的Git仓库(repository)
### Git目录管理
    Git init后，所有命令均只管理本目录下文件，不包括子目录，如 git add . # 表示将本目录下文件加入暂存区

	git status # 查看当前目录的修改状态，显示有关哪些文件被修改、添加或删除的信息
	git add <目录名> # 要将”目录”添加到暂存区中
 
### 单个文件添加和提交
#### * 单个添加新文件
    git add filename  # 只能是工作区目录下的文件，注意!!!当文件变更后，需要重新add，后commit才能是新的内容，即commit只是从暂存区写入本地库 
    git commit -m "提交注释内容"
#### * 多个文件自动添加和提交
    git commit -a -m "提交注释内容" # -a选项可将所有被修改或者已删除的且已经被git管理的文档提交到仓库中。千万注意!!! -a不会造成新文件被提交，只能修改。

### 查询显示工作目录和暂存区的状态	查询加入暂存区文件
	git status
	git diff  # 查看工作区和暂存区之间的差异
	git diff --cached  # 查看暂存区和最后一次提交之间的差异

### 查询显示提交到本地库的状态
	git log --oneline # 查看历史提交记录。--oneline 选项来查看历史记录的简洁的版本。
	git blame <file>  # 以列表形式查看指定文件的历史修改记录。

### 各提交后的版本穿梭(版本回退)
	* git reset --hard [索引值]  # 可切换到任意版本[推荐使用这个方式]
	* git reset --hard HEAD^  # 只能后退，一个 ^ 表示回退一个版本，两个^ 表示回退两个版本，依次类推
	* git reset --hard HEAD~n # 只能后退，n表示后退n个版本

	* git reset --soft  # soft参数是指将本地仓回滚到Y版本，但是暂存区和工作区保持不变。此时本地仓回滚到Y版本号commit完成的那一刻。
	* git reset --mixed  # 表示本地仓和暂存区，都回滚到Y版本号。工作区代码不受影响。
	* git reset --hard  # 本地仓、暂存区、工作区，三区都回滚。

<b> 切记！！！工作区有未提交的代码时不要用这个命令，因为工作区会回滚，你没有提交的代码就再也找不回了。 </b>

### 远程库操作
	* git clone <repository-url>  # 克隆仓库：用于从远程仓库克隆项目到本地。 
	* git push <remote-name> <branch-name>  # 推送更改：将本地分支的更新推送到远程仓库。
	* git pull <remote-name> <branch-name>  # 拉取更新：从远程仓库拉取最新的更改并合并到本地分支。

### 分支操作
checkout这个命令命令用于在不同的分支之间切换、恢复文件、创建新分支等操作。   

	* git checkout -b <new-branch-name>  # 创建一个新分支 <new-branch-name> 并立即切换到新创建的分支。 
	* git checkout <branch-name>  # 从当前分支切换到指定的分支 <branch-name>。 
	* git checkout -- <file>  # 将工作区指定文件<file>恢复到最近一次提交时的状态，丢弃所有未提交的更改，这对于撤销不需要的更改非常有用。 
	* git checkout <commit-hash>  # 你可以使用提交的哈希值 <commit-hash> 来切换到特定的提交状态。这将使你进入"分离头指针"状态，只能查看历史记录，而不能进行分支操作。通常情况下，不建议在分离头指针状态下工作，因为更改可能会丢失。

### 高级命令
	* git rebase <branch-name>  # 变基：命令用于重新应用一系列提交到另一个分支上。  
	* git revert <commit-id>  # 撤销更改：命令用于撤销某次提交的更改。  
	* git stash git stash apply  # 暂存更改：用于暂时保存未提交的更改。 
	* git grep "text to search"  # 查找文本：用于在项目中搜索文本。  
	* git gc  # 垃圾回收：用于优化本地仓库的结构。  
	* git fsck  # 文件系统检查：用于检查文件系统的完整性。  

# 命令大全
* git init                                                  # 初始化本地git仓库（创建新仓库）   
* git config --global user.name "xxx"                       # 配置用户名   
* git config --global user.email "xxx@xxx.com"              # 配置邮件   
* git config --global color.ui true                         # git status等命令自动着色   
* git config --global color.status auto   
* git config --global color.diff auto   
* git config --global color.branch auto   
* git config --global color.interactive auto   
* git config --global --unset http.proxy                    # remove  proxy configuration on git   
* git clone git+ssh:# git@192.168.53.168/VT.git             # clone远程仓库   
* git status                                                # 查看当前版本状态（是否修改）   
* git add xyz                                               # 添加xyz文件至index   
* git add .                                                 # 增加当前子目录下所有更改过的文件至index   
* git commit -m 'xxx'                                       # 提交   
* git commit --amend -m 'xxx'                               # 合并上一次提交（用于反复修改）   
* git commit -am 'xxx'                                      # 将add和commit合为一步   
* git rm xxx                                                # 删除index中的文件   
* git rm -r *                                               # 递归删除   
* git log                                                   # 显示提交日志   
* git log -1                                                # 显示1行日志 -n为n行   
* git log -5   
* git log --stat                                            # 显示提交日志及相关变动文件   
* git log -p -m   
* git show dfb02e6e4f2f7b573337763e5c0013802e392818         # 显示某个提交的详细内容   
* git show dfb02                                            # 可只用commitid的前几位   
* git show HEAD                                             # 显示HEAD提交日志   
* git show HEAD^                                            # 显示HEAD的父（上一个版本）的提交日志 ^^为上两个版本 ^5为上5个版本   
* git tag                                                   # 显示已存在的tag   
* git tag -a v2.0 -m 'xxx'                                  # 增加v2.0的tag   
* git show v2.0                                             # 显示v2.0的日志及详细内容   
* git log v2.0                                              # 显示v2.0的日志   
* git diff                                                  # 显示所有未添加至index的变更   
* git diff --cached                                         # 显示所有已添加index但还未commit的变更   
* git diff HEAD^                                            # 比较与上一个版本的差异   
* git diff HEAD -- ./lib                                    # 比较与HEAD版本lib目录的差异   
* git diff origin/master..master                            # 比较远程分支master上有本地分支master上没有的   
* git diff origin/master..master --stat                     # 只显示差异的文件，不显示具体内容   
* git remote add origin git+ssh:# git@192.168.53.168/VT.git # 增加远程定义（用于push/pull/fetch）   
* git branch                                                # 显示本地分支   
* git branch --contains 50089                               # 显示包含提交50089的分支   
* git branch -a                                             # 显示所有分支   
* git branch -r                                             # 显示所有原创分支   
* git branch --merged                                       # 显示所有已合并到当前分支的分支   
* git branch --no-merged                                    # 显示所有未合并到当前分支的分支   
* git branch -m master master_copy                          # 本地分支改名   
* git checkout -b master_copy                               # 从当前分支创建新分支master_copy并检出   
* git checkout -b master master_copy                        # 上面的完整版   
* git checkout features/performance                         # 检出已存在的features/performance分支   
* git checkout --track hotfixes/BJVEP933                    # 检出远程分支hotfixes/BJVEP933并创建本地跟踪分支   
* git checkout v2.0                                         # 检出版本v2.0   
* git checkout -b devel origin/develop                      # 从远程分支develop创建新本地分支devel并检出   
* git checkout -- README                                    # 检出head版本的README文件（可用于修改错误回退）   
* git merge origin/master                                   # 合并远程master分支至当前分支   
* git cherry-pick ff44785404a8e                             # 合并提交ff44785404a8e的修改   
* git push origin master                                    # 将当前分支push到远程master分支   
* git push origin :hotfixes/BJVEP933                        # 删除远程仓库的hotfixes/BJVEP933分支   
* git push --tags                                           # 把所有tag推送到远程仓库   
* git fetch                                                 # 获取所有远程分支（不更新本地分支，另需merge）   
* git fetch --prune                                         # 获取所有原创分支并清除服务器上已删掉的分支   
* git pull origin master                                    # 获取远程分支master并merge到当前分支   
* git mv README README2                                     # 重命名文件README为README2   
* git reset --hard HEAD                                     # 将当前版本重置为HEAD（通常用于merge失败回退）   
* git rebase   
* git branch -d hotfixes/BJVEP933                           # 删除分支hotfixes/BJVEP933（本分支修改已合并到其他分支）   
* git branch -D hotfixes/BJVEP933                           # 强制删除分支hotfixes/BJVEP933   
* git ls-files                                              # 列出git index包含的文件   
* git show-branch                                           # 图示当前分支历史   
* git show-branch --all                                     # 图示所有分支历史   
* git whatchanged                                           # 显示提交历史对应的文件修改   
* git revert dfb02e6e4f2f7b573337763e5c0013802e392818       # 撤销提交dfb02e6e4f2f7b573337763e5c0013802e392818   
* git ls-tree HEAD                                         # 内部命令：显示某个git对象   
* git rev-parse v2.0                                        # 内部命令：显示某个ref对于的SHA1 HASH   
* git reflog                                                # 显示所有提交，包括孤立节点   
* git show HEAD@{5}   
* git show master@{yesterday}                               # 显示master分支昨天的状态   
* git log --pretty=format:'%h %s' --graph                   # 图示提交日志   
* git show HEAD~3   
* git show -s --pretty=raw 2be7fcb476   
* git stash                                                 # 暂存当前修改，将所有至为HEAD状态   
* git stash list                                            # 查看所有暂存   
* git stash show -p stash@{0}                               # 参考第一次暂存   
* git stash apply stash@{0}                                 # 应用第一次暂存   
* git grep "delete from"                                    # 文件中搜索文本“delete from”   
* git grep -e '#define' --and -e SORT_DIRENT   
* git gc   
