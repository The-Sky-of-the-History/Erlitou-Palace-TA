# B2-10 公开能力矩阵 V1.0.1

[档案索引](../PUBLIC_RELEASE_INDEX.md) · [24 项差异](B2-10_Matrix_Revision_History.md)

| 统计口径 | V1 注册 | V2 调用 | V3 回读 | V4 运行 | F 失败 |
|---|---:|---:|---:|---:|---:|
| V1.0 · R3/R4 冻结 | 241 | 24 | 8 | 3 | 2 |
| V1.0.1 · 独立复核 | 217 | 40 | 16 | 3 | 2 |

独立复核发现 24 项证据差异。原始 R3/R4 未被覆盖，V1.0.1 未替换冻结版。StartPIE 和 CaptureViewport 在两列均保留 F。历史等级不能保证当前版本全面兼容。

V1 仅证明注册，V2 有成功调用，V3 有有效状态回读，V4 有真实运行证据。F 为失败主等级。未见记录不保证从未失败。H 表示高可信，M 表示部分返回截断，R 仅表示注册可信，业务证据仍不足。证据编号按原记录列出，后续回读不计作再次写入。表中仅列标识和项目验收事实，省略接口定义。

## 公开证据对照

| 证据 | 任务 |
|---|---|
| E01 | MCP-03-01 |
| E02 | B2-03A |
| E03 | B2-03B、B2-03B-PRECHECK-FIX1 |
| E04 | B2-03B-AUTH-01、02 |
| E05 | B2-03B |
| E06 | B2-03B-CMD-AUDIT-01 |
| E07 | B2-03B-CMD-AUDIT-05 |
| E08 | B2-03B-CMD-ISOLATED-01 |
| E09 | B2-04 |
| E10 | B2-05 |
| E11 | B2-06 |
| E12 | B2-06 |
| E13 | B2-07 |
| E14 | B2-08 |
| E15 | B2-09 |
| E16 | B2-10-AUDIT-01 |
| E17 | B2-10-EXEC-01A |
| E18 | B2-10-EXEC-01B |
| E19 | B2-10-ISOLATION-01 |
| E20 | B2-10-ISOLATION-02 |
| E21 | B2-10-ISOLATION-03-FINAL |
| E22 | B2-10-ISOLATION-03-FIX3 |
| E23 | B2-10-ISOLATION-03-FIX4（UE MCP 严格只读验收报告） |
| E24 | B2-10-ISOLATION-03-FIX5 |
| E25 | B2-10-ISOLATION-04A |
| E26 | B2-10-ISOLATION-04A-VERIFY |
| E27 | B2-10-ISOLATION-04B |
| E28 | B2-10-ISOLATION-04B-VERIFY-01 |
| E29 | B2-10-ISOLATION-04B-VERIFY-01-FIX1 |
| E30 | B2-10-ISOLATION-04B-VERIFY-01-FIX1-R1 |
| E31 | B2-10-ISOLATION-05 |
| E32 | B2-10-ISOLATION-06 |
| E33 | B2-10-ISOLATION-07 |
| E34 | B2-10-ISOLATION-08 |
| E35 | B2-10-ISOLATION-08-AUTH-01 |
| E36 | B2-10-CLOSE-01-R0 |
| E37 | B2-10-CLOSE-01-R1 |
| E38 | B2-10-CLOSE-01-R2 |
| E39 | B2-10-CLOSE-01-R3 |
| E40 | B2-10-CLOSE-01-R4 |
| E41 | B2-10-MATRIX-RECOVERY-01 |
| E42 | B2-10-MATRIX-RECOVERY-02 |
| E43 | B2-10-MATRIX-RECOVERY-03 |

## 逐项结果

### ToolsetRegistry.AgentSkillToolset

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 1 | `ToolsetRegistry.AgentSkillToolset.UpdateSkill` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 2 | `ToolsetRegistry.AgentSkillToolset.ListSkills` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 3 | `ToolsetRegistry.AgentSkillToolset.GetSkills` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 4 | `ToolsetRegistry.AgentSkillToolset.CreateSkill` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |

