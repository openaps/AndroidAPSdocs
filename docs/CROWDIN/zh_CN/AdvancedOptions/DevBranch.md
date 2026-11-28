# 开发分支

```{warning}
Dev 分支只用于 AAPS 的进一步开发。它应该在单独的手机上用于测试，<font color="#FF0000">**不能用于实际闭环！**</font>
```

最稳定的 AAPS 版本是 [Master 分支](https://github.com/nightscout/AndroidAPS/tree/master)中的版本。建议在实际闭环时一直使用 Master 分支。

AAPS 的 dev 版本只适合开发人员和测试人员。他们应该能够处理堆栈跟踪（stacktrace）、查看日志文件，也许还会启动调试器，以写出对开发人员有用的错误报告（简单地说：不需要别人帮助、自己知道在做什么的人！）。 Therefore many unfinished features are disabled. To enable these features enter **Engineering Mode** by creating a file named `engineering_mode` in the directory /AAPS/extra. 启用工程模式可能会使闭环完全无法工作。

不过，Dev 分支是一个很好的地方，可以了解哪些功能正在测试，帮助修复错误，并反馈新功能在实际使用中的效果。人们通常会在旧手机和旧泵上测试 Dev 分支，直到确信它稳定为止。任何使用都由您自己承担风险。 When testing any new features, remember that you are choosing to test a still-in-development feature. 请自行承担风险，并认真做好措施，保证自己的安全。

如果您在使用 Dev 分支时发现了错误，或认为出现了问题，请查看 [issues 标签页](https://github.com/nightscout/AndroidAPS/issues)，看看是否有人已经发现了这个问题；如果没有，请自己添加。 The more information you can share here the better (don't forget you may need to share your [log files](../GettingHelp/AccessingLogFiles.md)). 也可以在 [Discord](https://discord.gg/4fQUWHZ4Mw) 上讨论新功能。

dev 版本有过期日期。如果用得很满意，这看起来不太方便，但它是有目的的。 When a single dev version is doing the rounds, it is easier to keep track of bugs that people are reporting. 开发人员不希望出现这样的情况：同时有三个 dev 版本在流传，有些版本修复了错误，有些没有修复，而人们还在继续报告已经修复的错误。

(branch-ci-test)=

## 测试特定分支（branch-ci）

要构建测试分支，请选择 branch-ci，它允许您选择用于创建 APK 的特定分支。当您需要测试 dev 分支时，可以使用这个方法。

![aaps_ci_branch_ci1](../images/Building-the-App/CI/aaps_ci_branch_ci1.png)

![aaps_ci_branch_ci2](../images/Building-the-App/CI/aaps_ci_branch_ci2.png)

(github-pr-test)=

## 测试拉取请求（pull request）中的内容（GitHub CI actions 部署）

从 3.3.2.1.dev 开始可用

- 适合测试人员或帮助测试的人。

```{eval-rst}
.. raw:: html

    <!--crowdin: exclude-->
    <div align="center" style="max-width: 360px; margin: auto; margin-bottom: 2em;">
      <div style="position: relative; width: 100%; aspect-ratio: 9/16;">
        <iframe
          src="https://geo.dailymotion.com/player/x9rdx1q.html?video=x9rdx1q&loop=true&mute=true"
          loading="lazy"
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
          frameborder="0"
          allowfullscreen>
        </iframe>
      </div>
    </div>
```

![aaps_ci_pr_ci](../images/Building-the-App/CI/aaps_ci_pr_ci.png)

- Target repository: the repository that contains the PR, in the format owner/repo. Leave the default **nightscout/AndroidAPS** unless you were told to use another repository (only developers should do this).

- PR number：请输入您要测试的 PR 编号。

- PR reference types：PR 引用类型有两个选项：
    
    - head:
    - 获取 PR 作者分支中的实际内容（即没有任何合并操作的原始提交历史）。
    - 这相当于 PR 分支的原始状态，就像直接从复刻或功能分支获取一样。
    
    - merge:
    
    - 获取 GitHub 预先模拟将 PR 合并到目标分支（例如 dev）后的结果。
    - 这是 GitHub 自动创建的一个虚拟合并提交。
    - 只有当 PR 没有冲突并且可以合并时，这个提交才存在。
    
    - variant:
    
    - 请参阅 [variant](#browserbuild-variant)