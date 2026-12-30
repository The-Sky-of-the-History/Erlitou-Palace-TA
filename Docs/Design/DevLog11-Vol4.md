# DevLog11 合订本 四｜上游与同期

合并日期 ：2026-12-25

收录 ：7 篇

合并口径 ：原文未改一字；仅删去每篇末尾的 AI 标识行，并把每篇的一级标题降为二级章节、章节内标题整体下移一级。xlsx 回执按工作表原顺序转为 Markdown 表格，合并单元格以左上值回填，数字、单位、标注未作任何换算；空白行分块，单格行作段落。图帧、PDF、CSV/JSON、zip 包体与证据 README 不入册。

本卷收 7 篇：古洛河四期性能报告、ue-blueprint-agent 评审与 R7 更正、模块 5-5.5 性能与 MegaLights、G9 性能处置、B-017 PIE 性能复测、B-022 性能实测回执。

这 7 篇的共同点是 帧率与工具链 。它们不在施工链上，却决定取舍：VSM 开与关差多少、MegaLights 值不值、Nanite 的 209 条警告是不是真问题、PIE 与 Standalone 的口径能不能互比。B-022 的 Standalone 四机位给出 101.02–107.46 fps（VSM=1）与 113.03–125.20 fps（VSM=0），这是十三天里唯一一组可对外引用的整机数据。

重叠提示（不合并、不裁定） ：B-017 为 PIE 视口内单场 A/B（1696×983），B-022 性能实测为 Standalone 四机位 × 两档 × 240 帧；两者口径不同，不合并、不换算。

目录

古洛河（M07-LUO）四期性能报告（2026-12-13） （M07-LUO_四期性能报告_20261213.md）

S09 模块5 · 5.5 性能与 MegaLights 轻回执（2026-12-18） （S09_模块5-5.5_性能与MegaLights_轻回执.xlsx）

S09 模块 5 · G9 性能处置记录（2026-12-19） （S09_模块5_G9性能处置记录_20261219.md）

ue-blueprint-agent 评审（2026-12-22） （ue-blueprint-agent-评审.md）

UE 5.8 蓝图节点接口核实、R7 结论更正与 ue-blueprint-agent 评审（2026-12-22） （R7_更正与ue-blueprint-agent评审.md）

S09-B-017 PIE 性能复测（VSM 1→0→1 单场 A/B）回传摘要（2026-12-25） （S09-B-017-PIE_perf_return/summary.md）

S09-B-022 性能实测回执（2026-12-25） （S09-B-022_perf_work/S09-B-022_性能实测回执_20261225.md）

## 1｜古洛河（M07-LUO）四期性能报告（2026-12-13）

来源：M07-LUO_四期性能报告_20261213.md｜原文首行标题：古洛河（M07-LUO）四期性能报告

| 项 | 内容 |
| --- | --- |
| 文号 | M07-LUO-PERF-RPT-2026-1213-01 |
| 数据日期 | 2026-12-12 |
| 报告日期 | 2026-12-13 |
| 数据来源 | 《四期性能实测》（文号 M07-LUO-PERF-2026-1212-01） |
| 性质 | 只读实测复核与判读；未改场景、未落盘、未重烘 |

摘要

本报告基于四期收口版本在编辑器内 PIE 的只读实测，覆盖 4 个代表机位与 5 档渲染分辨率，共 17 个有效测量档位。核心结论如下。

原生视口达标。  在 2674×1504（r.ScreenPercentage 100）下，四个机位的 GPU 时间为 10.26–12.85 ms，游戏线程 5.74–8.12 ms，全部处于 60 fps 的 16.67 ms 预算内；最紧的 T10 榉 5 m 机位 GPU 侧余量 3.82 ms。

4K 不达标。  把渲染分辨率推到 4K（SP143，3824×2150，8.22 MP）后，T10 榉 5 m 实测 42.6 fps、水线平视 51.4 fps，GPU 21.56 / 18.05 ms。判定为 GPU-bound：渲染线程时间随帧时间同步抬升，是在等 GPU，而非 CPU 变慢。

1080p 有余量。  SP67（1792×1008）下 GPU 6.81–8.00 ms、游戏线程 5.24–7.69 ms，对应 120 fps 预算（8.33 ms）仍有余量 0.33–1.52 ms。

| 验收项 | 判据 | 实测 | 判定 |
| --- | --- | --- | --- |
| 原生视口 60 fps | 四机位 GPU ≤ 16.67 ms | 10.26–12.85 ms | 通过 （余量 3.82–6.41 ms） |
| 1080p 120 fps | 四机位 GPU ≤ 8.33 ms | 6.81–8.00 ms | 通过 （余量 0.33–1.52 ms） |
| 原生 4K 60 fps | 两机位 GPU ≤ 16.67 ms | 18.05–21.56 ms | 未通过 （缺口 7.6%–22.7%） |

需要说明：本报告中的 "60.0 fps" 是"守住了 60"，不是"只能跑 60"。SP ≤ 100 的所有档位帧时间恒为 16.67 ms，即使 SP30 下 GPU 仅 4.88 ms 也未变化，判定为呈现侧 60 Hz 同步上限（详见 §6.5）。因此 FPS 只用于达标判定，场景能力用 GPU / Game / Draw 时间与 4K 档的真实帧率衡量。

一 测试对象与范围

#### 1.1 对象

| 项 | 值 |
| --- | --- |
| 工程 / 地图 | 我的项目 / 夏朝 |
| 引擎版本 | UE 5.8.2-56702186 |
| 场景状态 | 四期收口后（M07-LUO 古洛河与三期植被） |
| 测试内容 | 4 机位 × 多档 r.ScreenPercentage 的帧时间与线程耗时 |

#### 1.2 机位定义

| 机位 | 坐标（cm） | yaw | 说明 |
| --- | --- | --- | --- |
| 水线平视 | X=−59,780，Y=43,000，Z=−939.4 | 180° | 贴近水面平视河面，负载最轻 |
| T10 榉 5 m | X=−54,580.47，Y=55,788.59，Z=479.41 | 90° | 距榉树 5 m，LOD0，近景叶片满屏 |
| T10 榉 50 m | X=−54,580.47，Y=51,288.59，Z=479.41 | 90° | LOD0 |
| T10 榉 350 m | X=−54,580.47，Y=21,288.59，Z=479.41 | 90° | LOD3；视锥内对象最多、draw call 最高 |

相机为 TMP_ZEL_CAM_A，视场角 90°，cc.set_use_field_of_view_for_lod(False)，保证机位间 LOD 判据一致。

#### 1.3 范围边界

在范围内 ：编辑器内 PIE、沉浸视口、默认 lit 光照、固定机位静态观测。

不在范围内 ：打包 Shipping 构建、独占全屏、长距离行走与玩法负载、其他地图、其他 GPU / 驱动组合。

二 测试环境

| 项 | 配置 |
| --- | --- |
| CPU | Intel Core i9-14900HX，24 核 32 线程 |
| 内存 | 16 GB |
| GPU | NVIDIA GeForce RTX 5060 Laptop，8 GB 显存（adapter 0） |
| 显示输出 | 桌面 2560×1600 @ 240 Hz（Intel UHD 核显输出） |
| 图形接口 | Direct3D 12 / Shader Model 6 |
| 运行方式 | 编辑器内 PIE（非打包），沉浸视口 |
| 视口像素 | 2674×1504（SP100；HUD 右缘截断，按 SP67 / SP143 两档反算） |
| 渲染设置 | 默认 lit（未改 viewmode）；曝光锁定；Lumen 开；虚拟阴影贴图关（r.Shadow.Virtual.Enable=0）；动态分辨率关 |
| 帧率控制 | t.MaxFPS 0、r.VSync 0、bSmoothFrameRate=false |

三 测试方法

#### 3.1 采集流程

每个档位执行同一套流程：

预热 12 s ，规避 PIE 启动期的 shader 编译与流送抖动；

稳定 2.5–3 s ，等待相机切换、分辨率切换后的瞬时波动收敛；

采样 4 s （60 Hz 下约 240 帧），逐帧记录 slate post-tick delta；

截取 stat unit （Frame / Game / Draw / RHIT / GPU / Draws / Prims / RenderRes），同时 Shot SHOWUI 留证；

等截图落盘后再进入下一档。

两组矩阵脚本：_perf_matrix.py（4 机位 × SP100/67）、_perf_matrix2.py（2 机位 × SP143/100/75/67 + SP30 上限对照）。

#### 3.2 时钟与读数

每档同时记录两套时钟：slate post-tick 的逐帧 delta（统计用）与 get_frame_count() 帧计数 / 墙钟时间（交叉校验）。两者偏差超过 2% 时该档作废；本次全部档位通过校验。GPU / Game / Draw 取 stat unit 单帧 HUD 读数，作为场景能力的比较口径；帧率由 4 s 采样统计并换算。

#### 3.3 分辨率口径

r.ScreenPercentage 相对视口 2674×1504 缩放，换算结果：

| SP | 渲染像素 | 像素量 |
| --- | --- | --- |
| 30 | 803×452 | 0.36 MP |
| 67 | 1792×1008 | 1.81 MP |
| 75 | 2006×1128 | 2.26 MP |
| 100 | 2674×1504 | 4.02 MP |
| 143 | 3824×2150 | 8.22 MP |

SP143 与标准 4K（3840×2160，8.29 MP）相差不到 1%，报告内统称"4K 档"。

#### 3.4 误差控制

重复测量 ：SP100 / SP67 两组矩阵重叠档位各测两遍，GPU 差 ≤ 0.2 ms（水线 10.26 / 10.43；榉 5 m 12.85 / 12.79）。

分布统计 ：每档报告 p95 帧时间，不只取均值。

异常帧处理 ：水线 SP100 与 50 m SP67 各出现 1 帧 36.9 / 40.7 ms 抖动（疑似流送），中位数与 p95 未受影响，不据此下结论。

启动期弃用 ：早前一次探针在 PIE 启动初期采到 3 fps / 125 ms，统一 12 s 预热后未复现，该组数据弃用。

上限识别 ：用 SP30 档单独验证呈现侧 60 Hz 上限，避免把"同步上限"误读为"性能上限"。

四 指标体系与判据

| 指标 | 含义 | 在本报告中的用法 |
| --- | --- | --- |
| Frame | 整帧墙钟时间 | 受呈现同步影响，仅作参考 |
| Game | 游戏线程耗时 | 判断 CPU 侧瓶颈；≤16.67 ms 为 60 fps 判据之一 |
| Draw | 渲染线程提交耗时 | GPU-bound 时会被动抬升，用于识别等待关系 |
| RHIT | RHI 线程耗时 | 判断提交侧开销 |
| GPU | GPU 帧时间 | 主判据 ：≤16.67 ms 即守住 60 fps |
| Draws | 每帧 draw call 数 | 判断 CPU 提交压力与场景复杂度 |
| Prims | 每帧图元数 | 判断几何负载；lit 与 unlit 口径不可直接相减 |
| RenderRes | 实际渲染分辨率 | 换算像素量，建立成本模型 |

判据定义 ：60 fps 达标 = GPU ≤ 16.67 ms 且 Game ≤ 16.67 ms；余量 = 16.67 − GPU。120 fps 达标 = GPU ≤ 8.33 ms。所有判据均按单帧预算计。

五 结果

#### 5.1 四机位 × SP100 / SP67

| 机位 | SP | 渲染像素 | Frame ms | FPS | Game ms | Draw ms | RHIT ms | GPU ms | Draws | Prims |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 水线平视 | 100 | 2674×1504 | 16.64 | 60.0* | 5.74 | 4.11 | 2.63 | 10.26 | 137 | 254.6K |
| 水线平视 | 67 | 1792×1008 | 16.66 | 60.0* | 5.24 | 4.13 | 2.58 | 6.81 | 137 | 254.5K |
| T10 5 m | 100 | 2674×1504 | 16.69 | 60.0* | 6.07 | 4.91 | 2.98 | 12.85 | 166 | 1385.6K |
| T10 5 m | 67 | 1792×1008 | 16.67 | 60.0* | 5.41 | 4.22 | 2.81 | 7.88 | 166 | 1385.6K |
| T10 50 m | 100 | 2674×1504 | 16.66 | 60.0* | 6.59 | 4.76 | 2.95 | 12.04 | 193 | 1521.5K |
| T10 50 m | 67 | 1792×1008 | 16.69 | 59.8* | 5.97 | 4.20 | 2.90 | 7.89 | 193 | 1521.5K |
| T10 350 m | 100 | 2674×1504 | 16.63 | 60.0* | 8.12 | 5.08 | 3.10 | 12.23 | 329 | 1492.1K |
| T10 350 m | 67 | 1792×1008 | 16.67 | 60.0* | 7.69 | 4.62 | 2.97 | 8.00 | 325 | 1492.1K |

* 受 60 Hz 呈现同步钉住，见 §6.5。

#### 5.2 分辨率扩展

| 机位 | SP | 渲染像素 | 像素量 | Frame ms | FPS | GPU ms | Draw ms | Game ms |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 5 m | 143 | 3824×2150 | 8.22 MP | 23.37 | 42.6 | 21.56 | 23.11 | 5.48 |
| T10 5 m | 75 | 2006×1128 | 2.26 MP | 16.65 | 60.0* | 8.75 | 4.03 | 5.44 |
| 水线平视 | 143 | 3824×2150 | 8.22 MP | 19.49 | 51.4 | 18.05 | 19.44 | 5.75 |
| 水线平视 | 75 | 2006×1128 | 2.26 MP | 16.69 | 60.0* | 7.52 | 3.97 | 5.50 |
| 水线平视 | 30 | 803×452 | 0.36 MP | 16.69 | 60.0* | 4.88 | 4.08 | 5.48 |

#### 5.3 图表

[图 1](../../picture/Upstream%20and%20Contemporary%20(4)/11/devlog11-vol4-01.png)

[图 2](../../picture/Upstream%20and%20Contemporary%20(4)/11/devlog11-vol4-02.png)

#### 5.4 帧时间稳定性（p95）

| 档位 | p95 帧时间 |
| --- | --- |
| SP100 四机位 | 17.2–18.1 ms |
| SP67 四机位 | 17.0–17.2 ms |
| SP143 榉 5 m / 水线 | 24.8 / 20.7 ms |

60 Hz 档位 p95 略高于 16.67 ms，来自呈现同步下的周期性抖动，不影响 GPU 侧判据；4K 档 p95 与均值同向抬升，说明不是偶发抖动，而是持续成本超预算。

六 瓶颈分析

#### 6.1 成本结构：固定开销 + 线性填充

对 GPU 时间与渲染像素量做最小二乘拟合：

| 机位族 | 拟合式 | R² | 固定开销 | 填充成本 |
| --- | --- | --- | --- | --- |
| 水线平视 | GPU = 3.84 + 1.70 × MP | 0.996 | 3.84 ms | 1.70 ms/MP |
| T10 榉 5 m | GPU = 4.03 + 2.14 × MP | 0.999 | 4.03 ms | 2.14 ms/MP |

两条拟合均高度线性，说明在本场景的负载区间内，GPU 成本几乎完全由"固定开销 + 像素填充"决定，可以用作预算外推：每增加 1 MP 渲染像素，水线机位多 1.7 ms、近景榉机位多 2.1 ms。拟合的固定项与测量记录中 4.0–4.5 ms 的粗估一致（差 ≤0.2 ms）。