### EditorToolset.EditorAppToolset

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 5 | `EditorToolset.EditorAppToolset.WorldPosToScreenCoords` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 6 | `EditorToolset.EditorAppToolset.StopPIE` | V4 | V4 | E33 · E35 · E37 | H | 历史运行时验证 | 真实 PIE 会话中 StopPIE 返回 null，停止后状态为 false。 | 仅验证对应运行会话的停止。 | 未见记录 |
| 7 | `EditorToolset.EditorAppToolset.StartPIE` | F | F | E33 · E35 · E37 | H | 接口失败，PIE 已运行 | 接口报错后，世界创建日志和状态查询仍确认 PIE 运行。 | 不得据报错误判未启动，根因未定。 | 三轮均在预热完成前报告会话结束（KI-01） |
| 8 | `EditorToolset.EditorAppToolset.SetContentBrowserPath` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 9 | `EditorToolset.EditorAppToolset.SetCameraTransform` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 10 | `EditorToolset.EditorAppToolset.SelectAssets` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 11 | `EditorToolset.EditorAppToolset.SelectActors` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 12 | `EditorToolset.EditorAppToolset.SearchCVars` | V1 | V2 | E07 | H | 历史调用成功 | 7 次查询取得控制台变量信息。 | 仅验证查询，不证明可写入。 | 未见记录 |
| 13 | `EditorToolset.EditorAppToolset.ScreenCoordsToWorld` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 14 | `EditorToolset.EditorAppToolset.OpenEditorForAsset` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 15 | `EditorToolset.EditorAppToolset.IsPIERunning` | V4 | V4 | E03 · E33 · E35 · E37 · E38 | H | 历史运行时验证 | 独立状态查询在真实运行前、中、后分别返回 false、true、false。 | 状态查询不能证明启动接口正常返回。 | 未见记录 |
| 16 | `EditorToolset.EditorAppToolset.GetVisibleActors` | V2 | V2 | E24 | H | 历史调用成功 | 返回视锥可见 Actor 139 个。 | 视锥结果不等于场景总数。 | 未见记录 |
| 17 | `EditorToolset.EditorAppToolset.GetSelectedAssets` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 18 | `EditorToolset.EditorAppToolset.GetSelectedActors` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 19 | `EditorToolset.EditorAppToolset.GetOpenAssets` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 20 | `EditorToolset.EditorAppToolset.GetContentBrowserPath` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 21 | `EditorToolset.EditorAppToolset.GetCameraTransform` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 22 | `EditorToolset.EditorAppToolset.FocusOnActors` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 23 | `EditorToolset.EditorAppToolset.CaptureViewport` | F | F | E33 · E37 | H | 接口失败 | 最小参数调用未生成视口截图。 | Schema 标为可选，完整参数组合未验证。 | 缺少 captureTransform 默认值，参数绑定失败（KI-08） |
| 24 | `EditorToolset.EditorAppToolset.CaptureEditorImage` | V2 | V2 | E33 · E35 · E37 | H | 部分可用 | 07 和 08-AUTH 取得真实编辑器截图。 | 跨会话不稳定，窗口或权限根因未定。 | R1 未能捕获编辑器窗口（KI-09） |
| 25 | `EditorToolset.EditorAppToolset.CaptureAssetImage` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |

### EditorToolset.LogsToolset

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 26 | `EditorToolset.LogsToolset.SetVerbosity` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 27 | `EditorToolset.LogsToolset.GetVerbosity` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 28 | `EditorToolset.LogsToolset.GetLogEntries` | V4 | V4 | E03 · E33 · E34 · E35 · E37 · E38 | H | 历史运行时验证 | R1 读取到新增 3 条按钮 PASS 日志，新增焦点错误 0 条。 | 不能分辨鼠标、Enter 与 Space 来源，也不能还原 Tab 轨迹。 | 曾有传输错误，未归为业务失败。 |
| 29 | `EditorToolset.LogsToolset.GetLogCategories` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |

### UMGToolSet.UMGToolSet

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 30 | `UMGToolSet.UMGToolSet.WrapWidgets` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 31 | `UMGToolSet.UMGToolSet.ToggleWidgetAsVariable` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 32 | `UMGToolSet.UMGToolSet.SetNamedSlotContent` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 33 | `UMGToolSet.UMGToolSet.ReplaceWidgetWithTemplate` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 34 | `UMGToolSet.UMGToolSet.ReplaceWidgetWithNamedSlot` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 35 | `UMGToolSet.UMGToolSet.ReplaceWidgetWithChild` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 36 | `UMGToolSet.UMGToolSet.RenameWidget` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 37 | `UMGToolSet.UMGToolSet.RemoveWidget` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 38 | `UMGToolSet.UMGToolSet.RemoveUIComponent` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 39 | `UMGToolSet.UMGToolSet.MoveWidget` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 40 | `UMGToolSet.UMGToolSet.MoveUIComponent` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 41 | `UMGToolSet.UMGToolSet.ListWidgetClasses` | V2 | V2 | E14 | H | 历史调用成功 | 3 次查询发现控件类型。 | 仅验证所查类型。 | 未见记录 |
| 42 | `UMGToolSet.UMGToolSet.ListWidgetBlueprints` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 43 | `UMGToolSet.UMGToolSet.GetWidgetTreeDepth` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 44 | `UMGToolSet.UMGToolSet.GetWidgets` | V2 | V2 | E14 · E15 · E30 · E31 · E36 · E38 | H | 历史调用成功 | 控件树返回 3 个控件，重启后与 R0 一致。 | 不证明像素布局一致。 | 未见记录 |
| 45 | `UMGToolSet.UMGToolSet.GetWidgetDescription` | V2 | V2 | E14 · E15 · E30 · E31 | H | 历史调用成功 | 实际读取控件描述、层级和布局属性。 | 限测试树，未覆盖全部深度参数。 | 未见记录 |
| 46 | `UMGToolSet.UMGToolSet.GetWidgetClassInfo` | V2 | V2 | E14 | H | 历史调用成功 | 3 次查询核对控件类信息。 | 限已查询的类。 | 未见记录 |
| 47 | `UMGToolSet.UMGToolSet.GetNamedSlots` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 48 | `UMGToolSet.UMGToolSet.CreateWidgetBlueprint` | V3 | V3 | E14 | H | 历史状态回读 | 创建 Widget Blueprint 后核验存在性、类和初始树。 | 限已测试父类和结构。 | 未见记录 |
| 49 | `UMGToolSet.UMGToolSet.CompileWidgetBlueprint` | V3 | V3 | E14 · E15 · E31 · E35 | H | 历史状态回读 | 编译返回 true，核查日志及编译后结构。 | 限当前 Widget，不代表全部控件可编译。 | 未见记录 |
| 50 | `UMGToolSet.UMGToolSet.BindToEventProperty` | V1 | V3 | E14 | H | 历史状态回读 | OnClicked 绑定返回 true，随后读取新增事件节点和引脚结构。 | 未用其他 Widget 的点击日志升级为 V4。 | 未见记录 |
| 51 | `UMGToolSet.UMGToolSet.AddWidget` | V3 | V3 | E14 · E15 | H | 历史状态回读 | 添加面板、文本和按钮后回读控件树及槽位。 | 未覆盖其他控件类。 | 未见记录 |
| 52 | `UMGToolSet.UMGToolSet.AddUIComponent` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |

