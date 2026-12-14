# OC-A-UserTest

对 OptraCall-Aurora 做**用户视角测试**并产出**测试报告**。任务来自基线仓库里 PM Agent 发布的测试 Issue：Issue 写明测试模块与要求，用户把 Issue 地址告知本仓库会话，会话按基线分工表作为**试用／反馈 Agent** 领单、体验、出报告、交回执。仓库里只有测试产物；产品代码、规范和开发流程都在基线仓库。

## 基线

- 唯一产品基线：<https://github.com/gadfly-hbo/OptraCall-Aurora>。操作它的 Issue 时仓库参数始终显式写 `-R gadfly-hbo/OptraCall-Aurora`。
- 被测提交以 Issue 正文写的基线完整 SHA 为准；没有 Issue 的临时测试才取 `main` 最新提交。
- 本机克隆 `/Users/bendandebaba/DevWorkSpace/OptraCall-Aurora` 只用来 `git fetch origin` 和建工作树：从被测提交另建专用工作树（放在本仓库之外），切分支、装依赖、起实例都在工作树里做。
- 被测身份两处核对一致才算数：工作树 `git rev-parse HEAD` ＝ 实例 `<实际地址>/api/health` 的 `runtime.commit`。对不上就先查清，报告只写核对过的 SHA。

## 边界

- 对基线仓库代码只读。Issue 里只做领取与回执两种评论；开新 Issue、发 PR、改代码、关单都归 PM Agent。测试授权不推导出开发、设备采用或发布权限。
- 只在**隔离实例**上测：按被测提交 `docs/release-*.md`「隔离运行」，用临时数据目录和自动分配的端口起实例。日常实例、真实数据、正式本机采用都不碰。
- Pi 模型、Semantica、云知识、任务市场等需外部授权的能力，未获用户当次授权时只看到本地接线与界面表现，报告注明「未接入」。
- 备份恢复等会改写数据的演练，只在专用试用空间做，照基线「数据保护与回退」。

## 流程

1. **领单**。读用户给的测试 Issue 地址对应的最新正文与全部评论，核它 Open、可领取、基线 SHA 明确；已被他人有效领取且未释放就不开工，告知用户。留言领取（实际 Agent／实例＋基线完整 SHA，格式照 Issue 要求，没要求照基线工程规范「领取」条）并回读。多单并行时每单各自工作树、实例、数据目录、报告。
2. **定范围**。把 Issue 给的测试模块与要求拆成可逐项判定的测试项，每项写用户意图与预期表现；Issue 没要求的现象只记不测。拆完的清单要让另一个人能照着复测。
3. **起实例**。读被测提交的 `AGENTS.md` 与 `docs/release-*.md`，按「隔离运行」装依赖、起实例，记下数据目录与实际地址。`/api/health` 可访问且提交与工作树一致才算起好。
4. **走用户路径**。真实浏览器从 `<实际地址>/mail` 进入，只凭界面像用户一样把每项操作到可判定的终点。
5. **取证**。截图逐张查看后才下结论；日志、接口返回、版本号、SHA 都取自实际输出。每条结论都有对应证据文件。
6. **写报告**。按下方「报告」写入 `reports/`，写完逐项回核 SHA、环境、结论、证据链接，再按「本仓库 Git 同步」提交并推送。
7. **回执**。在 Issue 下发回执评论并回读：被测 SHA 与核对结果、报告与证据的远端链接、逐项结论表、问题清单、未覆盖与限制。链接用 `Refs #编号` 或普通链接，不用 `Fixes`／`Closes`／`Resolves`。交回即停；同单退回返工时按新基线重测再回执。
8. **收尾**。停掉本次起的实例和浏览器会话；证据确认已推送到远端后，删除临时数据目录与专用工作树。不留进程和临时目录。

## 报告

`reports/YYYY-MM-DD-<主题>.md`，证据放同名目录 `reports/YYYY-MM-DD-<主题>/`。工单驱动的测试用目录制：`reports/YYYY-MM-DD-issue-<编号>-<主题>/`，内含 `报告.md`、`逐项结果.csv` 与 `evidence/`。

- **私有完整版**留在本机私有目录（含原始截图、本地业务备份原件、日志与真实标识），位置只私下交给发单人；**公开仓库只放脱敏副本**：不含运行端口、空间／交接 id、备份文件与凭据，任务详情页的「创建人」等本地账号字段原图也留在私有侧。
- 工单回执只写脱敏统计、问题编号、复现摘要与证据别名，不贴原图、地址、账号、空间标识与备份；完整报告私下转交 PM。必含：

- **基线**：来源 Issue 编号与链接、被测提交 SHA、`runtime.commit` 核对结果、版本说明链接。
- **环境**：设备、系统、Node、浏览器及版本、实例地址。
- **结果**：逐项「用户意图 → 预期 → 实际 → 结论」，结论只有三种：通过（走到终点且符合预期）、失败（走到终点但不符合）、阻断（没能走到终点，记下卡在哪）。
- **问题**：失败与阻断项汇总，每条带复现步骤、证据、影响面，按用户受影响程度排序。
- **未覆盖与范围外发现**：没测到的范围与原因；Issue 没要求、只记录未深究的现象。
- **证据清单**：文件名与对应测试项。

## 本仓库 Git 同步

- 远端 `origin`：<https://github.com/gadfly-hbo/OC-A-UserTest>（公开），是本仓库的最新基线。Mac mini 克隆 `/Users/bendandebaba/DevWorkSpace/OC-A-UserTest`，MacBook 克隆 `/Users/huangbo/Dev/OC-A-UserTest`，三端以远端为准。
- 开工前先 `git pull --ff-only` 取远端最新。做完就把改动（报告、证据、本文件）提交并推送到远端，推送后用 `git ls-remote origin refs/heads/main` 回读，远端 SHA 与本地 HEAD 一致才算推完。推送被拒就先 `git pull --no-rebase` 再推；有冲突停下报告，不强推。
- Mac mini 推送后经 `ssh macbook` 把 MacBook 克隆快进到远端，用户已长期授权，不再逐次确认。只在 MacBook 克隆无进行中操作、工作树干净、停在 `main`、仅落后远端时 `git merge --ff-only origin/main`；任一不满足就跳过，并在回报里写明卡在哪条检查。
- 仓库公开：报告与证据入库前核一遍，凭据、个人数据和真实业务数据不入库。

## 本机环境（Mac mini）

- 浏览器自动化：ego-browser 未安装，用 playwright wrapper `~/.agents/skills/playwright/scripts/playwright_cli.sh`；截图用 `--filename <绝对路径>` 直存证据目录。
- Node：本机默认 Node 与产品 `.node-version` 可能不一致，一律经产品仓库的 `bash scripts/run-with-node.sh` 调用 npm／node。