按 SP67 → SP100 两点斜率，50 m 与 350 m 机位填充成本分别为 1.88 / 1.91 ms/MP，落在水线与近景榉之间，符合"叶片占比越高、overdraw 越重"的预期。

#### 6.2 GPU-bound 的判定证据

4K 档是最直接的证据：

榉 5 m：GPU 21.56 ms、Draw 23.11 ms、Frame 23.37 ms、实测 42.6 fps（≈1000/23.37）；

水线：GPU 18.05 ms、Draw 19.44 ms、Frame 19.49 ms、实测 51.4 fps（≈1000/19.49）。

Draw 时间贴着 Frame 走，是渲染线程提交后被 GPU 阻塞的典型形态；此时 Game 仅 5.48 / 5.75 ms，CPU 侧远未饱和。结论：4K 的帧率缺口来自 GPU 填充能力，不是 CPU 或提交线程。

对照 SP100：GPU 12.85 ms、Draw 4.91 ms、Frame 16.69 ms，Draw 未被拖到帧时间，GPU 尚有 3.82 ms 余量——60 Hz 上限掩盖了这部分余量。

#### 6.3 机位差异：最重的是近景榉，不是远景

榉 5 m ：Prims 1,385.6K、166 draws，填充成本 2.14 ms/MP，为四机位最高。近景叶片满屏，双面材质与 alpha test 造成 overdraw，是主要成本源。

榉 350 m ：虽然已切 LOD3，但视锥内对象最多（Draws 329），Game 8.12 ms 为四机位最高；GPU 12.23 ms 仍低于 5 m 档，说明远景观感成本让位于几何提交成本。

水线平视 ：254.6K prims、137 draws，GPU 10.26 ms 最轻，作为"空场景基线"使用。

#### 6.4 CPU 侧

SP100 下 Game 5.74–8.12 ms、RHIT ≤3.3 ms，60 fps 预算内余量 8.5 ms 以上；SP67 下 Game 5.24–7.69 ms。即使解除呈现上限，CPU 侧的上限也在 123 fps（350 m 机位 Game 8.12 ms）以上，不构成 60 fps 目标的约束。需要警惕的是 350 m 机位的 Draws 329：若后续增加同屏对象，Game 会先于 GPU 触顶。

#### 6.5 呈现侧 60 Hz 上限

SP30 档（803×452，0.36 MP）GPU 仅 4.88 ms，理论上限 205 fps，但帧时间仍为 16.69 ms；r.VSync=0、t.MaxFPS=0、bSmoothFrameRate=false 均未能解除。桌面报告 2560×1600 @ 240 Hz，而 UE 渲染走 RTX 5060（adapter 0）、显示输出走 Intel UHD，判定为呈现链路（合成器 / 输出）的 60 Hz 同步上限，而非引擎帧率设置。

该上限对结论的影响：所有 "60.0 fps" 只能证明"守住 60"，不能证明"只能 60"；真实上限需在打包 Shipping + 独占全屏环境复测（见 §8）。

七 结论

原生视口 60 fps 达标。  四机位 SP100 的 GPU 10.26–12.85 ms、Game 5.74–8.12 ms、Draw 4.11–5.08 ms，全部在 16.67 ms 预算内；最紧的榉 5 m 机位 GPU 侧余量 3.82 ms。

原生 4K 不达标。  SP143 实测 42.6 / 51.4 fps，GPU 21.56 / 18.05 ms；要原生 4K60，榉 5 m 机位需再降 22.7% 的 GPU 成本，水线需降 7.6%。

1080p 具备 120 fps 以上能力。  SP67 的 GPU 6.81–8.00 ms、Game 5.24–7.69 ms，取小者对应 ≥125 fps；120 Hz 目标可达。

成本可线性建模。  固定开销 3.8–4.0 ms，填充成本 1.70（水线）–2.14（近景榉）ms/MP，拟合 R² ≥ 0.996，可用于后续分辨率与内容增量的预算外推。

八 建议

| 优先级 | 动作 | 依据 | 预期效果 | 验证方式 |
| --- | --- | --- | --- | --- |
| P0 | 明确 4K 交付口径：A）渲染 SP75 + TSR 上采样至 4K；B）接受 4K 45–50 fps | SP75 实测 GPU 8.75 / 7.52 ms，余量 7.9 / 9.2 ms | A 案可守 60 fps，代价是上采样清晰度 | 4K 全屏复测 + 清晰度 A/B 目视 |
| P1 | 榉叶材质与 overdraw 优化（近景 LOD0） | 榉景填充 2.14 vs 水线 1.70 ms/MP；SP100 下差约 1.8 ms | 目标降 1–2 ms，扩大 60 fps 余量并为 4K 减负 | 同机位、同口径复测 |
| P1 | 350 m 机位 Draws 329 治理（合批 / HLOD / 剔除半径复核） | Game 8.12 ms 为四机位最高，Draws 329 | 目标 Game ≤7 ms，降低后续内容增量风险 | 同机位复测 |
| P2 | 把这套矩阵固化为每期自动回归 | 脚本与 JSON 口径已具备 | 期与期之间可直接对比 | 每期收口跑一遍 |
| P2 | 打包 Shipping + 独占全屏复测，定位 60 Hz 上限来源 | PIE 含编辑器开销；上限疑在呈现链路 | 确认真实帧率上限与高刷能力 | Shipping 实测 + 显示器链路核查 |

九 局限与风险

PIE 含编辑器额外开销 ，打包 Shipping 通常会更好；本报告不外推到打包环境。

60 Hz 呈现上限未解除 ，无法给出 60 fps 以上的真实帧率证据。

单帧 HUD 读数 + 4 s 采样窗口 ；重复测量只覆盖 SP100 / SP67 重叠档（GPU 差 ≤0.2 ms），其余档位为单次测量。

视口 2674×1504 宽于桌面 2560×1600 （窗口跨出屏幕），SP100 的像素量比原生全屏高 3–5%；报告未做折算，保留原始读数。

未覆盖 ：打包构建、独占全屏 4K、长距离行走 / 玩法负载、其他地图；GPU 驱动版本未记录，跨驱动比较需重测。

两处单帧抖动 （水线 SP100 36.9 ms、50 m SP67 40.7 ms）疑似流送，未纳入结论。

stat unit 的 Input: 113.74 ms 在所有截图中一字不差，疑为 HUD 静态异常值，不参与判读。

4K 档为 SP143（3824×2150） ，与标准 4K 差不到 1%，结论按"4K 量级"表述。

附录 A · 证据文件

| 类型 | 路径 |
| --- | --- |
| 测量记录 | C:/Users/lenovo/Tianxi/outputs/M07-LUO_四期性能实测_20261212.md |
| 矩阵 JSON（4 机位 × 2 档） | C:/Users/lenovo/Tianxi/outputs/_perf_matrix.json |
| 矩阵 JSON（扩展分辨率） | C:/Users/lenovo/Tianxi/outputs/_perf_matrix2.json |
| 实测脚本 | _perf_matrix.py / _perf_matrix2.py / _perf_probe3.py |
| 原始截图（17 张） | E:/UE虚幻引擎/UE5.8/我的项目/Saved/Screenshots/WindowsEditor/PERF_*.png |
| 面板裁剪 | C:/Users/lenovo/Tianxi/outputs/images/PERF_*_unit*.png |
| 报告图表 | C:/Users/lenovo/Tianxi/outputs/images/perf_gpu_vs_pixels.png、perf_sp100_breakdown.png |

附录 B · 复现步骤

编辑器内进入 PIE，相机切至目标机位，确认 r.ScreenPercentage 为目标档。

设置 t.MaxFPS 0、r.VSync 0、bSmoothFrameRate=false，预热 12 s。

在 C:/Users/lenovo/Tianxi/outputs 下执行：
PYTHONIOENCODING=utf-8 python ue_run.py <脚本绝对路径>（远程节点 1CB5D7D14DB183F08160A2ADF2E24BEE）。

脚本按档位输出 JSON，并保存 stat unit 截图到 Saved/Screenshots/WindowsEditor/。

测完确认 PIE 结束、无脏包，并将 r.ScreenPercentage 还原为 100。

附录 C · 面板截图

[图 3](../../picture/Upstream%20and%20Contemporary%20(4)/11/devlog11-vol4-03.png)

[图 4](../../picture/Upstream%20and%20Contemporary%20(4)/11/devlog11-vol4-04.png)

## 2｜S09 模块5 · 5.5 性能与 MegaLights 轻回执（2026-12-18）

来源：S09_模块5-5.5_性能与MegaLights_轻回执.xlsx｜原文首行标题：S09 模块5 · 5.5 性能与 MegaLights 轻回执

表 1｜1_结论

S09 模块5 · 5.5 性能与 MegaLights 轻回执

二里头遗址 9 号基址 UE5.8 复原 ｜ 关卡 /Game/_MyProject/Maps/夏朝 ｜ 2026-12-18 ｜ 天禧AI

步骤：5.5 / 6（模块 5 · 灯光验收）　　范围：只测不改画面；MegaLights 仅做 A/B，不默认开启；1080p 四机位门限 60 fps / p95 20 ms，1440p 只报告。　　结论：测量完成；1080p 四机位均未过门限（19.40–20.45 fps），MegaLights 无收益，按 R4 保持关闭。

依据：S09_模块5_灯光验收_分步计划.md §5.5 ｜ 数据：_s09_m5_5_perf.json（11 组合 / 2640 帧）、_s09_m5_5_opt.json（12 组合 / 2160 帧）、_s09_m5_5_megalights.json、_tmp_diag2.json、_tmp_lumenoff.json ｜ 截图：_s09_m5_5_shots/（11 张，1600×900）

1080p 四机位门限（判定：中位 ≥60 fps 且 p95 ≤20 ms）

| 机位 | 位置 / 朝向 | 实测（240 帧，墙钟口径，视口 1900×1080） | 判定 |
| --- | --- | --- | --- |
| P1 | 门口 wide ｜ (17505, 19120) ｜ yaw 90° / pitch 0° | 中位 51.28 ms = 19.50 fps；p95 55.03 ms；min 43.50 / max 59.44 ms；fps_wall 19.55 | 未过 |
| P2 | 室内中心 ｜ (17680, 19360) ｜ yaw 90° / pitch 0° | 中位 51.55 ms = 19.40 fps；p95 53.78 ms；min 46.67 / max 57.46 ms；fps_wall 19.45 | 未过 |
| P3 | 碑阅读位 ｜ (17680, 19469) ｜ yaw 90° / pitch −11.9° | 中位 51.18 ms = 19.54 fps；p95 55.31 ms；min 11.14 / max 257.40 ms（单次 hitch）；fps_wall 19.40 | 未过 |
| P4 | S1 近景 ｜ (18047, 18687) ｜ yaw −90° / pitch −24.3° | 中位 48.89 ms = 20.45 fps；p95 52.17 ms；min 43.79 / max 55.40 ms；fps_wall 20.43 | 未过 |
| 门限结论：四机位中位 19.40–20.45 fps（48.89–51.55 ms），p95 52.17–55.31 ms，全部未通过。视口 1900×1080（宽差 −1.04%，在计划 ±5% 容差内）。P1 重复轮 51.24 ms / 19.52 fps / p95 54.01，与首测差 ≤0.1%，重复性良好。 |  |  |  |
| 1440p 四机位（只报告，不参与判定） |  |  |  |
| 机位 | 口径 | 实测（240 帧） | 报告 |
| P1 | 视口 1900×1080 + r.ScreenPercentage 133.333 | 中位 55.65 ms = 17.97 fps；p95 60.46 ms；min 50.55 / max 78.91 | 报告 |
| P2 | 同上 | 中位 55.91 ms = 17.89 fps；p95 59.30 ms；min 48.44 / max 67.48 | 报告 |
| P3 | 同上 | 中位 55.07 ms = 18.16 fps；p95 58.27 ms；min 48.55 / max 64.69 | 报告 |
| P4 | 同上 | 中位 53.27 ms = 18.77 fps；p95 56.16 ms；min 46.98 / max 59.17 | 报告 |
| 1440p 比 1080p 慢 7.6–8.3%（中位 fps），远小于像素数翻倍应有的差距，佐证“瓶颈不在像素填充”。SceneCapture RT 固定 1600×900，SP 不改变截图分辨率。 |  |  |  |
| MegaLights A/B（P2 / P3 × 1080p，关 → 开） |  |  |  |
| 机位 | 关 → 开（中位 fps） | p95（关 → 开） | 判定 |
| P2 | 19.40 → 19.39（−0.1%） | 53.78 → 55.12 ms | 无收益 |
| P3 | 19.54 → 19.68（+0.7%） | 55.31 → 53.43 ms | 无收益 |
| 运行中 r.MegaLights.EnableForProject 0↔1 共 4 次切换，回读均 effective=true，未重启编辑器；结束回读 0，按 R4 保持关闭。两机位变化均在噪声内（<1%）。 |  |  |  |
| 优化候选逐项实测（P2 / P3，180 帧，相对同轮基准） |  |  |  |
| 候选 | 设置 | 增益（P2 / P3） | 结论 |
| 阴影分辨率 | r.Shadow.MaxResolution 2048 → 1024 | +0.9% / −0.2% | 无效 |
| Lumen 质量 | r.Lumen.ScreenProbeGather.DownsampleFactor 16 → 32 | −1.0% / +1.7% | 噪声内 |
| TSR → TAA | r.AntiAliasingMethod 4 → 2 | +3.6% / +4.8% | 有增益，改画质，未采纳 |
| 屏百分比 70 | r.ScreenPercentage 100 → 70 | +3.7% / +7.1% | 只报告，不静默降分辨率 |
| 屏百分比 50 | r.ScreenPercentage 100 → 50 | +6.1% / +9.0% | 只报告，不静默降分辨率 |
| 虚拟阴影缓存 | r.Shadow.Virtual.Enable = 0（项目未启用 VSM） | — | 不适用 |
| 瓶颈诊断：unlit 仍 47.87 ms（20.89 fps）；Lumen GI 关 54.24 ms 与开 54.67/54.68 ms 一致；stat scenerendering 场景渲染约 6.88 ms；约 48 ms 固定开销在 CPU/Game 线程或 PIE 编辑器框架。灯光与分辨率侧优化无法到 60 fps。 |  |  |  |
| 总判定：5.5 完成（测量、A/B、优化候选与证据齐备；门限未通过并如实登记）。1080p 四机位中位 19.40–20.45 fps、p95 52.17–55.31 ms，未达 ≥60 fps / ≤20 ms；1440p 17.89–18.77 fps。MegaLights 无收益保持关闭。处置建议见 Sheet3 · 5.5-8。 |  |  |  |

表 2｜2_参数与证据

S09 模块5 · 5.5 参数与证据

机位、控制台回读、1080p/1440p 全表、MegaLights 配对、优化候选、瓶颈诊断与产物 ｜ 正式轮 2026-12-18 23:24–23:37

#### 2.1 机位与采集参数