### editor_toolset.toolsets.actor.ActorTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 53 | `editor_toolset.toolsets.actor.ActorTools.remove_component` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 54 | `editor_toolset.toolsets.actor.ActorTools.add_component` | V1 | V3 | E11 · E12 | H | 历史状态回读 | 新增 测试组件，回读组件列表并核验保存后结构。 | 限 SceneComponent，不代表可修改根组件。 | 未见记录 |
| 55 | `editor_toolset.toolsets.actor.ActorTools.get_components` | V2 | V2 | E10 · E12 · E26 · E32 | H | 历史调用成功 | 取得默认、测试和场景组件列表。 | 限查询，不推断增删。 | 未见记录 |
| 56 | `editor_toolset.toolsets.actor.ActorTools.get_actor_bounds` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 57 | `editor_toolset.toolsets.actor.ActorTools.set_parent_component` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 58 | `editor_toolset.toolsets.actor.ActorTools.get_parent_component` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 59 | `editor_toolset.toolsets.actor.ActorTools.get_component_actor` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 60 | `editor_toolset.toolsets.actor.ActorTools.get_root_component` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 61 | `editor_toolset.toolsets.actor.ActorTools.look_at` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 62 | `editor_toolset.toolsets.actor.ActorTools.set_actor_transform` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。部署时设置变换不能证明调用本工具。 | 未见记录 |
| 63 | `editor_toolset.toolsets.actor.ActorTools.get_actor_transform` | V2 | V2 | E32 | H | 历史调用成功 | 返回 Host 位置与旋转为零、缩放为 1。 | 未验证独立写入变换。 | 未见记录 |
| 64 | `editor_toolset.toolsets.actor.ActorTools.remove_tag` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 65 | `editor_toolset.toolsets.actor.ActorTools.add_tag` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 66 | `editor_toolset.toolsets.actor.ActorTools.has_tag` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 67 | `editor_toolset.toolsets.actor.ActorTools.get_tags` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 68 | `editor_toolset.toolsets.actor.ActorTools.set_label` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 69 | `editor_toolset.toolsets.actor.ActorTools.get_label` | V1 | V2 | E32 | H | 历史调用成功 | 实际返回 测试 Host 标签。 | 仅证明标签查询。 | 未见记录 |

