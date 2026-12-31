# Star Companion

> 开源星座与传统文化计算技能集合。
>
> An open-source collection of zodiac and traditional culture companion skills.

**Star Companion** 是一个面向 AI 智能体技能生态的开源项目。当前提供「五行笺」——一个结合八字五行排盘与每日老黄历的生活建议技能。

## 功能特点

- 支持公历与农历出生日期
- 支持 0–23 小时制和十二时辰
- 支持立春、十二节气等节气分界
- 支持八字四柱、日主五行、喜用神与忌神分析
- 输出穿搭颜色、吉利方位、幸运数字、旺运时辰及宜忌参考
- 排盘脚本零第三方依赖，可独立运行
- 支持结构化 JSON 输出，便于集成到其他程序

## 技能：五行笺

**技术标识：** `huangli-daily-advisor`

**中文名称：** 五行笺 · 老黄历每日建议顾问

根据出生年月日时辰排八字五行，并结合当日老黄历，生成更个性化的每日参考：

- 衣着与配色建议
- 今日宜忌事项
- 喜神、财神及有利方位
- 幸运数字与适宜时辰
- 事业、情感与人际提醒

## 安装

### 作为智能体技能安装

下载并解压仓库中的 `huangli-daily-advisor.zip`，将其中的技能目录放入智能体的技能目录：

```bash
unzip huangli-daily-advisor.zip
mv huangli-daily-advisor ~/.workbuddy/skills/
```

技能目录名必须保持为 `huangli-daily-advisor`。安装后重启会话或刷新技能列表。

### 直接使用排盘脚本

解压包后进入技能目录：

```bash
cd huangli-daily-advisor
```

脚本仅使用 Python 3 标准库，无需额外安装依赖。

## 快速使用

在智能体中直接提供出生信息与查询需求，例如：

```text
我出生于 1990 年 5 月 15 日未时，查询 2026-12-01 的开运建议。
```

也可以直接运行排盘脚本。

### 公历生日

```bash
python scripts/bazi_wuxing.py \
  --year 1990 \
  --month 5 \
  --day 15 \
  --hour 14 \
  --calendar gregorian \
  --date 2026-12-01 \
  --json
```

### 农历生日

```bash
python scripts/bazi_wuxing.py \
  --year 1990 \
  --month 5 \
  --day 15 \
  --shichen 未 \
  --calendar lunar \
  --date 2026-12-01 \
  --json
```

农历闰月生日可附加 `--leap`。

## 命令行参数

| 参数 | 说明 |
| --- | --- |
| `--year` | 出生年份，必填 |
| `--month` | 出生月份，必填 |
| `--day` | 出生日，必填 |
| `--hour` | 出生小时，范围 0–23；与 `--shichen` 二选一 |
| `--shichen` | 十二时辰：子、丑、寅、卯、辰、巳、午、未、申、酉、戌、亥 |
| `--calendar` | 历法：`gregorian` 或 `lunar`，默认为公历 |
| `--leap` | 农历闰月生日 |
| `--date` | 查询日期，格式 `YYYY-MM-DD` |
| `--json` | 输出结构化 JSON |

脚本当前支持公历年份 **1900–2100**。

## 项目结构

```text
.
├── README.md
├── LICENSE
└── huangli-daily-advisor.zip
    └── huangli-daily-advisor/
        ├── README.md
        ├── SKILL.md
        ├── scripts/
        │   └── bazi_wuxing.py
        └── references/
            ├── wuxing-knowledge.md
            └── huangli-lookup.md
```

解压后的主要文件：

- `SKILL.md`：技能触发条件与完整工作流
- `scripts/bazi_wuxing.py`：公历/农历排盘及五行分析
- `references/wuxing-knowledge.md`：五行知识与建议规则
- `references/huangli-lookup.md`：老黄历查询与交叉核对规则

## 准确性与适用范围

- 排盘覆盖节气分界、立春节气换年、子初换日、农历闰月及天干地支排盘。
- 黄历内容依赖实时查询；无法获取时会明确降级，不会编造宜忌或吉神方位。
- 所有内容仅用于传统文化与生活参考，不构成医学、心理、法律、财务或其他专业建议。

## 许可协议

本项目基于 [MIT License](LICENSE) 发布。