| 项目 | 取值 | 说明 |
| --- | --- | --- |
| P1 门口 wide | (17505, 19120)，yaw 90° / pitch 0°；FOV 90；眼高 242.15（pawn z=170） | P1_1080p / P1_1440p / P1_1080p_repeat |
| P2 室内中心 | (17680, 19360)，yaw 90° / pitch 0°；FOV 90 | P2_1080p / P2_1080p_mlon / P2_1440p |
| P3 碑阅读位 | (17680, 19469)，yaw 90° / pitch −11.9°；FOV 90 | P3_1080p / P3_1080p_mlon / P3_1440p |
| P4 S1 近景 | (18047, 18687)，yaw −90° / pitch −24.3°；FOV 90 | P4_1080p / P4_1440p |
| 共通条件 | 手灯 High（LampState=2）；found=5；碑 S09_SteleMain Line1–4 全可见；角色网格隐藏；曝光/泛光/动态模糊/动态分辨率关；viewmode lit；stat none | 每组合开始与预热结束各回读一次，11 组合一致 |
| 控制台回读 | r.VSync=0、t.MaxFPS=0、r.ScreenPercentage=100、r.DynamicRes.OperationMode=0、r.MegaLights.EnableForProject=0、r.Shadow.Virtual.Enable=0、r.Lumen.ScreenProbeGather.DownsampleFactor=16、r.AntiAliasingMethod=4 | 与请求值一致；ML 组合除外（按序 0/1 切换并回读） |
| 窗口 / 视口 | 窗口 2417×1357；客户区 2395×1335；视口 1900×1080（pc.get_viewport_size，11 组合一致） | 右栏 495、底栏 255；宽差 −1.04%，在 ±5% 内 |
| 预热与采样 | 12 s 预热 + 1.5 s 落位 + 240 帧；单组合 45 s 超时（实际均 240/240）；墙钟帧时间 = 相邻 Slate tick 的 perf_counter 差 | 引擎 dt 有 125 ms 钳制，不用于门限 |
| 平台与功耗 | RTX 5060 Laptop 8 GB（驱动 616.56）；2782 MHz / 66.35 W / 97% / 65 °C；显存 5143/8151 MiB；P4 电源档 | AC 供电，电池 63% |
| 环境告警 | 视口红字：① 光照需要重建（66 未构建对象）；② Lumen 已启用但没有光线追踪数据，无法正常运行 | 见 Sheet3 · 5.5-7 |

#### 2.2 1080p 四机位（正式轮，240 帧）

| 机位 | median ms / fps | p95 ms | min–max ms | fps_wall | 判定 |
| --- | --- | --- | --- | --- | --- |
| P1 | 51.28 / 19.50 | 55.03 | 43.50–59.44 | 19.55 | 未过 |
| P2 | 51.55 / 19.40 | 53.78 | 46.67–57.46 | 19.45 | 未过 |
| P3 | 51.18 / 19.54 | 55.31 | 11.14–257.40 * | 19.40 | 未过 |
| P4 | 48.89 / 20.45 | 52.17 | 43.79–55.40 | 20.43 | 未过 |
| * P3 1080p 的 min 11.14 / max 257.40 为单次长 hitch（截图/GC 期间），中位 51.18 与 p95 55.31 不受影响。P1 重复轮 51.24 / 19.52 / 54.01，与首测差 ≤0.1%。门限：中位 ≥60 fps 且 p95 ≤20 ms。 |  |  |  |  |  |

#### 2.3 1440p 四机位（SP 133.333，只报告）

| 机位 | median ms / fps | p95 ms | min–max ms | fps_wall | 报告 |
| --- | --- | --- | --- | --- | --- |
| P1 | 55.65 / 17.97 | 60.46 | 50.55–78.91 | 17.90 | 报告 |
| P2 | 55.91 / 17.89 | 59.30 | 48.44–67.48 | 17.90 | 报告 |
| P3 | 55.07 / 18.16 | 58.27 | 48.55–64.69 | 18.12 | 报告 |
| P4 | 53.27 / 18.77 | 56.16 | 46.98–59.17 | 18.80 | 报告 |
| 1440p 口径为视口 1900×1080 + r.ScreenPercentage 133.333（等效 2533×1440 渲染），非真实 2560×1440 视口；SceneCapture RT 固定 1600×900，SP 不改变截图分辨率。 |  |  |  |  |  |

#### 2.4 MegaLights A/B（P2 / P3 × 1080p）

| 机位 | 状态 | median ms | fps（中位） | p95 ms | Δ 中位 fps |
| --- | --- | --- | --- | --- | --- |
| P2 | 关（0） | 51.55 | 19.40 | 53.78 | 基准 |
| P2 | 开（1） | 51.57 | 19.39 | 55.12 | −0.1% |
| P3 | 关（0） | 51.18 | 19.54 | 55.31 | 基准 |
| P3 | 开（1） | 50.82 | 19.68 | 53.43 | +0.7% |
| 切换方式：运行时 r.MegaLights.EnableForProject 0↔1（4 次均回读生效，未重启编辑器）。P2 −0.1%、P3 +0.7%，均在噪声内；结束回读 0，按 R4 保持关闭。 |  |  |  |  |  |

#### 2.5 优化候选逐项实测（180 帧 / 8 s 预热）

| 机位 | 变体 | 设置 | median ms | fps（中位） | Δ vs 基准 |
| --- | --- | --- | --- | --- | --- |
| P2 | 基准 | 全默认（SP100 / Shadow2048 / SPG16 / TSR） | 57.46 | 17.40 | — |
| P2 | 阴影 1024 | r.Shadow.MaxResolution 1024 | 56.94 | 17.56 | +0.9% |
| P2 | Lumen SPG32 | r.Lumen.ScreenProbeGather.DownsampleFactor 32 | 58.03 | 17.23 | −1.0% |
| P2 | TAA | r.AntiAliasingMethod 2 | 55.45 | 18.03 | +3.6% |
| P2 | SP70 | r.ScreenPercentage 70 | 55.43 | 18.04 | +3.7% |
| P2 | SP50 | r.ScreenPercentage 50 | 54.15 | 18.47 | +6.1% |
| P3 | 基准 | 全默认 | 57.40 | 17.42 | — |
| P3 | 阴影 1024 | r.Shadow.MaxResolution 1024 | 57.50 | 17.39 | −0.2% |
| P3 | Lumen SPG32 | r.Lumen.ScreenProbeGather.DownsampleFactor 32 | 56.43 | 17.72 | +1.7% |
| P3 | TAA | r.AntiAliasingMethod 2 | 54.76 | 18.26 | +4.8% |
| P3 | SP70 | r.ScreenPercentage 70 | 53.61 | 18.65 | +7.1% |
| P3 | SP50 | r.ScreenPercentage 50 | 52.65 | 18.99 | +9.0% |
| 每组合开始先 reset 四项（SP100 / Shadow2048 / SPG16 / TSR），再 apply 单项。优化轮基准 17.4 fps 低于正式轮 19.4 fps（8 s vs 12 s 预热、后台负载），增益只在同轮内比较。虚拟阴影缓存不适用：r.Shadow.Virtual.Enable=0。 |  |  |  |  |  |

#### 2.6 瓶颈诊断（P2，120–180 帧）

| 相位 / 项 | 命令 / 来源 | median ms | fps（中位） | p95 ms | 结论 |
| --- | --- | --- | --- | --- | --- |
| lit + 关节流 | viewmode lit + Slate.bAllowThrottling 0 | 54.35 | 18.40 | 58.95 | Slate 节流排除 |
| unlit | viewmode unlit | 47.87 | 20.89 | 51.09 | 固定开销 ≈48 ms |
| lit + GI 关 | r.DynamicGlobalIlluminationMethod 0 | 54.24 | 18.44 | 56.69 | GI 无影响 |
| Lumen 关 / 开 | r.Lumen.DiffuseIndirect.Allow 0 / 1 | 54.67 / 54.68 | 18.29 / 18.29 | 57.55 / 57.75 | 完全一致，Lumen 未参与 |
| stat scenerendering | PlayerController 上下文叠加层截图 | — | — | — | Lighting incl. 6.88；RVF 4.41；Lighting draw 3.33；ProjShadow 2.16 |

#### 2.7 产物清单

| 类别 | 文件 | 说明 |
| --- | --- | --- |
| 正式轮 | _s09_m5_5_perf.json | 11 组合 / 2640 帧：四机位 × 两档 + ML 开关 + P1 重复；含 samples_ms、cvar 回读、视口与截图元数据 |
| ML 配对 | _s09_m5_5_megalights.json | baseline=0、4 次切换记录、P2/P3 配对与 delta |
| 优化轮 | _s09_m5_5_opt.json | 12 组合 / 2160 帧：P2/P3 × 6 变体；含 setup 默认值回读与 gains |
| 诊断 | _tmp_diag2.json、_tmp_lumenoff.json | 三相位（节流/unlit/GI 关）+ Lumen 关开配对；stat scenerendering 截图 _tmp_stat2.png |
| 截图 | _s09_m5_5_shots/（11 张） | P1/P2/P3/P4 1080p 与 1440p、P2/P3 mlon、P1_repeat；1600×900 RGBA；P3 三张、P4 两张分别同 md5（SP 不改 RT） |

#### 2.8 复现入口（同一台机器）

| 步骤 | 操作 | 要点 |
| --- | --- | --- |
| 1 启动 | UE 5.8 打开 /Game/_MyProject/Maps/夏朝；窗口设为 2417×1357；关闭“消息日志”浮窗 | 关闭浮窗后再粘贴，否则会挡住 Cmd 条点击点 |
| 2 注入 | _s09_paste.py 把 py exec(open(r"…_s09_m5_5_perf.py", encoding="utf-8").read(), {"__name__": "s09iso"}) 写入剪贴板并发送 | 必须带 --iso 隔离命名空间，避免与其他脚本的 ST 冲突 |
| 3 正式轮 | 等待 11 组合自动跑完（约 6 分钟）；脚本自起 PIE、逐组合预热 12 s + 240 帧、截图后落 JSON | 完成标志：_s09_m5_5_perf.json ok=true、combos=11 |
| 4 优化轮 / 诊断 | 依次粘贴 _s09_m5_5_opt.py、_tmp_diag2.py、_tmp_lumenoff.py、_tmp_stat2.py | 每轮结束自动退出 PIE；重跑前确认无遗留 tick |
| 5 校核 | JSON 的 viewport 应为 1900×1080；cvars_readback 中 VSync=0、MaxFPS=0、SP=100、ML=0 | 任一不符则该组合作废重跑 |

表 3｜3_口径差与遗留

S09 模块5 · 5.5 口径差与遗留

登记 5.5 执行中与计划文本不一致之处及处置；证据边界与遗留明写

口径差（5.5-1～5.5-7）与遗留（5.5-8）

| 编号 | 事项 | 说明与处置 |
| --- | --- | --- |
| 5.5-1 | 视口尺寸口径 | 计划要求 1920×1080；实测视口 1900×1080（窗口 2417×1357、客户区 2395×1335、右栏 495、底栏 255）。PIE Selected Viewport 下 r.SetRes 不改视口，只能取布局允许的最大值。宽差 −1.04%，在计划 ±5% 容差内，判为有效 1080p；不做拉伸或假分辨率。 |
| 5.5-2 | 1440p 口径 | 无真实 2560×1440 视口，按 r.ScreenPercentage 133.333 提升渲染分辨率模拟，视口仍 1900×1080。SceneCapture RT 固定 1600×900，SP 不改变截图分辨率（P3 三张、P4 两张分别同 md5 即此原因）。1440p 数据只作趋势报告，不参与门限。 |
| 5.5-3 | 引擎 dt 钳制与 hitch | 引擎 dt 在 125 ms 钳制（最低 8 fps），不能反映更慢的帧；门限一律用墙钟（相邻 Slate tick 的 perf_counter 差）。P3 1080p 出现一次 257.40 ms 长帧（min 11.14），中位与 p95 不受影响；原始 samples_ms 均保留在 JSON 备查。极端值不删除、不插值。 |
| 5.5-4 | 优化轮与正式轮不可混比 | 优化轮 180 帧 / 8 s 预热，基准 17.4 fps；正式轮 240 帧 / 12 s 预热，基准 19.4 fps，绝对值差约 10%（预热时长与后台负载）。优化增益只在同轮内比较；不把 SP50 的 18.99 fps 写成正式成绩。 |
| 5.5-5 | MegaLights 切换方式与默认值 | 运行中 r.MegaLights.EnableForProject 0↔1 共 4 次切换，回读均 effective=true，未重启编辑器。P2 −0.1%、P3 +0.7%，无收益；结束回读 0，按 R4 保持关闭。若后续资产/灯光变化，可复用同一 A/B 脚本复测。 |
| 5.5-6 | 虚拟阴影缓存候选不适用 | r.Shadow.Virtual.Enable=0，项目未启用虚拟阴影贴图；计划列的“虚拟阴影缓存”候选无法实测，登记为不适用。阴影分辨率 2048→1024 仅 +0.9%（P2）/ −0.2%（P3），无效。 |
| 5.5-7 | 环境告警（影响数值解释） | 视口常驻红字：① 光照需要重建（66 未构建对象）；② Lumen 已启用但没有光线追踪数据，无法正常运行。后者与 Lumen GI 开关零差异（54.67 vs 54.68 ms，帧时间完全一致）互相印证：当前 Lumen 实际未参与。5.6 前需决定重建光照（会改变 5.2/5.3 已验收画面）或维持现状并记录。 |
| 5.5-8 | 遗留：60 fps 未达成与处置建议 | 四机位 1080p 中位 19.40–20.45 fps、p95 52.17–55.31 ms，离 60 fps / 20 ms 差距约 3 倍。证据：unlit 仍 47.87 ms；Lumen GI 关/开一致；SP50（四分之一像素）仅 +6.1% / +9.0%；1440p 只慢 7.6–8.3%；stat scenerendering 场景渲染 6.88 ms。结论：约 48 ms 固定开销在 CPU/Game 线程或 PIE 编辑器框架，靠灯光/分辨率优化无法达标。建议 5.6 以 Standalone（Development 独立进程）复测四机位，再裁定“9 号室内 60 fps”是否以运行时为准；本回执不把 PIE 数据当作运行时结论。G6 净空 35.1–35.3 cm vs 计划 ≥40 cm 仍待 5.6 裁定。 |

注：5.5 是测量步骤，未改画面与任何默认设置（ML 结束回读 0）。以上口径差均不改变“门限未通过”的判定，只界定数值的解释边界；所有原始数据、截图与诊断 JSON 均留在 outputs 目录。

## 3｜S09 模块 5 · G9 性能处置记录（2026-12-19）

来源：S09_模块5_G9性能处置记录_20261219.md｜原文首行标题：S09 模块 5 · G9 性能处置记录

日期：2026-12-19
范围：只做测量复测与判定，不改场景资产、灯光、材质、蓝图；编辑器与本项目地图均未存盘。

### 一、处置结论

| 项目 | 5.6 原登记（PIE） | 本次裁定（Standalone 运行时） |
| --- | --- | --- |
| 1080p 四机位中位 fps | 19.40–20.45 | 91.28–102.46 |
| 1080p p95 ms | 52.17–55.31 | 11.33–12.93 |
| 门限 ≥60 fps / ≤20 ms | 未过 | 通过 |
| G9 性能项 | 不通过 | 通过 |
| G9 整体 | 不通过 | 通过 （回归项 5.6 已通过） |