### editor_toolset.toolsets.asset.AssetTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 70 | `editor_toolset.toolsets.asset.AssetTools.write_file` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 71 | `editor_toolset.toolsets.asset.AssetTools.read_file` | V1 | V2 | E06 | H | 历史调用成功 | 成功读取获支持的文本源码。 | 不证明可读取任意格式或目录。 | .ini 被拒绝，扩展名不受支持 |
| 72 | `editor_toolset.toolsets.asset.AssetTools.get_plugin_content_paths` | V1 | V2 | E06 | H | 历史调用成功 | 返回插件虚拟内容根目录数组。 | 不证明任意磁盘路径可读。 | 未见记录 |
| 73 | `editor_toolset.toolsets.asset.AssetTools.get_dependencies` | V2 | V2 | E08 · E16 · E17 · E24 · E26 · E30 · E32 | H | 历史调用成功 | 取得空材质依赖列表、Host 对 Widget 及地图对 Host 的依赖。 | 临时地图结果受限，不能保证全部依赖类型。 | 目标资产不存在，临时地图 NoneType 不可迭代 |
| 74 | `editor_toolset.toolsets.asset.AssetTools.get_referencers` | V1 | V2 | E19 · E20 · E26 · E30 | H | 历史调用成功 | 三资产反向引用查询中，Widget 返回 Host 引用。 | 限注册表返回范围。 | 未见记录 |
| 75 | `editor_toolset.toolsets.asset.AssetTools.is_checked_out` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 76 | `editor_toolset.toolsets.asset.AssetTools.can_edit_asset` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 77 | `editor_toolset.toolsets.asset.AssetTools.is_dirty` | V2 | V2 | E05 · E15 · E32 · E36 · E37 · E38 | H | 历史调用成功 | 取得多项资产保存前后及重启后的 Dirty 状态。 | true 也可能与资产未落盘有关。 | 未见记录 |
| 78 | `editor_toolset.toolsets.asset.AssetTools.save_assets` | V3 | V3 | E05 · E10 · E15 · E32 · E35 | H | 历史状态回读 | 单资产定向保存返回 true，复核 Dirty 和结构。06 明确仅保存测试地图。 | 仅定向保存。01A 地图路径异常不能直接归因于此接口。 | 01A 模态窗口超时与路径偏差，归因未定（KI-11） |
| 79 | `editor_toolset.toolsets.asset.AssetTools.load_asset` | V1 | V2 | E05 | H | 历史调用成功 | 实际加载并返回正确对象引用。 | 未证明独立磁盘强制重载。 | 未见记录 |
| 80 | `editor_toolset.toolsets.asset.AssetTools.update_metadata_tags` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 81 | `editor_toolset.toolsets.asset.AssetTools.get_metadata_tags` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 82 | `editor_toolset.toolsets.asset.AssetTools.get_asset_class` | V2 | V2 | E05 · E10 · E30 · E36 · E38 | H | 历史调用成功 | 返回材质、蓝图生成类、Widget 及 World 类型。 | 仅限已查询对象。 | 未见记录 |
| 83 | `editor_toolset.toolsets.asset.AssetTools.get_asset_tags` | V1 | V2 | E18 | M | 历史调用成功 | Host 和 Widget 标签查询完成，输出仅保留筛选结果。 | 完整标签字典及特定字段有效性未核实。 | 未见记录 |
| 84 | `editor_toolset.toolsets.asset.AssetTools.find_assets` | V2 | V2 | E03 · E05 · E15 · E27 · E32 | H | 历史调用成功 | 返回目录、目标资产及地图搜索结果。 | 不证明所有查询条件组合。 | 未见记录 |
| 85 | `editor_toolset.toolsets.asset.AssetTools.delete` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 86 | `editor_toolset.toolsets.asset.AssetTools.move` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。原生迁移不能证明本接口成功。 | 未见记录 |
| 87 | `editor_toolset.toolsets.asset.AssetTools.duplicate` | V3 | V3 | E17 | H | 历史状态回读 | 副本创建返回 true，随后回读副本控件树、类及路径。 | 限该 Widget 副本。 | 未见记录 |
| 88 | `editor_toolset.toolsets.asset.AssetTools.exists` | V2 | V2 | E03 · E05 · E30 · E36 · E38 | H | 历史调用成功 | 创建前后及重启后取得存在性结果。 | 不代表资产结构完整。 | 未见记录 |
| 89 | `editor_toolset.toolsets.asset.AssetTools.list_folders` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 90 | `editor_toolset.toolsets.asset.AssetTools.create_folder` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |

