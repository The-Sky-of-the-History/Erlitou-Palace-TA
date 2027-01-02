# B2-10-MATRIX-RECOVERY-03 · 独立复核差异

仅列出两列不同的项目。16 项由 V1 复核为 V2，8 项由 V1 复核为 V3，其余 254 项一致。证据号和限制见[双列矩阵](B2-10_Automation_Capability_Matrix_V1.0.1.md)。原冻结等级保持不变。

| ID | 完整注册名 | 冻结 | 复核 | 证据 | 依据 |
|---:|---|---|---|---|---|
| 12 | `EditorToolset.EditorAppToolset.SearchCVars` | V1 | V2 | E07 | 7 次查询取得控制台变量信息。 |
| 50 | `UMGToolSet.UMGToolSet.BindToEventProperty` | V1 | V3 | E14 | OnClicked 绑定返回 true，随后读取新增事件节点和引脚结构。 |
| 54 | `editor_toolset.toolsets.actor.ActorTools.add_component` | V1 | V3 | E11 · E12 | 新增 测试组件，回读组件列表并核验保存后结构。 |
| 69 | `editor_toolset.toolsets.actor.ActorTools.get_label` | V1 | V2 | E32 | 实际返回 测试 Host 标签。 |
| 71 | `editor_toolset.toolsets.asset.AssetTools.read_file` | V1 | V2 | E06 | 成功读取获支持的文本源码。 |
| 72 | `editor_toolset.toolsets.asset.AssetTools.get_plugin_content_paths` | V1 | V2 | E06 | 返回插件虚拟内容根目录数组。 |
| 74 | `editor_toolset.toolsets.asset.AssetTools.get_referencers` | V1 | V2 | E19 · E20 · E26 · E30 | 三资产反向引用查询中，Widget 返回 Host 引用。 |
| 79 | `editor_toolset.toolsets.asset.AssetTools.load_asset` | V1 | V2 | E05 | 实际加载并返回正确对象引用。 |
| 83 | `editor_toolset.toolsets.asset.AssetTools.get_asset_tags` | V1 | V2 | E18 | Host 和 Widget 标签查询完成，输出仅保留筛选结果。 |
| 102 | `editor_toolset.toolsets.blueprint.BlueprintTools.list_variables` | V1 | V2 | E17 · E30 · E31 · E34 | 先返回空数组，后续返回 RuntimeWidget 变量列表。 |
| 103 | `editor_toolset.toolsets.blueprint.BlueprintTools.add_object_variable` | V1 | V3 | E17 | 创建 RuntimeWidget 后查到 Getter、Setter，并回读 Setter 类型。 |
| 109 | `editor_toolset.toolsets.blueprint.BlueprintTools.set_pin_value` | V1 | V3 | E13 · E17 | 写入打印参数和 Widget Class 后回读引脚实际值。 |
| 111 | `editor_toolset.toolsets.blueprint.BlueprintTools.connect_pins` | V1 | V3 | E13 · E17 | 执行引脚及数据引脚连接后双向回读。Host 输入输出两侧均为 11 条。 |
| 118 | `editor_toolset.toolsets.blueprint.BlueprintTools.create_node` | V1 | V3 | E13 · E17 | 创建事件、打印及 Host 节点，回读对象引用、类型和引脚结构。 |
| 121 | `editor_toolset.toolsets.blueprint.BlueprintTools.find_node_categories` | V1 | V2 | E13 | 两次查询获得中文节点分类。 |
| 122 | `editor_toolset.toolsets.blueprint.BlueprintTools.get_node_type_pins` | V1 | V2 | E13 · E17 | 取得节点输入输出引脚类型及默认值。 |
| 123 | `editor_toolset.toolsets.blueprint.BlueprintTools.find_node_types` | V1 | V2 | E13 · E17 | 取得可创建的节点类型列表。 |
| 124 | `editor_toolset.toolsets.blueprint.BlueprintTools.get_connected_subgraph` | V1 | V2 | E13 | 连通子图实际返回两个节点。 |
| 140 | `editor_toolset.toolsets.blueprint.BlueprintTools.list_graphs` | V1 | V2 | E10 · E13 · E17 · E18 | 返回 UserConstructionScript 和 EventGraph。 |
| 143 | `editor_toolset.toolsets.blueprint.BlueprintTools.create` | V1 | V3 | E10 · E11 · E13 · E17 | 创建 Blueprint 后核验类型、父类、默认图表和节点。 |
| 179 | `editor_toolset.toolsets.material.MaterialTools.get_expressions` | V1 | V2 | E05 | 空材质表达式查询返回空数组。 |
| 185 | `editor_toolset.toolsets.material.MaterialTools.create_material` | V1 | V3 | E05 | 创建 测试材质 后核验类型、存在性及空表达式结构。 |
| 204 | `editor_toolset.toolsets.object.ObjectTools.search_subclasses` | V1 | V2 | E18 | 实际返回 GameInstanceSubsystem 等子类查询结果。 |
| 276 | `editor_toolset.toolsets.programmatic.ProgrammaticToolset.get_execution_environment` | V1 | V2 | E02 | 执行环境查询一次并取得返回。 |