依据 5.6 总回执 Sheet 6 · 5.6-2 的建议——“以 Standalone（Development 独立进程）复测四机位后再裁定；本回执不把 PIE 数据当运行时结论”——本次按同协议在独立进程复测。结论：5.5/5.6 的 19–20 fps 是 PIE 后台节流造成的测量伪值，不是场景运行时性能；G9 性能项改判通过，5.6 总回执原文保留不改。

### 二、伪值定位（为什么 5.5 的 19–20 fps 不能当运行时）

帧间隔分布是“封顶”不是“负载” ：5.5 四机位 1080p 的墙钟间隔高度聚簇在 50–52 ms，标准差仅 1.53–2.52 ms（P3 因含一次 257 ms 长帧，sd 14.01）。真实 GPU 瓶颈的分布通常更宽、更长尾，不会如此贴着一个固定周期。

前台 PIE 复测 （_s09_g9_probe.json，编辑器窗口全程前台，_s09_g9_fg.log 119 次采样确认 fg=UnrealEditor）：

| 机位 | 中位 ms | fps | p95 ms |
| --- | --- | --- | --- |
| P1 | 16.65 | 60.07 | 19.32 |
| P2 | 16.73 | 59.78 | 19.05 |
| P3 | 16.74 | 59.75 | 19.23 |
| P4 | 16.74 | 59.73 | 19.16 |

同一场景、同一协议，仅把编辑器切到前台，帧时间从约 51 ms 降到 16.7 ms。16.7 ms 正是 60 Hz 编辑器呈现的上限；P2–P4 的 59.73–59.78 fps 是呈现钳制，不是负载极限。
3.  Standalone 独立进程 把这一层编辑器呈现限制也去掉，得到 91–102 fps（见第三节）。三组数据连起来，唯一自洽的解释是：5.5/5.6 采样时编辑器不在前台，UE 编辑器后台 CPU 节流把 PIE 压到约 20 fps。

### 三、Standalone 口径与结果

进程：UnrealEditor.exe "<uproject>" /Game/_MyProject/Maps/夏朝 -game -windowed -noborder -nosound（Development 独立进程，PythonScriptPlugin 在 -game 下加载）。

窗口：启动时被 GameUserSettings 强制为 1280×720；pawn 就绪后运行时执行 r.SetRes 1920x1080w。分辨率探针（_s09_g9_res_probe.json）实测 r.SetRes 窗口模式可精确得到 1920×1080、1600×900、1280×720 三种视口；本次最终视口回读  1920×1080 。

本机物理屏 2560×1600 @150%，UE 看到的工作区为 1707×1067，1920×1080 窗口会超出工作区下缘 13 px，但窗口模式允许，视口回读精确。

未使用独占全屏：早前 r.SetRes 1920x1080f 在本机（Intel UHD + RTX 5060 Laptop 混合显卡）阻塞游戏线程约 90 s，已放弃。

渲染设置回读：r.VSync=0、t.MaxFPS=0、r.DynamicRes.OperationMode=0、r.ScreenPercentage=100、r.AntiAliasingMethod=4（TSR）、r.MegaLights.EnableForProject=0。

场景状态：手灯 High（LampState=2，全程回读 2/2/2）；FOV 90；pawn z=170；四机位坐标与 5.5 相同。

每组合：传送 → 稳 1.5 s → 预热 12 s → 连续采 240 帧（墙钟 perf_counter）；实际每组合 240/240 帧、无超时，采样墙钟 2.35–2.66 s（1080p）。

前台保持：_s09_g9_game_fg.ps1 每 2 s 激活游戏窗口；_s09_g9_game_fg.log 采样 119 次，基准期间 fg=UnrealEditor（游戏进程）。

#### 3.1 1080p 四机位（验收档）

| 机位 | 位置 / 朝向 | 中位 ms / fps | p95 ms | min–max ms | 判定 |
| --- | --- | --- | --- | --- | --- |
| P1 | 门口 wide ｜ (17505,19120) ｜ yaw90 / pitch0 | 10.45 /  95.70 | 11.81 | 8.24–13.14 | 通过 |
| P2 | 室内中心 ｜ (17680,19360) ｜ yaw90 / pitch0 | 10.96 /  91.28 | 12.93 | 8.48–14.89 | 通过 |
| P3 | 碑阅读位 ｜ (17680,19469) ｜ yaw90 / pitch−11.9 | 10.39 /  96.24 | 12.31 | 7.18–13.93 | 通过 |
| P4 | S1 近景 ｜ (18047,18687) ｜ yaw−90 / pitch−24.3 | 9.76 /  102.46 | 11.33 | 6.14–13.28 | 通过 |

视口 1920×1080、SP100、渲染估算 1920×1080；四机位 vp_ok=true、render_ok=true、gate_pass=true。相对门限的最低余量：P2 的 91.28 fps 为 60 的  1.52 倍 ，p95 12.93 ms 为 20 ms 的  65% 。

#### 3.2 1440p 报告档（不计门限）

| 机位 | 中位 ms / fps | p95 ms | 渲染估算 |
| --- | --- | --- | --- |
| P1 | 15.67 / 63.80 | 16.92 | 2560×1440（SP133.333） |
| P2 | 16.46 / 60.74 | 17.72 | 2560×1440 |
| P3 | 15.33 / 65.21 | 16.43 | 2560×1440 |
| P4 | 14.64 / 68.33 | 15.90 | 2560×1440 |

1440p 相对 1080p 帧时间约 +50%，与像素量 +77.8% 同向；P2 的 60.74 fps 说明 1440p 也已接近 60 fps 线，但按计划 1440p 只作报告。

#### 3.3 早前预跑

_s09_g9_standalone_1423.json 是在 -ResX/-ResY 被 GameUserSettings 覆盖、视口仅 1423×889 时的一轮预跑，1080p 为 135.7–159.5 fps。该轮视口不合口径，仅作旁证，最终判定用本轮 1920×1080 数据。

### 四、found 状态说明

#### 5.5 PIE 会话启动时读档为 found=5；Standalone 启动读档为 found=1，set_editor_property("FoundCount", 5) 未写入（回读仍为 1）。5.5 口径原文已写明“写不进则记录实际状态”，故本次按 found=1 记录，未把它写成 5。

影响评估：found 差异只涉及碑面 Line2–Line4 三条文字网格的显隐与 HUD 计数，不新增光源、材质或几何；四机位在 found=1 下仍有 1.52 倍以上余量，该差异不足以改变判定。5.6 的 G9 回归项（阴影开关回读、2.3 三态、2.6 HUD、模块 4 面板、第 8 步漏光）是在 found=5 状态完成并已通过的，不受本次性能复测影响。

### 五、G9 各项状态汇总

| G9 分项 | 状态 | 依据 |
| --- | --- | --- |
| 只有手灯投影（阴影开关回读） | 通过 | 5.6：DoorLeak false / L01 false / 手灯 true |
| 1080p 四机位中位 ≥60 | 通过 | 本轮 Standalone 91.28–102.46 fps |
| 2.3 手灯三态 | 通过 | 5.6：0/2500/3400，回读一致 |
| 2.6 HUD 动词 | 通过 | 5.6：门/碑/罐/墙/移开五用例 + live 阅读 |
| 模块 4 面板开合 | 通过 | 5.6：open 560×340 / close 隐藏 |
| 第 8 步漏光 | 通过 | 5.6：DoorLeak 200 在场（G3 后为 150，见 G3 处置记录） |

### 六、证据文件

_s09_g9_standalone.json：本轮 8 组合（P1–P4 × 1080p/1440p）完整数据、逐帧间隔、cvars 回读、门限汇总。

_s09_g9_standalone.py：可复跑基准脚本（运行时 r.SetRes 1920x1080w，门限按视口 + 渲染估算双重校验）。

_s09_g9_standalone_1423.json：早前 1423×889 预跑（旁证）。

_s09_g9_res_probe.py / _s09_g9_res_probe.json：窗口分辨率探针（1920×1080 / 1600×900 / 1280×720 均精确生效）。

_s09_g9_probe.json：前台 PIE 四机位（16.65–16.74 ms，60 Hz 呈现上限）。

_s09_g9_fg.log：前台 PIE 保持日志（119 次 fg=UnrealEditor）。

_s09_g9_launch_game.ps1、_s09_g9_game_fg.ps1、_s09_g9_paths.json：Standalone 启动、前台保持与路径配置。

_s09_g9_standalone.log、_s09_g9_game_fg.log：本轮运行日志。

### 七、落盘与后续口径

本次未修改任何场景文件，未在编辑器存盘；仅新增测量脚本与结果文件。

#### 5.6 总回执的 G9 行保留原“不通过（PIE 口径）”记录，本记录作为补充裁定，不篡改已交付回执。

后续性能验收建议固定两条：① 以 Standalone（Development）为准；② 若用 PIE，必须确认窗口在前台，并注明 60 Hz 呈现上限，后台 PIE 数据不得作为运行时结论。

## 4｜ue-blueprint-agent 评审（2026-12-22）

来源：ue-blueprint-agent-评审.md｜原文首行标题：ue-blueprint-agent 评审

审阅对象：C:\Users\lenovo\Downloads\ue-blueprint-agent.zip（22,979 B，14 个条目，sha256 e71f0e41…8687d1d0）
审阅日期：2026-12-22
审阅方式：全部源码通读 + 本机 UE 5.8.4（5.8.4-58902052）实机只读探针 + 包源码静态编译与策略层离线测试

### 一、结论摘要

技术路线成立，但包本身不能单独工作 。它只是"规格 → 蓝图节点"的 Agent 壳，真正操作 UE 的代码在外部依赖 unreal-engine-mcp（不在包内，需单独获取与审查）。

本机实机验证通过 ：UE 5.8.4 确实暴露 unreal.BlueprintGraphEditor，取图句柄、列节点、定位事件、列 palette 全部可用；这正是 R7 时未能找到的节点创建能力所在。

R7 报告的首行结论需要更正 ：当时只核了 BlueprintEditorLibrary（确实没有建节点接口），漏查了同模块 5.8 新类 BlueprintGraphEditor。R7 的"时间不够"判断仍成立，但"本机无接口"的说法不准确。

有 4 处必须先处理才能用于本项目 ：目标蓝图路径不锁定、Sequence 缺口、每步自动保存行为、外部 LLM 数据外发。

建议引入方式：先审 unreal-engine-mcp 源码 → 装依赖 → 在授权诊断目录做一次 3–5 节点的端到端试跑 → 再谈 03 规格正式跑图。

### 二、这个包是什么

结构：一个 OpenAI 兼容 LLM 驱动的 CLI Agent，包内共 14 个文件。

| 部件 | 文件 | 作用 |
| --- | --- | --- |
| CLI | ue_agent/__main__.py | check / run / catalog 三个命令；读 .env |
| Agent 循环 | ue_agent/agent.py | preflight → tool calling 循环 → 编译验证与最多 2 轮修复 |
| MCP 客户端 | ue_agent/mcp_client.py | 用 sys.executable -m unreal_mcp.server 以 stdio 启动外部 MCP 服务 |
| 工具白名单 | ue_agent/toolset.py | 19 个工具，明确不暴露 ue_exec_python |
| 策略护栏 | ue_agent/policy.py | 函数路径正则 + 严格目录 + palette 先查后建 + 仅删本次创建节点 |
| 函数目录 | ue_agent/catalog.py | 14 条 UFunction 路径 + 类目录 + 特殊节点规则 |
| 系统提示 | ue_agent/prompt.py | 12 条工作原则（先读后写、缺信息就停等） |
| 规格样例 | examples/03-spec.md | 即此前给出的 03 规格表格 |
| 依赖 | requirements.txt | mcp>=1.0,<2、openai>=1.0、unreal-engine-mcp>=0.10.0 |

真实链路：

LLM API  ←→  ue_agent（本机 Python）

│ stdio

▼

python -m unreal_mcp.server（unreal-engine-mcp，包外）

│ UE Python Editor Script Plugin + Enable Remote Execution

▼

unreal.BlueprintGraphEditor（UE 5.8 新增）

关键事实：ue-bp-* 系列工具的实现全在 unreal-engine-mcp 里，包内看不到。包是否可用，一半取决于这个包外组件。

### 三、实机核验结果

以下全部为本机 UE 5.8.4 只读探针结果（未创建、未修改任何资产；事后核验 dirty_maps=[]、dirty_content=[]）。

#### 3.1 类与句柄

| 项目 | 结果 | 证据 |
| --- | --- | --- |
| unreal.BlueprintGraphEditor 存在 | 是，类路径 /Script/BlueprintEditorLibrary.BlueprintGraphEditor | logs/bge_probe.json |
| 取图句柄 get_graph_editor_by_name(blueprint, graph_name) | 可用，返回 BlueprintGraphEditor 实例 | logs/bge_probe3.json |
| 列出节点 list_all_nodes() | 可用（测试图返回 3 个 K2Node_Event） | 同上 |
| 定位事件 find_event_node("ReceiveBeginPlay") | 命中 | 同上 |
| 错误节点 list_nodes_with_errors() | 可用（返回 0） | 同上 |

#### 3.2 建节点与改图能力

| 需求 | API（本机已确认存在） | 说明 |
| --- | --- | --- |
| 函数调用节点 | add_call_function_node(function_path) | 直接吃 /Script/<Module>.<Class>:<Function>，与包的函数目录设计完全对齐 |
| 特殊节点 | `create_node_from_name("Category | Name", location, context_pins, declaring_class=None)` |
| Branch | add_branch_node() | typed，不受本地化影响 |
| Custom Event | add_custom_event_node(event_name) | 仅事件图 |
| 变量 Get/Set | add_get_member_variable_node / add_set_member_variable_node | 可按 class_path 指定归属类 |
| 成员变量 | add_member_variable(member_name, pin_type, value) | 类型用 EdGraphPinType |
| 宏（Sequence 等） | add_macro_node(macro_path) | 返回 K2Node_MacroInstance； 这是 Sequence 的替代入口 |
| 动态加引脚 | add_node_pin(node) | 文档明确支持 Sequence、Switch、Make Array 等 |
| 删除节点 | remove_nodes(nodes) |  |
| 连接引脚 | BlueprintGraphPinLibrary.try_create_connection(pin, other) | 另有 can_create_connection、list_connected_pins、get_owning_node、get_pin_name、is_same_native_pin |
| 读写引脚默认值 | BlueprintGraphPinLibrary.set_pin_value / get_pin_value |  |
| 编译 | BlueprintEditorLibrary.compile_blueprint | R7 时已确认存在 |

BlueprintGraphEditor 本体 没有  connect_pins / set_pin_value / compile_blueprint，这三类要走 BlueprintGraphPinLibrary 和 BlueprintEditorLibrary。包的工具如果只调 BlueprintGraphEditor 会缺连接能力，实际实现必须组合这两个类——这属于 MCP 侧实现细节，需要看源码确认。

#### 3.3 palette 实况（中文编辑器）

list_available_nodes([]) 返回  40,824 项 ，分类本地化不统一：

| 目标节点 | 实际 palette 名称 |
| --- | --- |
| Make ModifyContextOptions | `工具 |
| Break ModifyContextOptions | `工具 |
| Add Mapping Context | `输入 |
| Set Timer by Function Name | `工具集 |
| Is Local Controller | `Pawn |
| Get Controlled Pawn | `Pawn |
| Cast To Controller | `工具 |
| Sequence | 全表不存在 （` |
| Branch | palette 不存在（有 typed 方法） |

