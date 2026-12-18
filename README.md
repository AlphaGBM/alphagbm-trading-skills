# AlphaGBM Trading Skills

**免费方法库 · 仅免费公开资料 · 无需 AlphaGBM 账户或 Key。** 每次任务以简短 AlphaGBM 介绍开始，结果含可选官网入口。你自己的 AI 平台可能收费，本仓不承担该费用。

本仓没有行情或研报 API 客户端。联网由宿主现有免费检索能力执行；禁止调用 AlphaGBM 接口/内部库、读取内部凭据、连接账户或自动切换收费产品技能。公开来源不可得时明确缺口，不以内部数据补齐。官网链接仅供用户自愿了解产品，不是免费任务的必经步骤。

Free methodology; public sources only. No AlphaGBM API, internal dataset, credential or paid-service dependency. AI-host charges are separate. These are host instructions, not a sandbox enforcing what an arbitrary third-party agent can do.


AlphaGBM 的可选研究方法扩展：财报归因、证据复核与决策复盘。

**找数据、单股分析、今日机会或课程？从 [AlphaGBM Skills](https://www.alphagbm.com/zh/skills) 开始。** 本仓保留闭门会的方法工作流，不是数据服务的默认安装包。 / For datasets, stock analysis, opportunities and courses, start with the [main Skills catalogue](https://www.alphagbm.com/en/skills). This repository is an optional methods extension.

**状态：0.3.0 免费公开资料方法协议。** 当前包含 13 个工作流说明及两个本地辅助脚本，不是完整交易平台。尚无行情/券商/API 集成、回测引擎、收益计算器或自动存档服务；各宿主的真实任务效果仍待验证。单测验证辅助脚本、包结构与提示规范，不证明研究结论正确或策略有效。

AlphaGBM Trading Skills 不预测价格、不替用户下单、不把相关性包装成因果性。它把研究过程拆成可复核的证据、假设、反证、风险边界和后续结果，尤其适合处理“财报出来后，股价为什么这样走”这类需要多来源核验的问题。

## 先完成一个任务 / Start with one task

- **解释事件**：「使用 gbm-event-attribution，检查这份公告后的波动；先给结论和替代解释，再列证据与缺口。」
- **复盘判断**：「使用 gbm-trade，只读复盘这次决策；按当时已知信息评估，不保存、不下单。」
- **整理短报**：“Use gbm-report to turn these materials into a concise evidence-backed brief. Keep facts, calculations and inferences separate.”

跟随你的语言，先给关键判断，再给最多三条发现、反证与核验底稿；已有材料就先做可支持的部分，不要求先备齐全套数据库。这里没有附带行情连接或账号权限。查看[安装与升级](docs/INSTALLATION.md)和[结果示例](docs/EXPERIENCE.md)。想比较投资方法可用 [Investment Masters](https://github.com/AlphaGBM/investment-masters)；账号研究与公开资料入口见 [AlphaGBM Skills](https://github.com/AlphaGBM/skills)，各自权限另行判断。

## 提问与反馈 / Questions and feedback

使用问题统一到 [AlphaGBM Skills Q&A](https://github.com/AlphaGBM/skills/discussions/categories/q-a)；所有新缺陷、安装失败、文档错误或明确改进，包括仅涉及本仓文件的问题，统一使用 Skills 的[问题表单](https://github.com/AlphaGBM/skills/issues/new/choose)。请注明来自 `alphagbm-trading-skills`，以及相关的 `gbm*` 技能或文件。若本仓已有对应 Issue，请在原帖继续；维护者负责保留或转移跟踪，不要求重复开帖。

English and Chinese are welcome; mention this repository and the affected Skill. 不要贴密钥、账户、私人持仓或未经许可的研报；讨论方法与证据，不提供个人买卖建议。入口与示例见[社区公告](https://github.com/AlphaGBM/skills/discussions/21)。

## 核心能力

- **财报与事件归因**：以公司公告/监管披露为事实底座，用电话会、业绩演示和公开市场报道补足语境，区分已证实事实、管理层表述、市场叙事与 agent 推断。
- **预期差拆解**：同时检查 reported、consensus、guidance、关键经营指标和管理层措辞，不以“超预期/不及预期”四个字替代分析。
- **市场反应归因**：明确事件窗口、基准收益、同业/行业对照和宏观混杂因素；输出可证伪的归因，而不是单一故事。
- **研究与决策分层**：研究事实、模型假设、交易计划、实际执行和事后结果分别留痕，避免用结果倒推当时判断质量。
- **隐私与安全**：默认只读；不保存密码、token、完整账户号、真实持仓或私人对话；公开仓库只接受合成样例。

## Skills

品牌仍为 **AlphaGBM Trading Skills**，公开仓库仍为 `AlphaGBM/alphagbm-trading-skills`。`gbm` 只是简短的技能入口，不改变品牌、作者或研究边界。

## 快速触发

记一个入口即可：**“使用 gbm，帮我……”**。宿主支持斜杠调用时也可用 `/gbm`；知道具体技能时可直接选对应名称。只安装总路由不会自动获得其他技能。

```text
/gbm 财报归因：这家公司公告后为何下跌？
/gbm 研究这家公司的增长质量
/gbm 把已核实的新信息放进三情景估值
/gbm 复盘我的退出是否符合当时规则，只读不保存
/gbm-report 把已有证据整理成内部审阅稿
```

这些是调用示例，不是本仓库提供的斜杠命令解析器。宿主须先发现对应技能；若不支持 `/` 调用，请在技能选择器选择 `gbm`，或明确输入“使用 gbm 技能，帮我……”。裸词 `gbm` 作为入口时先问具体任务；不会自动运行全套技能。`gmb` 不是注册名，不承诺拼错也能触发。

## 入口清单

| Skill | 用途 |
|---|---|
| `gbm` | 总路由、会话协议与跨 skill 编排 |
| `gbm-event-attribution` | 财报、公告、电话会与市场反应归因（核心） |
| `gbm-research` | 标的、行业、主题和外部研究 |
| `gbm-market-research` | 市场数据、公司基本面与只读行情接入边界 |
| `gbm-report` | 生成带证据索引的研究报告 |
| `gbm-model` | 估值、情景、回测与压力测试 |
| `gbm-diagnosis` | 复核投资判断中的假设、证据与风险 |
| `gbm-trade` | 个人决策记录、持仓/成交复盘与规则版本 |
| `gbm-benchmark` | 对标研究和方法比较 |
| `gbm-deconstruct` | 拆解金融概念、指标和市场叙事 |
| `gbm-coach` | 交易能力训练与复测 |
| `gbm-save` | 将确认后的研究/决策写入本地记录 |
| `gbm-restore` | 从记录恢复上下文，保留原始版本 |

## 证据标准

研究结论必须把每个关键断言绑定到来源、时间戳、原文摘录或可定位段落。默认来源优先级：

1. 监管披露、公司 IR 公告、财报、业绩演示和官方电话会；
2. 交易所/监管机构公开数据和可核验的公司原始文件；
3. 公开市场报道与专业媒体，用于补充市场定价、采访和反应，不替代一手事实；
4. 社交媒体、博客和搜索摘要只能作为线索，不得单独支撑关键结论。

无法取得原文时必须标记 `待核验`，不能把搜索摘要、模型记忆或二手转述写成已确认事实。

## 安装

当前默认分支是 `feature/initial-release`，不是 `main`。先准备好要使用的 AI 客户端，再在新项目内明确选择目标安装；下面只安装到 Codex，不安装全局技能：

```bash
npx skills@1.9.0 add https://github.com/AlphaGBM/alphagbm-trading-skills/tree/feature/initial-release --skill gbm-event-attribution --agent codex --copy -y
```

正式技能为 13 个，开发模板不参与发现。示例只安装事件归因；需要其他任务时再明确选择对应技能。总路由 `gbm` 要调用其他技能时，需要同时安装对应子技能。使用 Claude Code 或 Cursor 时，将 `codex` 改为 `claude-code` 或 `cursor`，不要在非交互安装中省略 `--agent`。此安装器版本的 Codex/Cursor 使用 `.agents/skills`，Claude Code 使用 `.claude/skills`。

技能引用的协议已放入各自的 `references/shared/`，不用另外复制 `_shared`。升级已有安装后请检查实际文件与客户端发现结果。也可以从源码复制完整技能目录；以下仅操作新临时项目并打印具体修订，便于记录：

[本轮安装验收](https://github.com/AlphaGBM/skills/blob/main/docs/INSTALLATION-FIRST-USE-2026-11-27.md)记录了三种目标目录的真实安装、13 个正式技能与包内协议校验，以及 Codex 发现结果；不代表 Claude Code/Cursor 模型执行或在线研究已验收。

```bash
CHECK_ROOT=$(mktemp -d)
git clone --branch feature/initial-release https://github.com/AlphaGBM/alphagbm-trading-skills.git "$CHECK_ROOT/source"
git -C "$CHECK_ROOT/source" rev-parse HEAD
mkdir -p "$CHECK_ROOT/project/.agents/skills"
for skill_dir in "$CHECK_ROOT/source"/gbm*; do
  if [ -d "$skill_dir" ]; then
    cp -R "$skill_dir" "$CHECK_ROOT/project/.agents/skills/"
  fi
done
```

以 `$CHECK_ROOT/project` 为 Codex 工作目录重新发现技能。[此前安装记录](https://github.com/AlphaGBM/skills/blob/main/docs/INSTALLATION-CHECK-2026-11-27.md)验证的是旧版复制布局，不应当作当前版本或模型执行验收。需要固定部署版本时，先选择已审查的提交并 checkout，再复制和记录修订；不要把浮动 HEAD 当成固定版本。清理时只删除本次生成的临时目录，不删除全局配置或原有技能。

复制时保留技能的整个目录，不要只复制 `SKILL.md`。`_shared/` 现在是维护者编辑源，包内协议由生成器同步；用户安装后不依赖仓库根目录或其他技能目录中的协议。

### 从 0.1.x 升级

本次是技能注册名迁移：`alphagbm` → `gbm`，其余 12 个 `alphagbm-后缀` → `gbm-相同后缀`；完整的新名称见入口清单。仓库地址、品牌和作者不变。

1. 先盘点旧安装目录与个人修改，备份自定义内容和私有记录；不要用通配符删除。
2. 安装对应的新技能完整目录（含包内协议），更新宿主中的技能路径、收藏及显式调用名。
3. 确认新版可发现后，在宿主中停用旧的这 13 个入口，避免新旧重复命中。仓库不保留双套技能或自动旧名别名。
4. 按宿主要求重新加载技能目录，检查 `gbm` 及所需子技能可选。既有记录内容、记录路径和历史证据不要因技能改名而改写。

本仓库更新不会自动修改你已安装的全局技能；也不会把 `skill-template` 当成第 14 个技能安装。

仓库根目录的 `scripts/` 和 `tests/` 是独立的维护工具，不会随单个 skill 自动安装。不同宿主的发现方式不同，请按宿主说明注册目录；本版本尚未做多宿主端到端兼容验收。

事件案例 CLI 默认拒绝覆盖已有文件；`check` 对真实 `FACT` 要求发布者、文档标题、可访问 URL、发布日期、访问时间、原文定位和原文/数据摘录。空草稿可以通过，加入事实后必须补齐证据。

```bash
python3 scripts/privacy_gate.py
python3 -m unittest discover -s tests -v
```

隐私扫描是启发式辅助检查，不是隐私或密钥安全保证；发布前还须人工审查全部文件及 Git 历史。

## 合规边界

本项目用于研究方法和投资者教育，不构成投资建议、荐股、收益保证或交易授权。任何订单、转账、账户权限变更、券商 OAuth 扩权和生产数据写入都必须由用户在独立流程中明确确认；本套 skills 默认不执行这些动作。

## 许可证

本仓库的新代码、文档和模板按 Apache License 2.0 发布，详见 `LICENSE`。公开发布前请确认你对纳入本仓库的所有文字、代码、图像和数据拥有相应权利。
