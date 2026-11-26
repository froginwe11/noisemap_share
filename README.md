# 095 基于Django的噪声监测与投诉分析系统-设计展示

> **代码有偿获取 可接受定制 微信联系方式: csbysj2020 或 ACE2487，备注(BS)**

> **完整源码与全套文档 · 在线自助获取 >>> [https://mbd.pub/o/bread/YZaWmZpyZQ==](https://mbd.pub/o/bread/YZaWmZpyZQ==)**

> **成品页（功能介绍 / 更多选题）>>> [https://bishe.suilang.net/products/noisemap](https://bishe.suilang.net/products/noisemap)**

> ![](./qrcode2.jpg)

> ![](./qrcode.jpg)

## 视频

> **点击查看 >>> [https://www.bilibili.com/video/BV1i7y2zpEfo/](https://www.bilibili.com/video/BV1i7y2zpEfo/)**

## 项目简介

城市夜色紫橙热力视觉，全新空间聚类原型。6 区域 × 2 监测点 × 30 天 × 24 小时共 8640 条噪声读数 + 180 条投诉；投诉按距离≤300米且时间差≤2小时对齐到监测点（144 对齐/36 离群），24h 超标统计（昼70/夜55dB）；手写 DBSCAN 空间聚类，默认 eps350/min_samples3 得 6 簇/2 离群，改 eps450 实时变 3 簇/1 离群；eps150→900 簇数 6→1，10 条对齐距离独立复算全一致。Django+SQLite+Plotly，11 页面。固定种子教学样本，非真实环境监测数据。

城市噪声投诉与监测数据难以对应，热点识别依赖人工经验。

本项目设计并实现一套噪声监测与投诉分析系统：以固定种子生成的 12 个监测点 × 30 天 × 24 小时共 8640 条噪声读数与 180 条投诉为数据，按"空间距离 ≤ 300 米且时间差 ≤ 2 小时"规则把投诉对齐到最近监测点，144 条成功对齐、36 条标记为离群；统计 24 小时均值曲线并按昼间 70 dB、夜间 55 dB 判定超标；用手写 DBSCAN 对投诉坐标聚类，默认 eps=350 米、min_samples=3 得到 6 个簇与 2 个离群点。

系统以 Django + SQLite + Plotly.js 实现，提供总览、监测点、投诉、数据对齐、热点地图、参数实时重算与审计等功能。

本仓库为**设计展示**：包含项目说明、技术架构、实验结果与运行截图；完整源码、任务书、开题报告、毕业论文与使用说明可通过上方链接自助获取，成品页可查看更多选题，也可联系微信咨询定制。

## 功能特性

1. 真时空对齐：距离≤300米且时间差≤2小时，144 条对齐/36 条离群，距离时间差与关联读数逐条可查

2. 手写 DBSCAN：eps 邻域 + min_samples 核心点 + 密度可达扩展，非直接调用聚类库

3. 参数实时重算：页面改 eps 350→450，簇数 6→3、离群 2→1，证明真聚类非静态图

4. 参数敏感性：eps 150→900 米簇数 8→6→2→1→1→1，结果由数据真实决定

5. 24 小时统计：均值曲线 + 昼间70dB/夜间55dB 超标判定

6. 可视化：Plotly 散点热力地图按簇着色，灰点为离群投诉

7. 完整闭环：总览/监测点/投诉/对齐/热点/评估/审计，11 页面

## 技术架构

| 项目 | 说明 |
| --- | --- |
| 编程语言 | Python 3.8+ |
| Web 框架 | Django 4 + Jinja2 |
| 核心引擎 | analytics/noise.py（对齐+24h统计+手写DBSCAN） |
| 数据库 | SQLite（5表） |
| 可视化 | Plotly.js（24h曲线+热点地图） |
| 端口 | http://127.0.0.1:8095 |
| 演示账号 | user/user123、admin/admin123 |

## 目录结构

以下为完整交付版的结构（本仓库仅作设计展示）：

```
noisemap/
├── analytics/
│   └── noise.py
├── data/
│   ├── analysis/
│   │   ├── align_checks.json
│   │   ├── alignment.json
│   │   ├── clusters.json
│   │   ├── hotspots.json
│   │   ├── hourly.json
│   │   └── sensitivity.json
│   ├── processed/
│   │   ├── complaints.csv
│   │   ├── readings.csv
│   │   └── stations.csv
│   ├── noise.db
│   └── stats.json
├── noiseproj/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── noiseweb/
│   ├── __init__.py
│   ├── db.py
│   └── views.py
├── static/
│   ├── css/
│   │   └── style.css
│   └── vendor/
│       └── plotly.min.js
├── templates/
│   ├── about.html
│   ├── alignment.html
│   ├── audit.html
│   ├── base.html
│   ├── complaints.html
│   ├── evaluation.html
│   ├── hotspots.html
│   ├── login.html
│   ├── overview.html
│   ├── station.html
│   └── stations.html
└── …
```

## 数据与实验结论

- 评估表明：eps 从 150 米增至 900 米时簇数由 6 变为 1，证明聚类由数据真实计算；10 条对齐距离独立复算全部一致（容差 0.05 米）。
- 真时空对齐：距离≤300米且时间差≤2小时，144 条对齐/36 条离群，距离时间差与关联读数逐条可查
- 参数实时重算：页面改 eps 350→450，簇数 6→3、离群 2→1，证明真聚类非静态图
- 参数敏感性：eps 150→900 米簇数 8→6→2→1→1→1，结果由数据真实决定

## 交付内容

1. 完整源码（生成/对齐/聚类引擎+Django+SQLite）
2. 真实数据（12点位/8640读数/180投诉）
3. 任务书与开题报告（Word）
4. 毕业论文（Word七章制）
5. 二次开发说明（Word+md）
6. 11张桌面截图+封面+89s视频

## 常见问题

**投诉怎么对齐监测点？**

距离≤300米且时间差≤2小时取最近点及同时段读数，不满足标离群。

**聚类是调用sklearn吗？**

不是，DBSCAN 手写实现，eps/min_samples 可调，页面重算走同一函数。

**为什么改eps簇数会变？**

聚类由投诉坐标密度决定，eps150→900 米簇数 6→1，页面实时重算。

**数据是真实城市噪声吗？**

固定种子195生成的城市教学样本，非真实环境监测数据。

## 截图

![](./01.png)
![](./02.png)
![](./03.png)
![](./04.png)
![](./05.png)
![](./06.png)