### editor_toolset.toolsets.blueprint.BlueprintTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 91 | `editor_toolset.toolsets.blueprint.BlueprintTools.read_graph_dsl` | V2 | V2 | E36 | H | 返回成功，导出未验证 | R0 接口成功返回空字符串，未取得有效图逻辑。 | 有效 DSL 导出 NOT VERIFIED，不能据空串判定空图。 | KI-10 有效图返回空串，非调用报错 |
| 92 | `editor_toolset.toolsets.blueprint.BlueprintTools.write_graph_dsl` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 93 | `editor_toolset.toolsets.blueprint.BlueprintTools.get_graph_dsl_docs` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 94 | `editor_toolset.toolsets.blueprint.BlueprintTools.list_event_dispatchers` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 95 | `editor_toolset.toolsets.blueprint.BlueprintTools.add_event_dispatcher` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 96 | `editor_toolset.toolsets.blueprint.BlueprintTools.remove_variable` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 97 | `editor_toolset.toolsets.blueprint.BlueprintTools.set_variable_category` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 98 | `editor_toolset.toolsets.blueprint.BlueprintTools.get_variable_category` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 99 | `editor_toolset.toolsets.blueprint.BlueprintTools.set_variable_replication` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 100 | `editor_toolset.toolsets.blueprint.BlueprintTools.get_variable_replication` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 101 | `editor_toolset.toolsets.blueprint.BlueprintTools.set_variable_instance_editable` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 102 | `editor_toolset.toolsets.blueprint.BlueprintTools.list_variables` | V1 | V2 | E17 · E30 · E31 · E34 | H | 历史调用成功 | 先返回空数组，后续返回 RuntimeWidget 变量列表。 | 仅确认变量查询。 | 未见记录 |
| 103 | `editor_toolset.toolsets.blueprint.BlueprintTools.add_object_variable` | V1 | V3 | E17 | H | 历史状态回读 | 创建 RuntimeWidget 后查到 Getter、Setter，并回读 Setter 类型。 | 迁移复核为佐证，不重复计次。 | 未见记录 |
| 104 | `editor_toolset.toolsets.blueprint.BlueprintTools.add_struct_variable` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 105 | `editor_toolset.toolsets.blueprint.BlueprintTools.add_variable` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。对象变量调用不能证明普通变量接口。 | 未见记录 |
| 106 | `editor_toolset.toolsets.blueprint.BlueprintTools.set_parent` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 107 | `editor_toolset.toolsets.blueprint.BlueprintTools.get_parent` | V2 | V2 | E10 · E17 · E30 · E38 | H | 历史调用成功 | 取得 Actor 和 UserWidget 父类引用。 | 不证明可重设父类。 | 未见记录 |
| 108 | `editor_toolset.toolsets.blueprint.BlueprintTools.get_pin_value` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 109 | `editor_toolset.toolsets.blueprint.BlueprintTools.set_pin_value` | V1 | V3 | E13 · E17 | H | 历史状态回读 | 写入打印参数和 Widget Class 后回读引脚实际值。 | 限已测试的默认值类型。 | 曾有编排程序类型错误，未归因于 UE 工具 |
| 110 | `editor_toolset.toolsets.blueprint.BlueprintTools.break_pins` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 111 | `editor_toolset.toolsets.blueprint.BlueprintTools.connect_pins` | V1 | V3 | E13 · E17 | H | 历史状态回读 | 执行引脚及数据引脚连接后双向回读。Host 输入输出两侧均为 11 条。 | 限已验证的引脚组合。 | 未见记录 |
| 112 | `editor_toolset.toolsets.blueprint.BlueprintTools.arrange_nodes` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 113 | `editor_toolset.toolsets.blueprint.BlueprintTools.set_node_position` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 114 | `editor_toolset.toolsets.blueprint.BlueprintTools.retarget_node_class` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 115 | `editor_toolset.toolsets.blueprint.BlueprintTools.remove_node_pin` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 116 | `editor_toolset.toolsets.blueprint.BlueprintTools.add_node_pin` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 117 | `editor_toolset.toolsets.blueprint.BlueprintTools.delete_node` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 118 | `editor_toolset.toolsets.blueprint.BlueprintTools.create_node` | V1 | V3 | E13 · E17 | H | 历史状态回读 | 创建事件、打印及 Host 节点，回读对象引用、类型和引脚结构。 | 节点类型需匹配环境。 | 未见记录 |
| 119 | `editor_toolset.toolsets.blueprint.BlueprintTools.add_component_bound_event` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 120 | `editor_toolset.toolsets.blueprint.BlueprintTools.list_component_events` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 121 | `editor_toolset.toolsets.blueprint.BlueprintTools.find_node_categories` | V1 | V2 | E13 | H | 历史调用成功 | 两次查询获得中文节点分类。 | 分类名称受本地化影响。 | 未见记录 |
| 122 | `editor_toolset.toolsets.blueprint.BlueprintTools.get_node_type_pins` | V1 | V2 | E13 · E17 | H | 历史调用成功 | 取得节点输入输出引脚类型及默认值。 | 历史报告提示可能产生临时图变更，不视为无副作用查询。 | 未见记录 |
| 123 | `editor_toolset.toolsets.blueprint.BlueprintTools.find_node_types` | V1 | V2 | E13 · E17 | H | 历史调用成功 | 取得可创建的节点类型列表。 | 类型标识可能受本地化影响。 | 未见记录 |
| 124 | `editor_toolset.toolsets.blueprint.BlueprintTools.get_connected_subgraph` | V1 | V2 | E13 | H | 历史调用成功 | 连通子图实际返回两个节点。 | 仅验证测试子图。 | 未见记录 |
| 125 | `editor_toolset.toolsets.blueprint.BlueprintTools.find_nodes` | V2 | V2 | E13 · E15 · E36 · E38 | H | 历史调用成功 | 查询返回 Host 9 个、Widget 5 个节点。 | 限节点检索。 | 未见记录 |
| 126 | `editor_toolset.toolsets.blueprint.BlueprintTools.list_compatible_event_functions` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 127 | `editor_toolset.toolsets.blueprint.BlueprintTools.set_create_event_function` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 128 | `editor_toolset.toolsets.blueprint.BlueprintTools.get_create_event_function` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 129 | `editor_toolset.toolsets.blueprint.BlueprintTools.get_node_infos` | V2 | V2 | E13 · E15 · E36 · E38 | H | 历史调用成功 | 返回类型、引脚、默认值和连接信息。 | 未验证全部节点类。 | 未见记录 |
| 130 | `editor_toolset.toolsets.blueprint.BlueprintTools.add_object_function_param` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 131 | `editor_toolset.toolsets.blueprint.BlueprintTools.add_struct_function_param` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 132 | `editor_toolset.toolsets.blueprint.BlueprintTools.remove_function_param` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 133 | `editor_toolset.toolsets.blueprint.BlueprintTools.add_function_param` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 134 | `editor_toolset.toolsets.blueprint.BlueprintTools.remove_function_graph` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 135 | `editor_toolset.toolsets.blueprint.BlueprintTools.add_event` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。不能由已有事件节点推断调用。 | 未见记录 |
| 136 | `editor_toolset.toolsets.blueprint.BlueprintTools.add_function_graph` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 137 | `editor_toolset.toolsets.blueprint.BlueprintTools.list_events` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 138 | `editor_toolset.toolsets.blueprint.BlueprintTools.list_functions` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 139 | `editor_toolset.toolsets.blueprint.BlueprintTools.get_graph` | V2 | V2 | E13 · E17 · E36 · E38 | H | 历史调用成功 | 获得 EventGraph 对象引用。 | 不证明图内容可以导出。 | 未见记录 |
| 140 | `editor_toolset.toolsets.blueprint.BlueprintTools.list_graphs` | V1 | V2 | E10 · E13 · E17 · E18 | H | 历史调用成功 | 返回 UserConstructionScript 和 EventGraph。 | 限已测试蓝图。 | 未见记录 |
| 141 | `editor_toolset.toolsets.blueprint.BlueprintTools.get_default_object` | V2 | V2 | E10 · E32 · E36 · E38 | H | 历史调用成功 | 取得类默认对象引用，重启后重新读取。 | 仅确认引用查询。 | 未见记录 |
| 142 | `editor_toolset.toolsets.blueprint.BlueprintTools.compile_blueprint` | V3 | V3 | E10 · E13 · E17 · E31 | H | 历史状态回读 | 普通编译无异常完成，核查日志及编译后结构、连接。 | 无返回值不等于失败，限已验证蓝图。 | 未见记录 |
| 143 | `editor_toolset.toolsets.blueprint.BlueprintTools.create` | V1 | V3 | E10 · E11 · E13 · E17 | H | 历史状态回读 | 创建 Blueprint 后核验类型、父类、默认图表和节点。 | 限已验证的父类及资产类型。 | 未见记录 |