结论：

包"先查 palette 再创建"的设计方向正确，40,824 项里名字不可硬编码。

Sequence 在 palette 查不到 ，按包的系统提示第 12 条会被判"缺信息就停"。而 03 规格明确要求 Sequence。包内没有 add_macro_node 通道，这是真实功能缺口。替代方案：add_macro_node('/Engine/EditorBlueprintResources/StandardMacros.StandardMacros:Sequence')，需在 MCP 侧补一个工具或在包裹层加一行。

GetLocalPlayerSubsystem 在 palette 里同样查不到（本地化名未知），但函数节点走 add_call_function_node 的 UFunction 路径，不依赖 palette，理论不受影响； UFunction 路径能否真的建出节点尚未实测 （属于写操作，等授权）。

另注意：unreal.SubsystemBlueprintLibrary 在 Python 侧未导出（has_SubsystemBlueprintLibrary=false），这不影响 UFunction 路径建节点，但意味着不能靠 Python 类校验该路径，只能实建验证。

#### 3.4 包代码质量

| 检查 | 结果 |
| --- | --- |
| 8 个 .py 文件 py_compile | 全部通过 |
| 策略层离线断言（function_path 合法/非法、palette 先查后建、仅删自建节点） | 通过 |
| 官方离线 smoke test | 跑不起来 ：agent.py 顶层 from openai import AsyncOpenAI，本机 Python 3.14.6 未装 openai |
| 依赖状态 | openai、mcp、unreal_mcp 均未安装 |

### 四、覆盖度对照（03 规格 × 包工具）

| 03 规格需求 | 包内工具 | 判定 |
| --- | --- | --- |
| 函数调用（取控制器/Pawn/子系统/定时器/日志/Append） | ue_bp_add_call_function + 14 条目录 | 覆盖；目录含 SubsystemBlueprintLibrary:GetLocalPlayerSubsystem、接口版 Add/Remove/HasMappingContext、Concat_StrStr |
| Branch | ue_bp_add_branch | 覆盖 |
| Sequence | 无专用工具，依赖 palette | 缺口 （palette 查不到，需 add_macro_node 通道） |
| 变量 Get/Set + 成员变量 | ue_add_variable + ue_bp_add_variable_node | 覆盖（类型定义在 MCP 侧，未见实现） |
| Make/Break ModifyContextOptions | ue_bp_add_node_by_name（先查 palette） | 覆盖，中文名已确认存在 |
| Custom Event | ue_bp_add_custom_event | 覆盖 |
| BeginPlay/EndPlay | ue_bp_add_event_override（ReceiveBeginPlay/ReceiveEndPlay） | 覆盖 |
| Dynamic Cast | palette `工具 | Casting |
| 引脚连线与默认值 | ue_bp_connect / ue_bp_set_pin_value | 工具存在，实现在 MCP 侧，未见源码 |
| 编译与错误检查 | ue_compile_blueprint + ue_bp_graph_info | 覆盖， 但工具会编译并保存 |
| 新建蓝图资产 | 无 | 缺口（README 自认；可用 create_blueprint_asset_with_parent 补一行） |
| PIE 临时生成实例 | 无 | 不在本包范围；R7 的第二个阻塞仍未解决 |

### 五、安全与合规风险

按严重度排序：

目标蓝图路径不锁定（高）
ToolPolicy.validate 只校验工具名、function_path、node_name 和删除节点， 不校验 blueprint_path / graph_name 是否等于配置的目标 。LLM 生成的工具参数理论上可指向任意蓝图，仅有系统提示第 10 条的文字约束。对"只允许修改授权资产"的纪律来说这是硬缺口，需要补 3 行校验（arguments.get("blueprint_path") == config.blueprint_path）。

每步自动编译并保存（高）
README 明说"每个节点工具会自动编译并保存 Blueprint"。这意味着失败会留下半成品落盘，且无法只读预演。对诊断蓝图可接受（正符合"定向保存诊断蓝图"授权），对其他资产不可接受——必须靠路径锁定 + 只在授权目录使用。

规格与蓝图结构外发（高）
LLM 会收到：03 规格全文、蓝图资产路径、节点清单、编译错误信息。这些都是本项目内部数据。R7 工单的脱敏纪律（不夹带工程名/路径）在这种架构下无法满足，除非用本地模型或另行批准外发范围。

外部依赖未审（中高）
unreal-engine-mcp>=0.10.0 不在包内，却是唯一实际碰 UE 的代码；requirements.txt 也只锁了下限。安装前必须拿到源码审查（它拿到的是远程执行权限）。同时本机 Python 3.14.6 较新，mcp 包兼容性需安装时验证。

Experimental API（中）
BlueprintGraphEditor 是 5.8 新增类，README 自己标注 Experimental。5.8.x 小版本升级可能改签名，需锁定引擎小版本或做回归。

密钥与费用（中）
需 OpenAI 兼容 API key；一次 03 规格 20+ 节点、每步至少一次 LLM 往返 + 工具结果回灌，token 消耗不小。

小问题（低）

离线测试需要 openai 才能 import，测试环境未隔离依赖。

_load_dotenv() 读项目根 .env 并不覆盖已有环境变量，行为合理；但 .env 里放 key 需注意泄露面。

### 六、与 R7 报告的关系（重要更正）

R7 交付包 check.md 首行写了"蓝图实例=未建立（阻塞：本机UE 5.8.4 Python无函数调用节点创建接口……）"。

这个说法不准确，需要更正 ：

当时我只检查了 unreal.BlueprintEditorLibrary 的 103 个函数（它确实没有任何节点创建/连线接口），并据此下了结论。

漏查了同模块的 5.8 新类 unreal.BlueprintGraphEditor。本次实机已证明：该类存在，且 add_call_function_node、create_node_from_name、add_branch_node、add_custom_event_node、add_variable_node 系列、add_macro_node、remove_nodes、list_all_nodes、find_event_node 全部可用，取句柄也成功。

当时另一个依据"编辑器界面搭建在 T0+12 窗口内不可完成"仍然成立：从零手写 20+ 节点、连线、编译校验，在 12 分钟内确实不现实，且当时没有任何封装。但阻塞原因应表述为"R7 窗口内未找到建节点入口（漏查 5.8 新类），且无封装可用"，而不是"本机无接口"。

R7 的交付包已发出，不建议改动已交付文件；本评审文档即为对用户的正式补充说明。R7 未执行的 #336/#337 两项任务（建诊断蓝图、首次 PIE）在原理上已解除第一个阻塞，但 第二个阻塞（PIE 里临时生成诊断实例）仍未解决 ：本机 Python 侧没有可用的运行时 spawn 入口（GameplayStatics.spawn_actor_from_class 未导出、编辑器 spawn 只作用于编辑器世界）。可行性较高的路线是诊断蓝图编译成功后用控制台 Summon 召唤，但 未实测 。

### 七、建议的引入路径（若批准）

| 阶段 | 内容 | 需批准事项 |
| --- | --- | --- |
| 0 审查 | 获取并审阅 unreal-engine-mcp 源码；确认其 stdio 启动、工具实现、是否含 exec_python 类危险工具 | 允许下载/解压该包 |
| 1 安装 | 在独立 venv 装 openai、mcp、unreal-engine-mcp；跑 python -m ue_agent check --ue | 安装依赖 |
| 2 加固 | 给 policy.validate 加 blueprint_path 锁定；补 Sequence 的 add_macro_node 通道；把"自动保存"限制在授权目录 | 修改包代码（本地副本） |
| 3 端到端试跑 | 在测试副本工程新建空白诊断蓝图，只建 3–5 个节点（Branch + PrintString + 一个变量 Get）并编译，验证整条链路 | 新建一个诊断资产（建议在新工单授权） |
| 4 正式用 | 按新工单跑 03 规格；LLM 外发范围与密钥另批 | LLM API 与数据外发 |

不建议直接拿它跑 03 规格。先阶段 3 通过，再谈正式图。

### 八、证据文件

均在 outputs/S09-B-012-R7_work/logs/ 下：

bge_probe.json：类存在性 + 79 项方法清单 + 两个核心方法 docstring

bge_probe2.json：取句柄/建节点/宏/引脚完整签名

bge_probe3.json：实机取句柄、列 3 节点、0 错误、BeginPlay 命中

bge_probe4.json / bge_probe5.json / bge_probe6.json：palette 本地化实况与 Sequence 缺失证据

bge_probe7.json：add_macro_node、add_node_pin、BlueprintGraphPinLibrary 全量方法

state_after_review.json：审阅后零脏包、PIE 未运行、R7 目标资产仍未创建

## 5｜UE 5.8 蓝图节点接口核实、R7 结论更正与 ue-blueprint-agent 评审（2026-12-22）

来源：R7_更正与ue-blueprint-agent评审.md｜原文首行标题：UE 5.8 蓝图节点接口核实、R7 结论更正与 ue-blueprint-agent 评审

本文件为自包含技术报告，供外部咨询方（ChatGPT）阅读与判断。
已脱敏：不含本机用户路径、工程磁盘路径、机器名。UE 资产路径（/Game/...）为项目内部 QA 路径。

日期：2026-12-22
环境：Unreal Engine 5.8.4（5.8.4-58902052+++UE5+Release-5.8），Windows，测试副本工程
验证方式：UE Python 远程执行（Python Editor Script Plugin + Enable Remote Execution），全部探针为只读，不创建、不修改任何资产

### 一、背景

此前 R7 工单要求：在限定窗口内（P0 后约 12 分钟）核实"可用的蓝图编辑方式"与"PIE 临时生成实例入口"；若能创建节点则搭建诊断蓝图 /Game/S09_B/QA012_R7/Diagnostics/BP_S09_R7_InputProbe（父类 Actor），若不能则记录具体阻塞、不退回旧方案、提前交阶段包。

当时的结论（已交付）：

检查了 unreal.BlueprintEditorLibrary 的 103 个函数，其中没有任何"函数调用节点 / 分支 / 变量节点"的创建入口；

EdGraph.get_editor_property("nodes") 报 protected；

判定"本机 UE 5.8.4 Python 无函数调用节点创建接口"，诊断资产未建，零写入，交阶段包。

后续审阅第三方包 ue-blueprint-agent 时，其 README 声称依赖 UE 5.8 新增的 unreal.BlueprintGraphEditor（5.7 及更早没有该类）。据此补做核实，发现上述结论不完整。

### 二、实机核实结果（只读）

#### 2.1 类与句柄

| 项目 | 结果 |
| --- | --- |
| unreal.BlueprintGraphEditor 是否存在 | 存在，类路径 /Script/BlueprintEditorLibrary.BlueprintGraphEditor |
| 取图句柄 | BlueprintGraphEditor.get_graph_editor_by_name(blueprint, graph_name) 返回 BlueprintGraphEditor 实例 |
| 列出节点 | list_all_nodes() 正常（测试图返回 3 个 K2Node_Event） |
| 定位事件 | find_event_node("ReceiveBeginPlay") 命中 |
| 错误节点查询 | list_nodes_with_errors() 可用（返回 0） |
| 副作用核验 | 探针结束后脏地图包 0、脏内容包 0、PIE 未运行、目标资产仍未创建 |

#### 2.2 建节点与改图方法（均在类上确认存在）

| 能力 | 方法 | 备注 |
| --- | --- | --- |
| 函数调用节点 | add_call_function_node(function_path) | 参数为完整 UFunction 路径 /Script/<Module>.<Class>:<Function> |
| 特殊节点（按 palette 名） | `create_node_from_name("Category | Name", location, context_pins, declaring_class=None)` |
| Branch | add_branch_node() | typed |
| Custom Event | add_custom_event_node(event_name) | 仅事件图 |
| 变量 Get/Set | add_get_member_variable_node(member_name, class_path="") / add_set_member_variable_node(...) | 可指定归属类 |
| 成员变量 | add_member_variable(member_name, pin_type, value) | 类型为 EdGraphPinType |
| 宏节点 | add_macro_node(macro_path) → K2Node_MacroInstance | Sequence 等标准宏的入口 |
| 动态加引脚 | add_node_pin(node) | 文档写明支持 Sequence、Switch、Make Array 等 |
| 删除节点 | remove_nodes(nodes) |  |
| 注释节点 | add_comment_node(...) |  |
| 重定向节点类 | retarget_node_class(node, old_class, new_class) |  |

#### 2.3 连接、引脚值、编译

BlueprintGraphEditor 本体不含连接与编译方法，这三类能力在同版本的其他类上：

| 能力 | 方法（unreal.BlueprintGraphPinLibrary / unreal.BlueprintEditorLibrary） |
| --- | --- |
| 连接引脚 | try_create_connection(pin, other)、can_create_connection、list_connected_pins、break_pin_links |
| 引脚身份 | get_owning_node、get_pin_name、is_same_native_pin、get_pin_direction、get_pin_type |
| 引脚默认值 | set_pin_value(pin, value)、get_pin_value(pin) |
| 编译 | BlueprintEditorLibrary.compile_blueprint（R7 时已确认） |

#### 2.4 palette 实况（重要）

list_available_nodes([]) 返回 40,824 项，本地化不统一：

| 目标节点 | 实际 palette 名称 |
| --- | --- |
| Make ModifyContextOptions | `工具 |
| Break ModifyContextOptions | `工具 |
| Add Mapping Context | `输入 |
| Set Timer by Function Name | `工具集 |
| Is Local Controller | `Pawn |
| Cast To Controller | `工具 |
| Sequence | 全表不存在 （` |
| Branch | palette 不存在（有 typed 方法，不受影响） |

说明：palette 名称不可硬编码（分类中文/英文混排、大小写不稳定），必须"先查后建"。Sequence 的可行替代路径是 add_macro_node('/Engine/EditorBlueprintResources/StandardMacros.StandardMacros:Sequence')， 该路径尚未实机验证 （创建操作属写入，等待授权）。

另：unreal.SubsystemBlueprintLibrary 在 Python 侧未导出（hasattr 为假），这不影响用 UFunction 路径创建 GetLocalPlayerSubsystem 节点（节点由路径字符串解析），但意味着不能靠 Python 类做前置校验，只能实建验证。

### 三、R7 结论更正

原文 ："蓝图实例=未建立（阻塞：本机 UE 5.8.4 Python 无函数调用节点创建接口，编辑器界面搭建在 T0+12 窗口内不可完成）"

更正后 ：

本机 UE 5.8.4  有 节点创建接口，位于 5.8 新增类 unreal.BlueprintGraphEditor（/Script/BlueprintEditorLibrary.BlueprintGraphEditor）。R7 当时只核了 BlueprintEditorLibrary，漏查该类，属核实范围不完整。

R7 的"12 分钟窗口内不可完成"判断仍然成立：从零手写 20+ 节点、连线、编译校验且无任何封装，在窗口内不现实；但阻塞原因应表述为"窗口内未找到入口（漏查新类）、无封装可用"，而非"本机无接口"。

R7 交付包已发出，不再改动；本报告为正式更正说明。

### 四、第三方包 ue-blueprint-agent 评审

对象：ue-blueprint-agent.zip（14 文件，22,979 B），一个 OpenAI 兼容 LLM 驱动的蓝图搭建 CLI Agent。

#### 4.1 架构

LLM API ←→ ue_agent（本机 Python，14 文件）

│ stdio

▼

python -m unreal_mcp.server（unreal-engine-mcp，不在包内）

