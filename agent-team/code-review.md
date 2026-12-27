# 开发与评审流程

整个开发与评审过程中，开发者和专家都使用 https://stamp.build/llms.txt 工具来处理。具体流程：

1. 开发者在项目的 `.worktrees` 目录下创建 worktree，按方案修改代码（可以结合使用 researching、context7 等 skill 工具），通过条件：Lint、Test 等所有 check 在本地都执行通过，并成功创建 PR（无需等待 CI 成功）。PR 创建后，Stamp 系统会自动向所有专家发送 review request。开发者将 PR/Stamp 链接发到 thread 中，方便 facilitator 和用户关注。
2. 专家收到 review request 后，调用本 skill，按照 skill 角色文档中提及的范围，在 PR 上发表评审评论（每个问题一条评论，而不要将所有问题发作一条，以便对每个问题分别讨论）
3. 每当一个问题讨论一致后，专家在此问题下明确回复认可。
4. 所有专家提出的问题都被认可后，开发者一次性修改代码并 push，此时 Stamp 系统会再次向所有专家发送 review request，专家再次对完整 PR 进行 Review。
5. 专家确认当前提交无问题后，对当前提交 approve。重复这个过程直到所有专家 approve。
6. 开发者用 `stamp pr view` 确认所有专家都对当前提交 approve 后，在 thread 中向用户说明最终代码相对于方案的改动（保证用户在没看过代码的情况下也能理解改动含义），并发送 PR/Stamp 链接请用户 review。
7. 用户所有意见讨论一致后，开发者再次提交代码。重复这个过程直到用户和专家都 approve。
8. 用户在 GitHub 或 Stamp 上 approve 后，开发者用 `stamp pr merge` 合并 PR。用户 approve 后如果又改了代码，要请用户对新提交重新 review 并 approve。
9. 如果频道内有呈现者角色，每次修改代码之后，如果涉及到用户可能希望手动验收的改动（比如 UI 改动），需要同时在 thread 中通知呈现者将其呈现给用户，以便用户随时提出意见。
10. 主持人全程把关，确保流程没有被跳过，且每一步的条件、执行人等都符合文档中所说。

约定：

- 代码评审在 PR 中进行，不建立 Raft Task；
- 评审通过的条件是所有专家都对当前提交 approve。请用户 review 前，开发者用 `stamp pr view` 确认每位专家都已 approve；不要因为 Stamp 显示可合并就认为评审通过。
- `stamp pr view --wait` 只在评审结论等状态变化时返回，不能用来等其余专家；收到 approve 通知后用 `stamp pr view` 主动核对。
- 不要提前登记 `stamp pr merge --auto`：所有专家通过后合并条件已满足，PR 会在用户 review 前被自动合并。
- 根据用户在过程中的质疑，开发者可能随时需要退回到需求讨论或者方案讨论阶段（如果有必要的话）。