### editor_toolset.toolsets.curve_table.CurveTableTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 144 | `editor_toolset.toolsets.curve_table.CurveTableTools.get_keys` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 145 | `editor_toolset.toolsets.curve_table.CurveTableTools.set_keys` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 146 | `editor_toolset.toolsets.curve_table.CurveTableTools.add_key` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 147 | `editor_toolset.toolsets.curve_table.CurveTableTools.rename_row` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 148 | `editor_toolset.toolsets.curve_table.CurveTableTools.remove_row` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 149 | `editor_toolset.toolsets.curve_table.CurveTableTools.add_row` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 150 | `editor_toolset.toolsets.curve_table.CurveTableTools.list_rows` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 151 | `editor_toolset.toolsets.curve_table.CurveTableTools.create` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 152 | `editor_toolset.toolsets.curve_table.CurveTableTools.import_file` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |

### editor_toolset.toolsets.data_asset.DataAssetTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 153 | `editor_toolset.toolsets.data_asset.DataAssetTools.create` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |

### editor_toolset.toolsets.data_table.DataTableTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 154 | `editor_toolset.toolsets.data_table.DataTableTools.set_rows` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 155 | `editor_toolset.toolsets.data_table.DataTableTools.get_rows` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 156 | `editor_toolset.toolsets.data_table.DataTableTools.rename_rows` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 157 | `editor_toolset.toolsets.data_table.DataTableTools.remove_rows` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 158 | `editor_toolset.toolsets.data_table.DataTableTools.add_rows` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 159 | `editor_toolset.toolsets.data_table.DataTableTools.list_rows` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 160 | `editor_toolset.toolsets.data_table.DataTableTools.get_schema` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 161 | `editor_toolset.toolsets.data_table.DataTableTools.create` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 162 | `editor_toolset.toolsets.data_table.DataTableTools.import_file` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 163 | `editor_toolset.toolsets.data_table.DataTableTools.search_row_structs` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |

### editor_toolset.toolsets.material.MaterialTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 164 | `editor_toolset.toolsets.material.MaterialTools.get_referencing_materials` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 165 | `editor_toolset.toolsets.material.MaterialTools.recompile` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。空材质创建不能证明独立重编译。 | 未见记录 |
| 166 | `editor_toolset.toolsets.material.MaterialTools.delete_unused_expressions` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 167 | `editor_toolset.toolsets.material.MaterialTools.disconnect_from_output` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 168 | `editor_toolset.toolsets.material.MaterialTools.connect_to_output` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 169 | `editor_toolset.toolsets.material.MaterialTools.get_property_input` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 170 | `editor_toolset.toolsets.material.MaterialTools.get_expression_inputs` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 171 | `editor_toolset.toolsets.material.MaterialTools.disconnect_expressions` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 172 | `editor_toolset.toolsets.material.MaterialTools.connect_expressions` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 173 | `editor_toolset.toolsets.material.MaterialTools.get_expression_output_names` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 174 | `editor_toolset.toolsets.material.MaterialTools.get_expression_input_names` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 175 | `editor_toolset.toolsets.material.MaterialTools.delete_parameter_group` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 176 | `editor_toolset.toolsets.material.MaterialTools.rename_parameter_group` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 177 | `editor_toolset.toolsets.material.MaterialTools.list_parameter_groups` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 178 | `editor_toolset.toolsets.material.MaterialTools.layout_expressions` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 179 | `editor_toolset.toolsets.material.MaterialTools.get_expressions` | V1 | V2 | E05 | H | 历史调用成功 | 空材质表达式查询返回空数组。 | 未验证复杂材质图。 | 未见记录 |
| 180 | `editor_toolset.toolsets.material.MaterialTools.delete_expression` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 181 | `editor_toolset.toolsets.material.MaterialTools.add_expression` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 182 | `editor_toolset.toolsets.material.MaterialTools.list_expression_classes` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 183 | `editor_toolset.toolsets.material.MaterialTools.create_parameter_collection` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 184 | `editor_toolset.toolsets.material.MaterialTools.create_function` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 185 | `editor_toolset.toolsets.material.MaterialTools.create_material` | V1 | V3 | E05 | H | 历史状态回读 | 创建 测试材质 后核验类型、存在性及空表达式结构。 | 未完成独立磁盘重载验证。 | 未见记录 |