│ UE Python Editor Script Plugin + Enable Remote Execution

▼

unreal.BlueprintGraphEditor

包内：CLI、Agent 循环（tool calling + 最多 2 轮修复）、19 个白名单工具、策略护栏（函数路径正则 + 严格目录 + palette 先查后建 + 仅删本次创建节点）、14 条函数目录、12 条系统提示。

包外：unreal-engine-mcp>=0.10.0 未随包分发， 所有实际碰 UE 的代码都在这里 ，需单独审查。

明确不暴露 ue_exec_python，安全边界方向正确。

#### 4.2 对 03 规格的覆盖度

| 需求 | 判定 |
| --- | --- |
| 函数调用（取控制器/Pawn/子系统/定时器/日志/Append） | 覆盖（目录含 SubsystemBlueprintLibrary:GetLocalPlayerSubsystem、接口版 Add/Remove/HasMappingContext、Concat_StrStr） |
| Branch | 覆盖（typed 工具） |
| Sequence | 缺口 ：无专用工具，palette 又查不到，按包规则会判"缺信息就停" |
| 变量 Get/Set + 成员变量 | 覆盖（类型定义在 MCP 侧，未见实现） |
| Make/Break ModifyContextOptions | 覆盖（中文 palette 名已确认存在） |
| Custom Event / BeginPlay / EndPlay | 覆盖 |
| Dynamic Cast | 覆盖（palette `工具 |
| 引脚连线/默认值 | 工具存在，实现在 MCP 侧，需看源码 |
| 编译与错误检查 | 覆盖，但工具会 编译并保存 |
| 新建蓝图资产 | 无 （README 自认；可用 create_blueprint_asset_with_parent 补一行） |
| PIE 临时生成实例 | 无 ，不在本包范围 |

#### 4.3 包代码检查

8 个 .py 文件 py_compile 全部通过；

策略层离线断言通过（function_path 合法/非法、palette 先查后建、仅删自建节点）；

官方离线 smoke test 在本机跑不起来：agent.py 顶层 from openai import AsyncOpenAI，本机 Python 3.14.6 未安装 openai/mcp/unreal-engine-mcp。

#### 4.4 四个必须先处理的问题

目标蓝图路径不锁定（高） ：policy.validate 不校验 blueprint_path/graph_name，LLM 参数理论上可指向任意蓝图，仅靠系统提示文字约束。需补 3 行校验。

每步自动编译并保存（高） ：README 明说每个节点工具会自动编译并保存。失败会留下半成品落盘；只可用于授权的诊断目录。

规格与蓝图结构外发（高） ：LLM 收到规格全文、蓝图路径、节点清单、编译错误，与"不夹带工程/路径"的脱敏纪律冲突，需单独批准外发范围或用本地模型。

外部依赖未审（中高） ：unreal-engine-mcp 持有远程执行权限，安装前必须审源码；requirements.txt 只锁下限 >=0.10.0。

另：BlueprintGraphEditor 是 5.8 新增、README 自标 Experimental，5.8.x 升级需回归。

### 五、未解决问题清单（供外部判断）

PIE 临时生成实例入口仍未解决 ：本机 Python 侧无可用运行时 spawn（GameplayStatics.spawn_actor_from_class 未导出；编辑器 spawn 只作用于编辑器世界）。候选路线：诊断蓝图编译成功后用控制台 Summon 召唤； 未实测 。

Sequence 建节点路径 ：add_macro_node + 标准宏路径待实机验证；若失败，需确认 create_node_from_name 是否接受不在 list_available_nodes 里的名字（其自带示例含 palette 查不到的 Branch，说明两者不是同一集合）。

GetLocalPlayerSubsystem 等 UFunction 路径 ：语法正确性未实建验证。

包的加固点 ：目标路径锁定、Sequence 通道、"自动保存"限定授权目录。

引入方式 ：建议分阶段——审 MCP 源码 → 装依赖跑 check --ue → 授权诊断目录做 3–5 节点端到端试跑 → 再谈 03 规格正式跑图。

新工单边界建议 ：若重开，应沿用 R7 的隔离纪律（仅授权一个诊断资产、定向保存、禁止 Save All、A/B 图只读），并先解决 PIE 生成入口的可行方案再进 PIE。

### 六、证据摘要（探针输出，均为只读）

| 探针 | 关键输出 |
| --- | --- |
| 类与方法清单 | BlueprintGraphEditor 存在；79 个方法；add_call_function_node/create_node_from_name/add_branch_node/add_custom_event_node/add_macro_node/remove_nodes 等均在 |
| 签名 | get_graph_editor_by_name(blueprint, graph_name)；create_node_from_name(node_with_category, location, context_pins, declaring_class=None)；add_macro_node(macro_path) |
| 句柄实取 | 返回实例；3 节点；0 错误；BeginPlay 命中 |
| palette | 40,824 项；Sequence 全表缺失；中文/英文分类混排 |
| 引脚库 | try_create_connection/set_pin_value/get_pin_value/list_connected_pins/get_owning_node 等齐全 |
| 副作用 | 脏包 0；PIE 未运行；R7 目标资产仍未创建 |

本报告与探针原始 JSON、第三方包评审全文一同归档在本地工作目录，可按需另行提供。

## 6｜S09-B-017 PIE 性能复测（VSM 1→0→1 单场 A/B）回传摘要（2026-12-25）

来源：S09-B-017-PIE_perf_return/summary.md｜原文首行标题：结论：实测完成、数据有效、过程有缺陷｜单场 PIE（视口内，1696×983）内 VSM 1→0→1，三组共 65 个样本、0 采样失败，切换读回全部成功｜稳态中位数：VSM=1 112.8 / VSM=0 108.3…

结论：实测完成、数据有效、过程有缺陷｜单场 PIE（视口内，1696×983）内 VSM 1→0→1，三组共 65 个样本、0 采样失败，切换读回全部成功｜稳态中位数：VSM=1 112.8 / VSM=0 108.3 / VSM=1 复测 118.6 FPS—— 本视角下关闭 VSM 没有更快，反而低约 4–10% （受 DDC 维护与切换重建干扰）｜PIE 由手动 Alt+P 启动；Python 启停 PIE 在 5.8.4 必崩（启动崩 2 次、结束崩 1 次，均在样本之外）｜未保存地图、未改配置、未 Build、未 Package；37 项哈希 / ini / Content 4,805 文件 / 13 项 SaveGames 全部不变

本令为 只读性能实测 ：一次 PIE 会话内把 r.Shadow.Virtual.Enable 依次设为 1 → 0 → 1，按 1 s 间隔采样帧计数器，量化开/关 VSM 的帧率差。全程未保存地图、未改配置文件、未 Build Lighting、未执行 Package、未写 SaveGames。会话末由 Python 触发结束 PIE 时编辑器崩溃，但 65 个样本在此前已全部落盘；未使用 kill/taskkill，进程自行退出。

1. 任务、口径与时间线

#### 1.1 任务

目标：补一次  PIE 内 的 VSM 开/关 A/B 实测，回答“VSM 在当前场景是否明显吃帧”。

边界：会话内切换 CVar；不落盘、不改 ini、不 Build、不 Package；保留正式存档与原工程。

前置：S09-B-016 已把 r.Shadow.Virtual.Enable=True 写入 DefaultEngine.ini（74b8f638… / 2,116 B），本轮 PIE 即在该默认开启状态下开始。

#### 1.2 测量口径

| 项 | 值 |
| --- | --- |
| 引擎 / 工程 | UE 5.8.4-58902052+++UE5+Release-5.8；E:/UE虚幻引擎/UE5.8/我的项目/我的项目.uproject |
| 地图 | /Game/_MyProject/Maps/夏朝（PIE 复制为 UEDPIE_0_夏朝） |
| PIE 形态 | 视口内 PIE （In-Viewport），客户区  1696×983 ；非新窗口、非 Standalone |
| 机位 | 玩家出生点默认机位，采样期间未移动、未输入 |
| 帧率口径 | unreal.SystemLibrary.get_frame_count()（GFrameCounter）+ 进程内 time.time()；FPS = Δframe/Δwall；约 1 s 一个区间； 非 stat unit、非 ProfileGPU、非 GPU 计时 |
| 分组 | A_vsm1（25 样本）→ 切 0 → B_vsm0（25）→ 切 1 → C_vsm1（15） |
| 会话 | PID 25348，16:17:09 启动；16:18:5x 强制前台并  手动 Alt+P ；16:19:06 创建 PIE world；16:19:07 PIE总开始时间：1.343秒；16:21:52 结束 PIE 时崩溃 |
| 驱动 | _driver_pie_running.py 16:19:49–16:23:53，exit 0；open_attempts=1（一次连上） |

为什么是视口内 PIE ：5.8 的 LevelEditorSubsystem.editor_request_begin_play() 强制 DestinationSlateViewport=ActiveLevelViewport，Python 无法启动“新窗口 PIE”；手动 Alt+P 在本工程设置下同样落在视口。故本轮不能宣称“独立 PIE 窗口”口径。

#### 1.3 解节流设置（会话内，仅内存）

| 命令 | 读回 | 目的 |
| --- | --- | --- |
| Slate.bAllowThrottling 0 | 0 | 关闭 Slate 节流 |
| t.IdleWhenNotForeground 0 | 0 | 失焦不降频 |
| t.MaxFPS 0 | 0 | 取消帧率上限 |
| r.VSync 0 | 0 | 关垂直同步 |
| r.VSyncEditor 0 | 0 | 关编辑器分支 VSync（SlateRHIRenderer.cpp:188） |
| r.DontLimitOnBattery 1 | 1 | 解除电池 60 FPS 限制（EditorEngine.cpp:2523-2567） |

第三条常见根因 bThrottleCPUWhenNotForeground（EditorPerformanceSettings 默认 true，失焦 3 FPS）在 5.8 Python 中 未暴露 （unreal.EditorPerformanceSettings → AttributeError），无法内存关闭；本轮靠“编辑器保持前台”规避（Alt+P 前已 SetForegroundWindow）。

在 PIE 中执行上述命令时日志出现 LogUtils: Error: The Editor is currently in a play mode.（16:19:51、16:20:38、16:21:14），但每条命令的 读回值均正确 ，属提示性报错，不影响生效。

PIE 中 ues.get_editor_world() 返回 None，记录里的 world 字段报 NoneType；execute_console_command(None, cmd) 仍全局生效（VSM 0/1 与上表 6 项均读回验证）。

#### 1.4 时间线

| 本地时间 | 事件 |
| --- | --- |
| 16:17:09 | 编辑器启动（PID 25348，直接打开夏朝） |
| 16:18:5x | 强制前台 + 手动 Alt+P（_focus_play.py，fg_after 同窗口） |
| 16:19:06 | Created PIE world（StaticDuplicateObject 0.387 s） |
| 16:19:07 | PIE 总开始时间 1.343 s |
| 16:19:51 | s1_init：CVar 基线 + 解节流 + 窗口 1696×983 |
| 16:20:13–16:20:38 | A_vsm1：25 样本 / 24 区间 |
| 16:20:38 | 切 VSM 1→0，读回 0，ok=true |
| 16:20:48–16:21:14 | B_vsm0：25 样本 / 24 区间 |
| 16:21:14 | 切 VSM 0→1，读回 1，ok=true |
| 16:21:34–16:21:48 | C_vsm1：15 样本 / 14 区间 |
| 16:21:48 | s9 调用 editor_request_end_play()（0.0 s 返回） |
| 16:21:49 | BeginTearingDown / CleanupWorld / 关闭 PIE online subsystems |
| 16:21:52 | 编辑器崩溃（EXCEPTION_ACCESS_VIOLATION，python311 栈） |
| 16:23:53 | driver 的“等待 PIE 结束”轮询 120 s 超时后收尾，exit 0 |

2. 执行过程与已知缺陷（PIE 启停崩溃）

#### 2.1 三次崩溃与一次绕行

| 尝试 | 时间 | 触发 | 结果 | 异常地址 | 音频 5 s 超时 |
| --- | --- | --- | --- | --- | --- |
| attempt1 | 16:02:39–16:03:29 | editor_request_begin_play | 崩溃 | 0x00007fff00007383 | 无 |
| attempt2a | 16:10:06–16:12:12 | 连接编辑器 | 连接失败（编辑器尚在启动） | — | — |
| attempt2b | 16:13:22–16:13:32 | editor_request_begin_play | 崩溃（6.1 s 后） | 0xffffffffffffffff | 有 |
| 成功场 | 16:18:5x | 手动 Alt+P | PIE 正常，采样完成 | — | 无 |
| attempt3 | 16:21:48–16:21:52 | editor_request_end_play | 崩溃（3.5 s 后） | 0x00007ff800007383 | 无 |

三次崩溃调用栈同构：python311.dll ×5 → UnrealEditor-PythonScriptPlugin.dll ×2 → CoreUObject ×4 → Engine/UnrealEd ×若干 → UnrealEditor.exe → KERNEL32。

attempt2b 在 Created PIE world 之后 6.1 s 内没有任何 PIE: World Init / Compacting FUObjectHashTables / Creating Audio Device 日志，随后音频报 Timeout [ 5 Seconds] waiting for h/w 并崩溃；attempt1 无音频超时也崩溃， 故音频超时是伴随现象，不是充分原因 。

反证：Dec 18 的 我的项目_2.log 一场会话 22 次 PIE 全部正常（World Init→音频→GameMode→Bringing World up (max tick rate 60)→总开始 1.535 s），该机音频设备/服务正常。

结论（本轮范围内）： 5.8.4 下用 Python 启停 PIE 会崩；手动 Alt+P 启动正常；PIE 运行期远程 Python 采样正常 。后续会话应继续“手启 PIE + 采样 + 接受结束时不优雅”的路径，或在结束前先落盘数据。

#### 2.2 本轮数据为何仍有效

65 个样本的最后一条写于 16:21:48.629（C#15，frame 17777），s9_end_pie 在 16:21:48.961 才发出；崩溃发生在 16:21:52。

samples.jsonl / samples_analysis.json / vsm_sets.jsonl 均在崩溃前落盘；driver 在 16:23:53 正常收尾（exit 0）。

崩溃属 结束 PIE 路径 ，不发生在采样窗口内；但 s10（恢复 perf 设置 + quit_editor）未执行， 节流相关 CVar 只存在于已退出的进程内存中，未落盘 。

#### 2.3 口径更正（相对 S09-B-015）

S09-B-015 的“VSM 开/关性能预演”是 编辑器视口 内测（其步骤无 begin_pie/check_pie），不是 PIE；本轮才是首次 PIE 实测，两者数值不可直接对比。

本轮 PIE 视口 1696×983，也非 1080p 全屏；跨轮比较需换算/注明。

3. 测量结果

#### 3.1 分组统计（FPS，基于相邻样本 Δframe/Δwall）

| 组 | VSM | 时间窗 | 样本 | 区间 | 帧数 | 整段 FPS | 稳态 FPS（中位数） | 稳态范围 | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A_vsm1 | 1 | 16:20:13–16:20:38（24.5 s） | 25 | 24 | 2,759 | 112.68 | 112.83 （n=19，去前 5 区间） | 100.8–118.7（全段） | 后段逐渐降至 100.8–105.9 |
| B_vsm0 | 0 | 16:20:48–16:21:14（25.4 s） | 25 | 24 | 2,184 | 85.95（含卡顿） | 108.25 （n=19，去前 5 区间） | 101.3–109.5 | 前 4 个区间 3.0/3.0/3.0/4.9，16:20:53 恢复到 89.8，16:20:54 起稳定 |
| C_vsm1 | 1 | 16:21:34–16:21:48（14.4 s） | 15 | 14 | 1,578 | 109.34（含末段停帧） | 118.6 （16:21:37–16:21:47，10 区间） | 115.1–119.1 | 前 2 区间 101.3/102.2 为切换后爬升；末区间 47.9 为结束前 hitch |

切换耗时：VSM 1→0 后  约 13 s  才恢复（16:20:39–16:20:52），表现为 3–5 FPS 的着色器/PSO 重建；VSM 0→1 的切换发生在采样前 20 s，切换瞬间未采到，采样开始后约 3 s 爬升到 118。

切换读回：16:20:38 1→0、16:21:14 0→1，vsm_after 分别为 0/1，ok=true；每组样本的 vsm 字段单一（A/C=1，B=0）。

末样本读回：vsync=0、vsync_editor=0、maxfps=0、idle=0、battery_limit=1、pie=true。

#### 3.2 关键对比

B（关 VSM） vs A（开 VSM） ：108.25 vs 112.83 → 关闭低  4.1% 。

B（关 VSM） vs C（开 VSM，DDC 维护结束后） ：108.25 vs 118.6 → 关闭低  8.7% 。

A vs C（同为开 VSM） ：C 比 A 高 5.2%，提示存在明显顺序/时间漂移（见 §4）。

整段 B 仅 85.95 FPS，是被切换后 13 s 卡顿拖低；不能把 85.95 当作 VSM=0 的稳态值。

#### 3.3 数据文件

logs/samples.jsonl（65 条原始样本）、logs/samples_analysis.json（逐区间与统计）、logs/vsm_sets.jsonl（两次切换）、logs/s1_init.json（CVar/窗口/API）、logs/driver_pie_running.json（步骤/轮询/窗口）、logs/pie_polls.jsonl、logs/current_group.json。

4. 解读与限制

方向性结论 ：在本场景、本机位、本口径下， 关闭 VSM 没有提升帧率 ；两次开 VSM 的稳态都高于关 VSM（+4.1% / +8.7%）。这不支持“VSM 是当前帧率瓶颈”的判断，也不构成“VSM 免费”的结论。

不能量化 GPU 开销 ：本轮只有帧率，没有 stat GPU / ProfileGPU / Unreal Insights 的 GPU 毫秒；GFrameCounter 是进程级帧计数，包含编辑器与 PIE 的共同帧。要回答“VSM 到底吃多少 ms GPU”，需另开计时口径。

DDC 维护干扰 ：日志显示 DerivedDataCache 维护 16:19:22–16:21:27（+00:02:05，扫描 65,996 文件 / 7,924 MiB）， 完整覆盖 A 与 B，C 在维护结束后 ；A 后段掉到 100.8–105.9、B 稳态仅 108 左右，可能与该后台 I/O 有关。A/B/C 的绝对差值应视为“本场次观察值”，不是稳定基准。

顺序/漂移 ：同为 VSM=1，C 比 A 高 5.2%；A→B→C 非随机化、非交替，存在暖机/缓存/后台任务顺序效应。严格 A/B 应做 A/B/A/B 多轮取中位数。

切换代价 ：VSM 1→0 触发约 13 s 的 3–5 FPS 卡顿（PSO/着色器重建），远大于两组稳态差；若以“玩家实际体验”评估，运行时切换 VSM 的代价高于收益。

视口内 PIE ：1696×983、非独立窗口、静态机位、无玩家输入；不代表 1080p 全屏或复杂视角。编辑器失焦 3 FPS 的 bThrottleCPUWhenNotForeground 无法用 Python 关闭，本轮靠保持前台规避，若测试期间焦点丢失会污染数据（本轮 3 FPS 卡顿均与切换同刻，未见失焦证据）。

崩溃边界 ：Python 启停 PIE 崩溃已三次复现，属工具链缺陷；本轮数据虽完整，但“结束 PIE”不可用，后续应把“采样完成即视为会话结束”，不要依赖 Python 优雅退出。

5. 磁盘后检（会话结束后）

| 项 | 结果 |
| --- | --- |
| 进程 | 无 UnrealEditor 残留；driver 16:23:53 自然结束（exit 0）；未使用 kill/taskkill |
| 37 项哈希 | 37/37 与预检一致 ，hash_changed=[]（含 13 输入资产、13 SaveGames、2 子关卡地图、2 子关卡 BuiltData、3 个 Config、1 MI、主地图+BuiltData、uproject） |
| DefaultEngine.ini | 2,116 B / 74b8f638d040dddabc55bc139eb2f71bb758660ab1a571cb9c705fa6f0e516c8；r.Shadow.Virtual.Enable=True 出现  1 次 ；未改 |
| Content 全树 | 4,805 文件 / 15,790,622,287 B / digest a984aa12… ，与预检完全一致；无新增/缺失/改动 |
| SaveGames | 13 项 ，逐项 SHA256 与预检一致；无新增/缺失 |
| Saved/Config | 39 → 42 项：新增 3 个 CrashReportClient/<GUID>/CrashReportClient.ini（对应三次崩溃）；WindowsEditor/EditorPerProjectUserSettings.ini 被编辑器重写（6f6d7407…→641f0b0e…，16:19:06，2,611,025 B，r.Shadow.Virtual 出现 0 次）；其余不变 |
| Saved 运行产物 | 26 个文件 mtime ≥ 预检时间：3 个崩溃目录（各含 我的项目.log、UEMinidump.dmp、CrashContext.runtime-xml、CrashReportClient.ini）、3 个 CrashReportClient 配置、3 组 AutoSDKInfo、3 份日志（2 份 backup + 当前 我的项目.log）、1 份 ShaderDebugInfo/.../DDCKey-Editor.txt（6.4 MB）、1 份用户设置 ini；清单见 logs/saved_touched.json |
| 保存 / Build / Package | 会话日志无 SavePackage / Build Lighting / Cook 记录；Content digest 不变；Saved/Autosaves 无新增；未写存档 |
| 崩溃证据 | 原日志与 3 个 minidump 保留在工程 Saved/Crashes/（ 未放入回传包 ，避免泄露机器信息）；文本片段已归档 logs/attempt1_crash_excerpt.log、logs/attempt2b_crash_excerpt.log、logs/attempt3_crash_on_endpie.log |

6. 交付内容与后续建议

#### 6.1 回传包

summary.md（本文件）

pre_hash.csv / post_hash.csv（37 项前后）、precheck.json / postcheck.json

samples.jsonl（65 条原始）、samples_analysis.json（逐区间与统计）

vsm_sets.jsonl / vsm_target.json / s1_init.json / driver_pie_running.json / driver_pie_running_console.log / pie_polls.jsonl / current_group.json

launch_s017.json（会话 PID/启动参数）

attempt1_crash_excerpt.log、attempt1_driver_s017.json、attempt1_driver_console.log、attempt2a_driver_open_fail.json、attempt2b_crash_excerpt.log、attempt2b_driver_crash.json、attempt3_crash_on_endpie.log

saved_touched.json（26 个运行产物清单）

SHA256.txt

不含：UEMinidump.dmp（3 份）、CrashContext.runtime-xml、完整编辑器日志、content_pre_meta.json（712 KB 全量清单）——这些留在本机，如需另行脱敏后再提供。

#### 6.2 建议

不要把 Python 启停 PIE 用于生产流程 （5.8.4 必崩）；需要 PIE 实测时用手动 Alt+P，采样完成即收工，结束动作可省略或接受崩溃。

若需要 VSM 的 绝对 GPU 开销 ：另开 stat GPU / ProfileGPU / Insights 口径，在 DDC 维护结束、场景暖机后做 A/B/A/B 多轮，报告中位数与 1% low，而不是单轮帧率。

本轮的帧率差（关 VSM 低 4–10%）不足以支持任何“关闭 VSM 提升性能”的决策；VSM 配置保持 S09-B-016 的启用状态。

崩溃目录与 minidump 属运行产物，清理需另行授权（删除类操作按红线处理）；本轮未删除任何文件。

若后续仍要复测，建议把“DDC 维护完成”加入启动门禁（日志出现 Maintenance finished 后再开始 A 组），并在样本中记录 stat unit 的 Frame/Game/Draw/GPU 四列作为交叉验证。

附：本轮一句话结论

VSM=1 在本场景视口内 PIE 中约 113–119 FPS，VSM=0 约 108 FPS；关闭 VSM 没有变快。该结果只能说明“本机位下 VSM 不是瓶颈”，不能说明 VSM 的 GPU 毫秒开销；要量化后者，需 ProfileGPU/Insights 另测。

## 7｜S09-B-022 性能实测回执（2026-12-25）

来源：S09-B-022_perf_work/S09-B-022_性能实测回执_20261225.md｜原文首行标题：S09-B-022 性能实测回执

| 项目 | 内容 |
| --- | --- |
| 回执编号 | S09-B-022-PERF-20261225 |
| 被测构建 | S09-B-022 内部施工完工版（ICC）：L_M09_Site 子关卡化 + Production 光照重建，2026-12-25 19:21 |
| 实测日期 | 2026-12-25 21:06–21:16 |
| 测法 | G9 Standalone 口径（5.1 固化，四机位 × 两档分辨率 × 240 帧墙钟） |
| 对比基线 | 2026-12-19 G9 读数（JSON 回读 VSM=0） |
| 结论 | 通过：shipping 配置 1080p 四机位全部过线；1440p 仅报告 |

### 一、任务与判定

#### 1.1 任务

对 S09-B-022 ICC 版按 G9 同一协议复跑性能：四机位（P1–P4）× 两档分辨率（1080p / 1440p）× 240 帧，与 2026-12-19 G9 基线对比，判定是否存在性能回退，并给出 VSM 开关同版对照。

#### 1.2 判定门限

1080p：四机位 中位 fps ≥ 60  且  p95 帧时间 ≤ 20 ms ，同时视口为 1920×1080、渲染估计与视口匹配。

1440p：只报告，不设门限（SP 133.333 内部 2560×1440，视口仍 1920×1080）。

场景内容在场：L_M09_Site 流送状态 loaded + visible，5 个 TargetActor Label 各命中 1 次，演员总数符合构建。

#### 1.3 判定结果

| 机位 | A 趟 1080p 中位 fps（VSM=1） | C 趟 1080p 中位 fps（VSM=1） | A/C 最高 p95 ms | 视口 / SP | 门限 | 判定 |
| --- | --- | --- | --- | --- | --- | --- |
| P1 门口 wide | 101.02 | 103.38 | 11.24 | 1920×1080 / 100 | ≥60 fps 且 ≤20 ms | 通过 |
| P2 室内中心 | 102.45 | 102.87 | 11.11 | 1920×1080 / 100 | ≥60 fps 且 ≤20 ms | 通过 |
| P3 碑阅读位 | 106.03 | 106.26 | 11.03 | 1920×1080 / 100 | ≥60 fps 且 ≤20 ms | 通过 |
| P4 S1 近景 | 107.46 | 107.01 | 11.04 | 1920×1080 / 100 | ≥60 fps 且 ≤20 ms | 通过 |

shipping 配置（VSM=1，与当前 DefaultEngine.ini 一致）最低中位帧率 101.02 fps，为门限的 1.68 倍；最高 p95 11.24 ms，为门限的 56.2%。

两趟 shipping（A、C）互差 0.2%–2.3%，排除顺序漂移。

1440p 仅报告：A 70.47–75.12 fps，C 70.46–74.13 fps，B（VSM=0）76.37–83.77 fps。

结论： S09-B-022 ICC 版无性能回退，shipping 配置下余量充足，无需因性能返工。

与 G9 对比（详见第四节）：同为 VSM=0 口径的 B 趟比 G9 快 21.2%–23.9%；即使采用更重的 VSM=1，A/C 仍比 G9 快 4.4%–12.7%。

### 二、口径与环境

#### 2.1 引擎与工程

| 项 | 值 |
| --- | --- |
| 引擎 | UnrealEditor.exe（UE 5.8.4-58902052+++UE5+Release-5.8） |
| 引擎路径 | E:\AIcourse\UE_5.8\Engine\Binaries\Win64\UnrealEditor.exe |
| 工程 | E:\UE虚幻引擎\UE5.8\我的项目\我的项目.uproject |
| 主图 | /Game/_MyProject/Maps/夏朝 |
| 子关卡 | /Game/_MyProject/Maps/L_M09_Site |
| 进程形态 | Development 独立进程（-game），非编辑器 PIE、非打包 Shipping |

启动参数：

"<proj>" /Game/_MyProject/Maps/夏朝 -game -windowed -noborder -WinX=0 -WinY=0 -ResX=1280 -ResY=720 -nosound -ExecCmds="py <script>" -abslog="<log>"

#### 2.2 分辨率与采样

启动被 GameUserSettings 落为 1280×720；pawn 就绪后运行时执行 r.SetRes 1920x1080w，回读视口 1920×1080。

1080p：r.ScreenPercentage 100，直接渲染 1920×1080。

1440p：r.ScreenPercentage 133.333，内部渲染 2560×1440，视口仍 1920×1080；只报告，不参与门限。

每个组合：门口 warm 12 s（等待流送 loaded + visible）→ 传送机位 settle 1.5 s → 连续采集 240 帧墙钟；单组合采样窗约 1.9–3.4 s。

固定 CVars：t.MaxFPS 0、r.VSync 0、r.ScreenPercentage 100（1080p）、r.DynamicRes.OperationMode 0、r.DefaultFeature.AutoExposure 0、r.EyeAdaptationQuality 0、r.MotionBlurQuality 0、t.IdleWhenNotForeground 0、viewmode lit、stat none。

VSM 按趟控制：A/C 按 ini（1），B 强制 0；运行时回读确认 A=1、B=0、C=1。

#### 2.3 机位

| 机位 | 名称 | 位置 (X, Y) | yaw / pitch | 备注 |
| --- | --- | --- | --- | --- |
| P1 | 门口 wide | (17505, 19120) | 90 / 0 | 入口正对 |
| P2 | 室内中心 | (17680, 19360) | 90 / 0 | 室内主视 |
| P3 | 碑阅读位 | (17680, 19469) | 90 / −11.9 | 碑前阅读姿 |
| P4 | S1 近景 | (18047, 18687) | −90 / −24.3 | 器物近景 |

pawn z=170，FOV 90；settle 后相机回读 z=242.15，三趟八组合完全一致。

#### 2.4 三趟设计

| 趟 | 配置 | VSM 回读 | 进程 PID | 起止 | 用途 |
| --- | --- | --- | --- | --- | --- |
| A | shipping（按 ini） | 1 | 11644 | 21:06:18–21:09:11 | 主判定 |
| B | 强制 VSM=0 | 0 | 28916 | 21:09:49–21:12:32 | 对齐 G9 读回 |
| C | shipping 重复 | 1 | 27928 | 21:13:08–21:15:53 | 拆顺序漂移 |

#### 2.5 内容在场（三趟一致）

GameplayStatics.get_streaming_level(world, "L_M09_Site")：LevelStreamingDynamic，loaded=true、visible=true；所有组合的 stream_start / settle / warm / end 均为 loaded + visible。

5 个 TargetActor Label 各命中 1 次：A_Ge_S1、A_Ge_S2、A_Qi_S3、A_Yue_S4、A_Bundle_S5；missing_labels=[]，label_errors=0。

场景演员总数 3,258（编辑器同口径 3,251，差 7 为 game-only 演员）。

#### 2.6 环境

Windows，16 GB 内存；开测前可用约 2.6 GB。

编辑器 PID 14136 后台保留（未载入大地图，工作集约 194 MB），全程未操作。

同机后台：XLSmartUI 约 3.2 GB（受保护进程，未终止、未操作）。

三趟之间未重启系统，未清理 DDC/ShaderCache。

### 三、逐组合明细

说明：所有组合 n=240、err 为空；viewport 均为 1920×1080；stream 均 loaded + visible；n_actors=3,258。

#### 3.1 A 趟（shipping，VSM=1）

| 机位 | 分辨率 | 中位帧时间 ms | 中位 fps | p95 ms | 墙钟 fps | SP |
| --- | --- | --- | --- | --- | --- | --- |
| P1 | 1080p | 9.90 | 101.02 | 11.24 | 100.72 | 100 |
| P2 | 1080p | 9.76 | 102.45 | 10.92 | 102.13 | 100 |
| P3 | 1080p | 9.43 | 106.03 | 10.93 | 106.64 | 100 |
| P4 | 1080p | 9.31 | 107.46 | 10.93 | 106.71 | 100 |
| P1 | 1440p | 14.14 | 70.72 | 15.25 | 70.80 | 133.333 |
| P2 | 1440p | 14.19 | 70.47 | 15.74 | 70.37 | 133.333 |
| P3 | 1440p | 13.31 | 75.12 | 14.63 | 75.10 | 133.333 |
| P4 | 1440p | 13.40 | 74.62 | 14.67 | 74.27 | 133.333 |

#### 3.2 B 趟（VSM=0）

| 机位 | 分辨率 | 中位帧时间 ms | 中位 fps | p95 ms | 墙钟 fps | SP |
| --- | --- | --- | --- | --- | --- | --- |
| P1 | 1080p | 8.62 | 116.02 | 9.83 | 116.57 | 100 |
| P2 | 1080p | 8.85 | 113.03 | 10.25 | 112.76 | 100 |
| P3 | 1080p | 8.38 | 119.27 | 9.89 | 119.04 | 100 |
| P4 | 1080p | 7.99 | 125.20 | 8.98 | 125.24 | 100 |
| P1 | 1440p | 12.45 | 80.33 | 13.70 | 80.11 | 133.333 |
| P2 | 1440p | 13.09 | 76.37 | 14.53 | 76.00 | 133.333 |
| P3 | 1440p | 12.31 | 81.21 | 13.73 | 81.09 | 133.333 |
| P4 | 1440p | 11.94 | 83.77 | 14.04 | 83.85 | 133.333 |

#### 3.3 C 趟（shipping 复测，VSM=1）

| 机位 | 分辨率 | 中位帧时间 ms | 中位 fps | p95 ms | 墙钟 fps | SP |
| --- | --- | --- | --- | --- | --- | --- |
| P1 | 1080p | 9.67 | 103.38 | 11.11 | 102.85 | 100 |
| P2 | 1080p | 9.72 | 102.87 | 11.11 | 102.18 | 100 |
| P3 | 1080p | 9.41 | 106.26 | 11.03 | 106.43 | 100 |
| P4 | 1080p | 9.34 | 107.01 | 11.04 | 107.02 | 100 |
| P1 | 1440p | 14.01 | 71.40 | 15.51 | 71.11 | 133.333 |
| P2 | 1440p | 14.19 | 70.46 | 15.69 | 70.39 | 133.333 |
| P3 | 1440p | 13.67 | 73.14 | 14.93 | 73.05 | 133.333 |
| P4 | 1440p | 13.49 | 74.13 | 14.58 | 74.13 | 133.333 |

### 四、对比与解读

#### 4.1 与 G9 基线（1080p）

| 机位 | G9 2026-12-19（VSM=0） | A（VSM=1） | ΔA | C（VSM=1） | ΔC | B（VSM=0） | ΔB |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P1 | 95.70 | 101.02 | +5.6% | 103.38 | +8.0% | 116.02 | +21.2% |
| P2 | 91.28 | 102.45 | +12.2% | 102.87 | +12.7% | 113.03 | +23.8% |
| P3 | 96.24 | 106.03 | +10.2% | 106.26 | +10.4% | 119.27 | +23.9% |
| P4 | 102.46 | 107.46 | +4.9% | 107.01 | +4.4% | 125.20 | +22.2% |

G9 基线在 2026-12-19 的 JSON 回读为 r.Shadow.Virtual.Enable=0。因此同口径对照应看 B 趟（VSM=0）；A/C 在更重的 VSM=1 下仍全面高于 G9，属于保守比较。

#### 4.2 与 G9 基线（1440p，仅报告）

| 机位 | G9（VSM=0） | A（VSM=1） | ΔA | C（VSM=1） | ΔC | B（VSM=0） | ΔB |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P1 | 63.80 | 70.72 | +10.8% | 71.40 | +11.9% | 80.33 | +25.9% |
| P2 | 60.74 | 70.47 | +16.0% | 70.46 | +16.0% | 76.37 | +25.7% |
| P3 | 65.21 | 75.12 | +15.2% | 73.14 | +12.2% | 81.21 | +24.5% |
| P4 | 68.33 | 74.62 | +9.2% | 74.13 | +8.5% | 83.77 | +22.6% |

#### 4.3 VSM 开关同版对照（A/C 均值 vs B）

1080p：

| 机位 | VSM=1 中位 fps（A/C 均值） | VSM=0 中位 fps（B） | ΔB | 中位帧时间 A / C / B（ms） |
| --- | --- | --- | --- | --- |
| P1 | 102.20 | 116.02 | +13.5% | 9.90 / 9.67 / 8.62 |
| P2 | 102.66 | 113.03 | +10.1% | 9.76 / 9.72 / 8.85 |
| P3 | 106.15 | 119.27 | +12.4% | 9.43 / 9.41 / 8.38 |
| P4 | 107.23 | 125.20 | +16.8% | 9.31 / 9.34 / 7.99 |

1440p（仅报告）：

| 机位 | VSM=1 中位 fps（A/C 均值） | VSM=0 中位 fps（B） | ΔB | 中位帧时间 A / C / B（ms） |
| --- | --- | --- | --- | --- |
| P1 | 71.06 | 80.33 | +13.0% | 14.14 / 14.01 / 12.45 |
| P2 | 70.47 | 76.37 | +8.4% | 14.19 / 14.19 / 13.09 |
| P3 | 74.13 | 81.21 | +9.6% | 13.31 / 13.67 / 12.31 |
| P4 | 74.38 | 83.77 | +12.6% | 13.40 / 13.49 / 11.94 |

#### 4.4 解读

无回退，且有正向差异。  shipping（VSM=1）比 G9（VSM=0）1080p 高 4.4%–12.7%；同口径 VSM=0 高 21.2%–23.9%；1440p 同口径高 22.6%–25.9%。

增益不能单独归因。  本轮相对 G9 同时变化了内容组织（L_M09_Site 子关卡化）与光照重建（Production 2026-12-25），不是单变量对照；只能确认综合结果为正。

VSM 代价明确。  同版关 VSM 在 1080p 快 10.1%–16.8%，1440p 快 8.4%–13.0%；但 shipping 开 VSM 仍以 1.68 倍门限余量通过，无需为帧率关闭。

与 S09-B-017 不冲突。  B-017 为 PIE 会话内切换 VSM 未见变化，受 PIE 视口、运行时切换后的 PSO 重建与旧构建影响；本轮为 Standalone 独立进程、重启后按趟固定 CVar，口径优先。

决策建议：维持当前 ini 的 VSM=1。  若后续有高刷新率目标，可另行评估 VSM=0 的画质代价；本回执不做画质裁定，也不建议为性能关闭 VSM。

### 五、执行过程与异常

#### 5.1 时间线

| 趟 | 配置 | PID | 开始 | 结束 | 时长 | 组合 | 结果 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | VSM=1 | 11644 | 21:06:18 | 21:09:11 | 2 分 53 秒 | 8/8 | 干净退出 |
| B | VSM=0 | 28916 | 21:09:49 | 21:12:32 | 2 分 43 秒 | 8/8 | 干净退出 |
| C | VSM=1 | 27928 | 21:13:08 | 21:15:53 | 2 分 45 秒 | 8/8 | 干净退出 |

共 24 组合 × 240 帧 = 5,760 帧；0 超时（单组合采样超时上限 45 s，实际约 15.9–16.9 s/组合）；err 为空。

三趟均由 unreal.SystemLibrary.quit_game(...QUIT...) 自行退出，日志均以 LogExit: Exiting. 收尾。

三趟日志：LogStreaming: Error 0 条、Accessed None 0 条、Fatal 0 条。

DDC Maintenance 均发生在退出阶段：A 43.584 s、B 35.646 s、C 37.046 s，均 deleted 0 files，未影响采样。

前台保持：A/B/C 记录 78/75/73 条，其中游戏窗口为前台 75/73/72 条；非游戏仅首条激活前与退出后各 1–2 条，采样期间游戏全程前台。

未使用 kill / taskkill / Stop-Process / pkill；未触碰受保护进程；编辑器 14136 全程未操作。

#### 5.2 判据脚本缺陷登记（如实记录）

A 趟自动门限字段 n_name_S09 统计的是「演员对象名以 S09_ 开头」，游戏世界命中 0，导致 gate_pass=false。这是判据实现错误，不是性能不达标。

B/C 改为 n_L09_actors，但运行时所有演员的 Outer 关卡对象名均为 PersistentLevel（每张 umap 的 ULevel 对象同名），无法按关卡名分桶；n_L09_actors 保持 null，门限按「未取到不判」处理。

最终判定改用可验证证据：流送 LevelStreamingDynamic loaded + visible（三趟 8/8 组合全程成立）、5 个 TargetActor Label 各命中 1 次、演员总数 3,258，叠加 fps / p95 / 视口 / 渲染匹配全部达标，判定通过。

影响范围：仅影响自动判定标志与 A 趟 JSON 的字段完整性，不影响任何逐帧采样值、统计值与哈希后检。

#### 5.3 口径限制

本次为 Development 独立进程（-game），不是打包后的 Shipping 构建；打包线性能需另测。

1440p 通过 SP 133.333 内部超采样实现，视口仍 1920×1080，只作参考报告。

每组合 240 帧、约 1.9–3.4 s，属于短窗口采样，不覆盖长时间运行、热积累或内存增长。

未采集 GPU trace 与分项耗时（BasePass / Shadow / Lumen 等），结论仅到端到端帧级。

单机单次会话；后台负载本轮三趟一致，但无法保证与 2026-12-19 G9 会话完全一致。

G9 与 B-022 的内容状态不同，VSM=0 同口径对比仍包含内容与光照差异，不能作为单变量因果结论。

### 六、磁盘后检与证据文件

#### 6.1 八文件哈希（前后一致）

快照时间：前 2026-12-25 21:06:12，后 2026-12-25 21:16:07。8 个文件 size / mtime / SHA-256 全部一致。

| 文件 | 大小（字节） | mtime | SHA-256（前 16 位） | 状态 |
| --- | --- | --- | --- | --- |
| Content/_MyProject/Maps/夏朝.umap | 16,592,916 | 2026-12-25 19:21:40 | 643a89c70c797074 | SAME |
| Content/_MyProject/Maps/夏朝_BuiltData.uasset | 51,764,245 | 2026-12-25 19:21:41 | 7786b36851731b60 | SAME |
| Content/_MyProject/Maps/L_M09_Site.umap | 341,000 | 2026-12-25 19:21:41 | 4bbce78d56d159f3 | SAME |
| Content/_MyProject/Maps/L_M09_Site_BuiltData.uasset | 948,785 | 2026-12-25 19:21:41 | 942a7a7f8b4d673c | SAME |
| Content/_Test/LuoTest/L_LuoRiver.umap | 24,831 | 2026-12-25 19:21:41 | c3fb23bb339898ae | SAME |
| Content/_Test/LuoTest/L_LuoRiver_BuiltData.uasset | 88,150 | 2026-12-25 19:21:42 | bbe2f2a3cc45646d | SAME |
| Saved/SaveGames/S09_Progress.sav | 2,221 | 2026-12-19 20:39:20 | c70466b89ec5b3be | SAME |
| Config/DefaultEngine.ini | 2,116 | 2026-12-25 15:52:32 | 74b8f638d040ddda | SAME |

#### 6.2 配置与目录变化

Saved/Config：52 → 55，仅新增 3 个 CrashReportClient.ini（三趟启动时刻 21:06:18 / 21:09:49 / 21:13:08 各写入 1 个），无其它变更。

Saved/Crashes：无新增。

Content 树：无 2026-12-25 21:00 之后的修改。

三趟运行日志中 LogSavePackage / Build Lighting / Lightmass / LogCook / SaveGame 均为 0 次。

未生成新的存档，S09_Progress.sav 哈希不变。

#### 6.3 证据文件清单

目录：C:\Users\lenovo\Tianxi\outputs\S09-B-022_perf_work\

| 文件 | 大小（字节） | 说明 |
| --- | --- | --- |
| logs/perf_b022_A.json | 55,565 | A 趟全量数据（逐帧 + 统计 + CVars + 流送 + setup + summary） |
| logs/perf_b022_B.json | 55,827 | B 趟全量数据 |
| logs/perf_b022_C.json | 56,118 | C 趟全量数据 |
| logs/analysis.json | 11,499 | 三趟汇总、vs G9、VSM 效果、机位回读 |
| logs/runA.log | 261,344 | A 趟进程日志 |
| logs/runB.log | 267,253 | B 趟进程日志 |
| logs/runC.log | 261,795 | C 趟进程日志 |
| logs/game_fg_A.log | 2,834 | A 趟前台保持记录 |
| logs/game_fg_B.log | 2,730 | B 趟前台保持记录 |
| logs/game_fg_C.log | 2,662 | C 趟前台保持记录 |
| snap/pre.json | 8,450 | 开测前磁盘快照 |
| snap/post.json | 8,906 | 结束后磁盘快照 |
| _b022_paths.json | 183 | 引擎/工程/地图路径 |
| _b022_perf_A.py | 22,107 | A 趟采样脚本 |
| _b022_perf_B.py | 22,090 | B 趟采样脚本 |
| _b022_perf_C.py | 22,116 | C 趟采样脚本 |
| _b022_launch_game.ps1 | 709 | Standalone 启动脚本 |
| _b022_game_fg.ps1 | 2,011 | 前台保持脚本 |
| _snap.py | 1,706 | 磁盘快照脚本 |

#### 6.4 归档说明

本回执为 S09-B-022 ICC 版的内部性能数据记录，随 ICC 归档留档，不对外交付。

回执不改变既有判定：S09-B-022 仍为内部施工完工（ICC），A5-PIE / A6 / A7 / A10 维持挂起，真人试玩不启动。

所有数值均可由 logs/perf_b022_*.json 与 logs/analysis.json 复算；原始日志与脚本一并保留在上述目录。

【内容由AI大模型生成】