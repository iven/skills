---
name: researching
description: |
  做调研时使用：查外部事实、技术选型和比较，并给出带来源的结论。

  应在以下场景主动使用：
  - 用户提出产品需求时
  - 搭建代码脚手架、引入新依赖，需要技术选型时

  <example>
  user: "帮我设计一下多个 worktree 如何共享编译缓存"
  assistant: 我来调研一下社区是否有现成方案，使用 Skill tool 调用 researching skill
  </example>
---

# Researching

调研的产出是外部证据支持的结论，而不是复述模型记忆或本地文件。做完调研后，用户应能顺着来源核对每条判断。

## 调研方法

* **先做网络搜索**：模型训练数据容易过期，本地文件也只能反映当前仓库或这台机器上的情况，所以外部事实（版本、API、价格、政策、工具现状等）要优先通过网络搜索确认最新情况。本地文件仍然可以查看，尤其是在调研对象就是本地仓库或本机的时候。
* **搜索关键词不要预设答案**：关键词只写要查的问题关键字，例如想要查 rust 跨 worktree 缓存方案，应该搜索「rust worktree cache」而不是「sccache Rust cache across git worktrees SCCACHE_BASEDIR paths」或者「Cargo CARGO_TARGET_DIR shared between different checkouts worktrees fingerprint stale artifacts path package」，否则搜索结果就只会出现预设的方案。
* **技术选型要看多类信号**：不要只凭一个指标或一篇博客下结论。综合参考 GitHub stars、包管理器下载量、首次/最新更新时间、HN / Reddit 上的讨论，以及 HN 或博客里的第三方横向评测。它们分别反映项目的热度、实际采用情况、真实使用体验和方案之间的取舍；证据有冲突时把冲突写出来，不要强行得出单一结论。
* **技术选型要多角度综合考量**：不要因为当前够用、够简单、是官方方案等原因就选用某个方案，而是结合社区趋势、性能、未来需求等，选择最前沿的技术。比如假设开发爬虫，Python urllib 虽然可用，但 httpx 不管是从社区维护度、性能、功能等方面都更符合实际生产项目，那就不应该使用 urllib。

## 结论

* 每项重要判断附上来源链接，并标明依据是实测、文档/源码，还是推断；推断要明确写成推断。
* 只写查到的内容；没有查到就直说没查到，不要用训练数据补全。