### editor_toolset.toolsets.material_instance.MaterialInstanceTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 186 | `editor_toolset.toolsets.material_instance.MaterialInstanceTools.set_parameter_override` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 187 | `editor_toolset.toolsets.material_instance.MaterialInstanceTools.clear_parameters` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 188 | `editor_toolset.toolsets.material_instance.MaterialInstanceTools.set_parent` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 189 | `editor_toolset.toolsets.material_instance.MaterialInstanceTools.set_static_switch_parameter` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 190 | `editor_toolset.toolsets.material_instance.MaterialInstanceTools.get_static_switch_parameter` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 191 | `editor_toolset.toolsets.material_instance.MaterialInstanceTools.set_texture_parameter` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 192 | `editor_toolset.toolsets.material_instance.MaterialInstanceTools.get_texture_parameter` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 193 | `editor_toolset.toolsets.material_instance.MaterialInstanceTools.set_vector_parameter` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 194 | `editor_toolset.toolsets.material_instance.MaterialInstanceTools.get_vector_parameter` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 195 | `editor_toolset.toolsets.material_instance.MaterialInstanceTools.set_scalar_parameter` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 196 | `editor_toolset.toolsets.material_instance.MaterialInstanceTools.get_scalar_parameter` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 197 | `editor_toolset.toolsets.material_instance.MaterialInstanceTools.list_parameters` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 198 | `editor_toolset.toolsets.material_instance.MaterialInstanceTools.create` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |

### editor_toolset.toolsets.object.ObjectTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 199 | `editor_toolset.toolsets.object.ObjectTools.reset_properties` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 200 | `editor_toolset.toolsets.object.ObjectTools.set_properties` | V3 | V3 | E12 · E15 · E35 | H | 历史状态回读 | 组件布尔值、中文布局及焦点属性写入后回读，R2 仍为 true。 | R2 仅佐证持久性，不计再次写入。 | 未见记录 |
| 201 | `editor_toolset.toolsets.object.ObjectTools.get_properties` | V2 | V2 | E11 · E15 · E34 · E36 · E38 | H | 历史调用成功 | 返回组件、控件和 CDO 属性。 | 仅限对应属性。 | 未见记录 |
| 202 | `editor_toolset.toolsets.object.ObjectTools.list_properties` | V2 | V2 | E11 · E15 · E34 · E36 | H | 历史调用成功 | 取得实际属性名和描述。 | 属性名依赖类与实例。 | 未见记录 |
| 203 | `editor_toolset.toolsets.object.ObjectTools.get_class` | V2 | V2 | E11 · E15 · E24 · E26 · E32 | H | 历史调用成功 | 取得组件、控件和场景 Actor 类。 | 仅验证所查实例。 | 未见记录 |
| 204 | `editor_toolset.toolsets.object.ObjectTools.search_subclasses` | V1 | V2 | E18 | H | 历史调用成功 | 实际返回 GameInstanceSubsystem 等子类查询结果。 | 未覆盖所有类层级。 | 未见记录 |

### editor_toolset.toolsets.primitive.PrimitiveTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 205 | `editor_toolset.toolsets.primitive.PrimitiveTools.add_cone` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 206 | `editor_toolset.toolsets.primitive.PrimitiveTools.add_cylinder` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 207 | `editor_toolset.toolsets.primitive.PrimitiveTools.add_sphere` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 208 | `editor_toolset.toolsets.primitive.PrimitiveTools.add_cube` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |

