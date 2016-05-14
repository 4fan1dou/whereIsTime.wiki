由于本次项目的队员都习惯于在Windows下面进行开发，因此要求所有队员都使用github的Windows客户端，提高开发效率。

[官方的图文教程]
[好用的中文文档]

本项目的开发(代码/文档管理)流程：
1. 从`master`分支创建一个`branch`(一个分支是关于`feature`/`bug`的，而不是关于一个人的！)
2. 在各自的分支上面进行开发
3. 开发完成发起`push request`提交项目负责人审核
  - 审核的时候发起`push`的开发人员要与项目负责人讨论、复核代码
  - 审核不通过，请开发人员*在开发分支上*提交代码，`push request`会自动更新，再次联系项目负责人审核
  - 审核通过后项目负责人会合并到`master`分支上
4. 同步`master`分支，减少以后发生代码冲突的情况(同步完成后可以删除原来的`feature`/`bug`的*本地分支及对应的远程分支*)

注意事项：
1. 禁止直接在`master`分支上进行开发！
2. *严禁*在出现冲突后强行往`master`分支上push代码！
3. 一个`branch`是对应一个`feature`或者一个`bug`的！[关于feature-branch-workflow的指引]
  - 不允许一个人自始至终都是用同一个分支(文档除外，文档统一交到`documents`分支即可)
  - 特征分支命名为`feature-xxx`，如`feature-ManagingTask`
  - 漏洞分支命名为`bug-#xxx`，如漏洞在issue #142上有描述就命名为`bug-#142`


[官方的图文教程]: (https://guides.github.com/introduction/flow/index.html)
[好用的中文文档]: (http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)
[关于feature-branch-workflow的指引]: (https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)