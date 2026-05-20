# 📅 Obsidian Work & Internship Tracker (Templater Script)

一个基于 Obsidian **Templater** 插件的动态日记/工作日志模板脚本。

该脚本能够根据你的笔记标题（支持 `YYYY-MM-DD` 格式），自动动态计算并生成当前日期的核心工作指标，包括：
* **标准日期与星期**（自动补零与星期全称）
* **工作周数进度**（基于自定义的入职/项目启动日期自动计算）
* **月度关键节点倒计时**（如：每月 20 号发薪日/汇报日倒计时）
* **月度关键里程碑倒计时**（如：每月 29 号里程碑进度倒计时）

---

## 🚀 核心功能特性

1. **智能标题解析**：自动读取新建笔记的标题作为基准日期。若标题非日期格式，则自动回退并获取当前系统实时日期。
2. **动态周数看板**：以特定项目启动日（脚本默认：2025-12-15）为基准，精确计算当前处于“工作第几周”，特别适合实习生、项目经理记录周期。
3. **周期性目标倒计时**：无需手动修改，自动判断当前日期是否已过本月目标日（20号/29号）。若已过，则自动锁定并计算距离下个月目标日的天数。
4. **标准 YAML 前置属性输出**：完美兼容 Obsidian 的 Metadata（Properties）系统，键名经过规范化引号包裹，确保 YAML 解析 100% 有效。

---

## 🛠️ 安装与使用指南

### 前置条件
本脚本依赖 Obsidian 社区核心插件 **Templater**。请确保你已安装并启用了它。

### 创建模板文件
1. 在你的 Obsidian 库中，找到或新建你的模板文件夹（例如 `Templates/`）。
2. 新建一个笔记，命名为 `Work Log Template`。
3. 将以下代码完整复制到该笔记中：

```javascript

<%*
// 1. 获取标题日期
let title = tp.file.title;
let mBase = moment(title, "YYYY-MM-DD", true);

// 如果标题解析失败，回退到今天
if (!mBase.isValid()) {
    mBase = moment();
}

// 2. 核心计算
// 使用 MM.DD 确保补零，例如 01.31
let dateStr = mBase.format("MM.DD");
let weekday = mBase.format("dddd");

// 工作第-周 (日期 - 2025.12.15)
let target = moment("2025-12-15", "YYYY-MM-DD");
let diffDays = mBase.diff(target, 'days');
let workWeek = Math.ceil(diffDays / 7);

// 到20th还有几天
let next20 = moment(mBase).date(20);
if (mBase.date() > 20) next20.add(1, 'month');
let daysTo20 = next20.diff(mBase, 'days');

// 距离里程碑(29th)还有几天
let next29 = moment(mBase).date(29);
if (mBase.date() > 29) next29.add(1, 'month');
let daysTo29 = next29.diff(mBase, 'days');

// --- 输出属性区 ---
// 注意：对于包含特殊符号的键名，使用引号包裹以确保 YAML 有效
%>日期: "<% dateStr %>"
weekday: <% weekday %>
"工作第": " <% workWeek %> 周"
"到20th还有": " <% daysTo20 %> 天"
"距离里程碑": " <% daysTo29 %> 天"
"实习第": 天
---
