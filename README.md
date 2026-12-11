# Scientific Response (学术性回答)

> **告别千篇一律的碎片化清单，重塑严谨、沉稳、自洽的学术论文语体。**  
> *A multi-platform Agent plugin to transform AI responses into publication-ready, natural academic prose.*

---

## 为什么需要 Scientific Response？

你是否也常对 AI 助手在学术讨论时的“思维惯性”感到头疼？
- 无论多深刻的学术问题，AI 总喜欢用机械生硬的“1、2、3”或“首先、其次、最后”把逻辑切得支离破碎；
- 啰嗦车轱辘话连篇，一句话拆成三种说法反复翻炒凑字数，空话套话挤占核心论述；
- 在严谨的物理或数学讨论中，频频出现“就像……一样”的口语化比方，甚至夹杂轻浮的表情符号；
- 中文回答夹杂大量不必要的外文单词，中英文混排严重破坏汉语阅读的流畅感与严肃性；
- 关键数学公式与正文符号脱节，滥用冒号与分号作为伪列举工具，导致段落间缺乏真正的学术推演与语义过渡；
- 代码展示杂乱无章，行内与行间代码随意穿插，伴随着一堆废话连篇的行号逐步解说清单。

**Scientific Response** 专为科研人员、研究生、高校学者及学术论文写作者打造。它不仅是一组提示词约束，更是一套从**结构逻辑、信息密度控制、自动语言对齐、语体纯正度、代码排版规范、标点句式到公式排版与文献引用**的完整学术表达体系。

---

## 核心特性

- **告别条目列举，回归纯正学术段落**  
  彻底禁用无序列表（Bullet Points）与编号清单（Numbered Lists），强制 AI 以国际顶级学术期刊的自然段落展开学术论述。

- **高信息密度与杜绝车轱辘话（拒绝啰嗦凑字）**  
  严格保障语篇的经济性与高学术信息密度，严禁换汤不换药地反复重复同一含义来水字数。每一句话必须承载具有增量价值的学术论点或论据；前置前提一旦明确，后续语篇必须立即推进逻辑推导，杜绝同义反复与循环论证。

- **单段单一逻辑单元与严密语篇递进**  
  确保每一个段落专注于一个核心学术论点。句子之间通过显式学术连词与承接词逻辑相扣，前后自洽，杜绝碎片化拼贴。

- **智能自适应中英文，零手动配置**  
  无需在使用时手动切换语言！模型自动根据用户的当前输入及上下文历史进行语言检测与精准对齐：输入中文即返回纯正流利的学术汉语，输入英文即返回地道标准的国际期刊英文。

- **语言纯正与术语首次诠释规范**  
  中文回答时严格减少非必要的中英文夹杂，杜绝生硬混排；对于专业术语建立统一的“首次出现”规范：
  - 中文语境下首次出现时统一标注为：`中文名称 (英文缩写, 英文全称)`，例如：*逐线辐射传输模型 (LBLRTM, Line-By-Line Radiative Transfer Model)*；
  - 英文或独立缩写首次出现时标注为：`英文缩写 (英文全称)`；
  - 仅在首次登场时进行详细诠释，后续正文一律使用规范术语本身，绝不反复赘述。

- **行内与行间代码排版规范**  
  在涉及算法演示、工程调用或脚本说明时，严格遵循标准化 Markdown 排版：
  - 变量名、函数签名、指令片段等行内要素必须使用行内代码包覆，如 `` `print('Hello, World!')` ``；
  - 完整脚本、算法实现或命令流必须使用带语言标识的独立代码块包裹，如 ```` ```python ```` 或 ```` ```shell ````；
  - 围绕代码的解读必须通过连贯自然的论述段落展开，严禁退化为“第一步、第二步”的代码逐行念经清单。

- **行间与行内数学公式规范搭配**  
  核心物理方程与推导公式独立行间排版，推导参数与标量行内自然嵌入；公式中出现的每一个符号、角标与物理量，在正文中必须逐一严格定义。

- **规范学术标点与丰富句式韵律**  
  严禁将分号或冒号滥用为伪列举分隔符；主谓宾结构完备，长短句式错落有致，避免模板化与机械句型。

- **纯正客观的学术语体**  
  杜绝通俗比方、双引号隐喻和随意修辞，杜绝表情符号削弱论文严肃性，确保文风客观、沉稳、严谨。

- **标准 Author-Year 引用格式**  
  正文中严格采用国际通行的作者-年份制引用格式，引用的全部学术文献统一汇编于文末的参考文献列表中。

---

## 跨平台安装指南 (Installation)

本插件严格遵照 **Agent Skills Standard** 与各大 AI Coding Agent 官方插件规范构建，现已全面测试并支持 **Antigravity**、**Codex / ChatGPT** 与 **Claude Code**。

### 1. Google Antigravity (AGY)

#### 方式 A：作为全局插件安装（推荐）
克隆本仓库到你的全局 Antigravity 插件目录即可永久全局生效：
```bash
git clone https://github.com/HelyaHsiung/scientific-response.git ~/.gemini/config/plugins/scientific-response
```

#### 方式 B：作为项目级插件安装
在你的项目根目录下，克隆至 `.agents/plugins/` 目录：
```bash
git clone https://github.com/HelyaHsiung/scientific-response.git .agents/plugins/scientific-response
```

#### 方式 C：仅安装核心 Skill
如果你只希望在 Antigravity 中加载该技能，可以直接复制技能目录：
```bash
git clone https://github.com/HelyaHsiung/scientific-response.git
cp -r scientific-response/skills/scientific-response ~/.gemini/config/skills/
```

> **验证测试**：在终端运行 `agy plugin validate ~/.gemini/config/plugins/scientific-response`，将显示 `✔ Validation passed`。

---

### 2. OpenAI ChatGPT / Codex

将本仓库添加至 Codex 本地市场源并完成安装：

```bash
# 1. 添加远程仓库为市场源
codex plugin marketplace add HelyaHsiung/scientific-response

# 2. 从市场源中安装插件
codex plugin add scientific-response@scientific-response
```

> 若从本地克隆目录安装，也可在仓库根目录下运行：
> ```bash
> codex plugin marketplace add ./
> codex plugin add scientific-response@scientific-response
> ```

---

### 3. Anthropic Claude Code

在 Claude Code 中通过本地市场或 Git 仓库完成接入：

```bash
# 1. 克隆仓库至本地
git clone https://github.com/HelyaHsiung/scientific-response.git
cd scientific-response

# 2. 校验插件完整性并添加本地市场
claude plugin validate .
claude plugin marketplace add ./

# 3. 安装并启用插件
claude plugin install scientific-response@scientific-response
```

---

### 4. 通用 Agent Skills CLI (Cross-Platform)

如果你的开发环境支持开放的 [Agent Skills 规范](https://github.com/addyosmani/agent-skills.git)（广泛支持各类兼容 Agent 终端）：

```bash
npx skills add HelyaHsiung/scientific-response --global
```

---

<div align="center">
  <img src="example.png" />
</div>

## 许可证

本项目基于 [MIT 许可证](LICENSE) 开源。欢迎在学术研究与工程实践中自由使用与改进。