### editor_toolset.toolsets.scene.SceneTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 209 | `editor_toolset.toolsets.scene.SceneTools.save_actor` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 210 | `editor_toolset.toolsets.scene.SceneTools.is_checked_out` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 211 | `editor_toolset.toolsets.scene.SceneTools.can_edit` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 212 | `editor_toolset.toolsets.scene.SceneTools.commit_level_instance` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 213 | `editor_toolset.toolsets.scene.SceneTools.edit_level_instance` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 214 | `editor_toolset.toolsets.scene.SceneTools.create_level_instance` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 215 | `editor_toolset.toolsets.scene.SceneTools.merge_actors` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 216 | `editor_toolset.toolsets.scene.SceneTools.trace_world` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 217 | `editor_toolset.toolsets.scene.SceneTools.delete_folder` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 218 | `editor_toolset.toolsets.scene.SceneTools.rename_folder` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 219 | `editor_toolset.toolsets.scene.SceneTools.set_actor_folder` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 220 | `editor_toolset.toolsets.scene.SceneTools.get_actors_in_folder` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 221 | `editor_toolset.toolsets.scene.SceneTools.get_folders` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 222 | `editor_toolset.toolsets.scene.SceneTools.remove_from_scene` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 223 | `editor_toolset.toolsets.scene.SceneTools.add_to_scene_from_asset` | V3 | V3 | E17 · E32 | H | 历史状态回读 | 部署 Host 后核验实例路径、变换、标签和类，R2 佐证唯一实例持久存在。 | 限单实例，01A 保存路径异常另记。 | 未见记录 |
| 224 | `editor_toolset.toolsets.scene.SceneTools.add_to_scene_from_class` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 225 | `editor_toolset.toolsets.scene.SceneTools.find_actors` | V2 | V2 | E17 · E18 · E24 · E36 · E37 · E38 | H | 历史调用成功 | 返回场景对象列表及唯一 Host 实例。 | 不证明全场景完整覆盖。 | 未见记录 |
| 226 | `editor_toolset.toolsets.scene.SceneTools.get_collision_channels` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 227 | `editor_toolset.toolsets.scene.SceneTools.get_current_level` | V2 | V2 | E16 · E24 · E36 · E38 | H | 历史调用成功 | 返回当前地图路径，独立重启后复核。 | 不证明通过 load_level 切换。 | 未见记录 |
| 228 | `editor_toolset.toolsets.scene.SceneTools.load_level` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。04A-VERIFY 明确未调用，R2 重启时已在目标地图。 | 未见记录 |

### editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 229 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.rename_socket` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 230 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.remove_socket` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 231 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.set_socket_transform` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 232 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_socket_transform` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 233 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_socket_bone` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 234 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_socket_names` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 235 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.add_socket` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 236 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_morph_target_names` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 237 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.assign_physics_asset` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 238 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_physics_asset` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 239 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.set_material` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 240 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_material` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 241 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_material_slots` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 242 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_bone_children` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 243 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_bone_parent` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 244 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_bone_names` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 245 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_skeleton` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 246 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_bounds` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 247 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_section_count` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 248 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_vertex_count` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 249 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.get_lod_count` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 250 | `editor_toolset.toolsets.skeletal_mesh.SkeletalMeshTools.import_file` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |

### editor_toolset.toolsets.static_mesh.StaticMeshTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 251 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.set_nanite_enabled` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 252 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.is_nanite_enabled` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 253 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.remove_collisions` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 254 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.generate_convex_collisions` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 255 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.remove_lods` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 256 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.generate_lods` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 257 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.set_lod_thresholds` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 258 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.get_lod_thresholds` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 259 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.set_material` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 260 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.get_material` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 261 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.get_material_slots` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 262 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.get_bounds` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 263 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.get_vertex_count` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 264 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.get_triangle_count` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 265 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.get_lod_count` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 266 | `editor_toolset.toolsets.static_mesh.StaticMeshTools.import_file` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |

### editor_toolset.toolsets.string_table.StringTableTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 267 | `editor_toolset.toolsets.string_table.StringTableTools.remove_entry` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 268 | `editor_toolset.toolsets.string_table.StringTableTools.set_entry` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 269 | `editor_toolset.toolsets.string_table.StringTableTools.get_entry` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 270 | `editor_toolset.toolsets.string_table.StringTableTools.list_keys` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 271 | `editor_toolset.toolsets.string_table.StringTableTools.get_namespace` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 272 | `editor_toolset.toolsets.string_table.StringTableTools.get_table_id` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 273 | `editor_toolset.toolsets.string_table.StringTableTools.create` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 274 | `editor_toolset.toolsets.string_table.StringTableTools.import_file` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |

### editor_toolset.toolsets.programmatic.ProgrammaticToolset

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 275 | `editor_toolset.toolsets.programmatic.ProgrammaticToolset.execute_tool_script` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。E02 仅查询环境，执行次数为 0。 | 未见记录 |
| 276 | `editor_toolset.toolsets.programmatic.ProgrammaticToolset.get_execution_environment` | V1 | V2 | E02 | H | 历史调用成功 | 执行环境查询一次并取得返回。 | execute_tool_script 调用次数为 0，脚本能力未验证。 | 未见记录 |

### editor_toolset.toolsets.texture.TextureTools

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 可信度 | 状态 | 验证事实 | 限制 | 异常史 |
|---:|---|---|---|---|---|---|---|---|---|
| 277 | `editor_toolset.toolsets.texture.TextureTools.get_size` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
| 278 | `editor_toolset.toolsets.texture.TextureTools.import_file` | V1 | V1 | E23 · E42 | R | NOT VERIFIED | 仅核实注册及输入 Schema。 | 业务调用、状态回读、运行时行为均未验证。 | 未见记录 |
