# match-analysis

一个用于足球比赛数据复盘的 **Cursor Agent Skill**。

基于免费公开数据（FIFA / FBref / StatsBomb），分析任意赛事的过程与战术风格。核心框架：**PPDA → 高位夺球 → xG + 四象限定位**。

---

## 适用范围

- 世界杯、欧洲杯、各大洲杯赛
- 英超、西甲、德甲、法甲、意甲等主流联赛
- 任何能找到 FBref / FIFA 公开数据的比赛

## 核心能力

| 场景 | 输出 |
|------|------|
| 赛后完整复盘 | 800–1200 字中文专栏风，含四象限定位 |
| 赛前前瞻 | 300–500 字，近期形态 + 对位 + 关注指标 |
| 赛中半场分析 | 300–500 字，标注终场后待补数据 |

**没有数据就明说，绝不编造 xG / PPDA。**

---

## 文件结构

```
match-analysis/
├── SKILL.md          # 主流程：触发词、三层框架、四象限、输出模板、降级规则
├── data-sources.md   # 免费数据源优先级与获取方式（FIFA / FBref / StatsBomb 等）
├── reference.md      # 完整指标词典与配对关系
├── examples.md       # 真实比赛复盘范例（德国、荷兰、葡萄牙、阿根廷）+ 反模式
└── thinkers.md       # 书单与分析师洞察（Anderson & Sally、Biermann、Ian Graham 等）
```

---

## 安装使用

**个人使用（放入全局 skill 目录）：**

```bash
git clone https://github.com/Etude0711/match-analysis.git \
  ~/.cursor/skills/match-analysis
```

**项目使用（放入项目 skill 目录）：**

```bash
git clone https://github.com/Etude0711/match-analysis.git \
  .cursor/skills/match-analysis
```

安装后在 Cursor 对话中直接说：

> 「复盘一下德国 vs 西班牙」  
> 「用数据分析这场比赛」  
> 「match analysis Arsenal vs Liverpool」

Skill 自动激活，按流程采集数据、撰写复盘。

---

## 分析框架

### 三层 + 四象限

```
第 1 层  结果 vs 过程     xG、射门质/量、xG 差值
第 2 层  风格画像         PPDA、高位夺球、Field Tilt、压迫风格
第 3 层  威胁结构         推进、定位球、xA、射门来源
```

四象限（有 PPDA + HT Shot% 时）：

```
              HT Shot% 高      HT Shot% 低
PPDA 低       高效高压          压迫浪费
PPDA 高       精准等待          低位防守
```

### 数据诚信规则

- `✅` FIFA 官方：控球、射门、传球、跑动
- `⚠️` 模型/第三方：xG、xA（FBref / StatsBomb，需注明来源）
- `🔶` 推算/综合：PPDA、HT Shot%（需注明方法）
- `❌` 缺失：如实标注，不硬写

---

## 思想来源

| 书 / 人物 | 核心贡献 |
|-----------|---------|
| *The Numbers Game*（Anderson & Sally） | 进球是随机事件；控球≠威胁；定位球被低估 |
| *Football Hackers*（Biermann） | PPDA 的正确解读；数据招募逻辑 |
| *How to Win the Premier League*（Ian Graham） | Non-shots xG；定位球独立建模 |
| Colin Trainor | PPDA 发明者 |
| Ted Knutson | StatsBomb 联合创始人，xG 普及 |

详见 [thinkers.md](thinkers.md)。

---

## 贡献 / Fork

欢迎 Fork 后根据自己的分析风格修改模板。建议保留「数据来源与局限」块——这是保证复盘诚信的核心机制。

---

*基于 Cursor Agent Skill 规范构建 · 数据来源均为大众免费可得*
