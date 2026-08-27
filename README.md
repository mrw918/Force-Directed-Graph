# 力向导图 · 3D 拓扑系统

基于系统工程分层模型的 **3D 力导向关系图谱**，用于可视化需求、架构与详细设计之间的追溯与层级关系。

当前页面标题为「3D 拓扑系统」，入口文件为 `record.html`。

---

## 1. 项目来源

本项目数据来自产品系统工程文档中的 **Excel 分层工作表**，经整理导出为 CSV 后接入前端可视化。

### 1.1 业务背景

覆盖扫地机器人及相关产品（Robot Vacuum Cleaner、App for Mobile Phone、All-in-one Base Station、System）的多层工程对象，包括：

| 层级 | 代码 | 含义 |
|------|------|------|
| L1 Requirement | L1 | 需求层（干系人 / 系统 / 硬件 / 软件需求） |
| L2 System Architecture | L2 | 系统架构层（功能 / 逻辑） |
| L3 Domain Architecture | L3 | 领域架构层（硬件 / 软件架构） |
| L4 Detailed Design | L4 | 详细设计层（硬件 / 软件详细设计） |

### 1.2 原始文件路径痕迹

CSV 中的 `source_file` 字段保留了原始 Excel 相对路径，例如：

- `requirement layer/hardware requirement/.../*.xlsx`
- `system architecture layer/Functional Viewpoint_.../*.xlsx`
- `hardware layer/hardware architecture/.../*.xlsx`
- `hardware layer/hardware detailed desgin/.../*.xlsx`

### 1.3 当前数据集规模（约）

| 数据 | 数量 |
|------|------|
| 节点（`graph_nodes.csv`） | 341 |
| 边（`graph_edges.csv`） | 449 |
| 其中 `parent_of` 父子边 | 319 |
| 追溯类关系边 | 130 |
| 节点来源 Excel | 26 个文件 |
| 边来源 Excel | 40 个文件 |

---

## 2. 功能说明

### 2.1 核心能力

- **3D 力导向布局**：节点随机分布在球体空间内，布局锁定后可稳定浏览
- **分层着色**：按子层（sublayer）着色，右下角 Layers 图例可开关显示
- **按需显示连线**：默认只显示节点云；选中节点后才显示局部关联，避免全局连线过密
- **关系线型区分**
  - **实线**：追溯关系（分配、满足、细化、依赖等）
  - **虚线**：父子层级关系（`parent_of`，仅选中节点时显示）
- **搜索定位**：左上角搜索框，支持模糊匹配并相机飞向目标节点
- **关联面板**：展示当前节点的父/子/追溯邻居，可继续点击跳转
- **交互操作**：旋转、缩放、平移、拖拽节点（松手后弹簧回弹）

### 2.2 界面布局

| 区域 | 作用 |
|------|------|
| 中央 3D 画布 | 主可视化区域 |
| 左上搜索框 | 搜索节点、清空后恢复全局视图 |
| 左侧关联面板 | 选中节点后显示关联列表 |
| 右下 Layers 图例 | 按子层过滤节点；提示「实线=追溯 · 虚线=父子」 |

### 2.3 关系类型（代码内映射）

| `relation_type` | 界面含义 | 线型 |
|-----------------|----------|------|
| `parent_of` | 包含（父子） | 虚线（选中时） |
| `satisfied_by` / `satisfies` | 满足 | 实线 |
| `allocated_to` | 分配 | 实线 |
| `derives` / `traces_to` | 追溯 | 实线 |
| `depends_on` | 依赖 | 实线 |
| `refines` | 细化 | 实线 |
| `hosts` | 托管 | 实线 |
| `implements` / `realizes` | 实现 | 实线 |

---

## 3. 目录结构

```text
力向导图/
├── README.md                 # 本说明文档
├── record.html               # 主页面（UI + 业务逻辑）
├── graph_nodes.csv           # 节点数据
├── graph_edges.csv           # 边 / 关系数据
└── lib/
    ├── 3d-force-graph.min.js # 3D 力导向图库（内含 Three.js）
    └── d3.v7.min.js          # D3（读取 CSV、力模拟）
```

### 文件职责

| 文件 | 说明 |
|------|------|
| `record.html` | 唯一业务入口：加载 CSV、构建图、交互与渲染 |
| `graph_nodes.csv` | 节点表：名称、层级、父节点、来源文件等 |
| `graph_edges.csv` | 关系表：源/目标节点、关系类型、来源文件等 |
| `lib/*` | 本地第三方库，无需联网即可运行 |

---

## 4. 使用说明

> **重要**：不要直接双击用 `file://` 打开 `record.html`。  
> 浏览器会拦截本地 CSV 请求，导致页面空白或无数据。必须通过本地 HTTP 服务访问。

### 4.1 环境要求

- 现代浏览器（Chrome / Edge / Firefox 等）
- 本机已安装 **Python 3**（用于启动静态文件服务）

### 4.2 启动命令

在项目根目录执行：

```bash
cd "C:\Users\rma\Desktop\力向导图"
python -m http.server 8765
```

然后在浏览器打开：

```text
http://127.0.0.1:8765/record.html
```

若 8765 端口被占用，可换其他端口，例如：

```bash
python -m http.server 8080
```

对应访问：`http://127.0.0.1:8080/record.html`

### 4.3 停止服务

在运行服务的终端按 `Ctrl + C`。

### 4.4 操作指引

1. 打开页面后，先看到完整节点球体（全局不显示父子虚线）
2. **点击节点**或 **搜索选中**：相机聚焦，显示该节点局部关联
   - 追溯边：实线
   - 父子边：虚线
3. 左侧面板可继续点击关联节点跳转
4. 右下角图例点击子层名称：开关该层节点显示
5. **点击空白背景**或清空搜索：退出高亮，回到全局视图
6. 鼠标拖拽旋转场景；滚轮缩放；可拖拽单个节点（松手回弹）

---

## 5. 数据格式说明

### 5.1 `graph_nodes.csv` 主要字段

| 字段 | 说明 |
|------|------|
| `product` | 所属产品 |
| `layer` | 大层，如 `L1_Requirement` |
| `sublayer` | 子层，如 `HardwareRequirement` |
| `object_type` | 对象类型：`Requirement` / `Heading` / `Package` / `Element` 等 |
| `req_id` | 需求/章节编号 |
| `name` | 节点唯一显示名（图中的 id） |
| `text` | 原文/描述 |
| `level_depth` | 层级深度 |
| `parent_name` | 父节点名称 |
| `source_kind` | 来源类别（`main` / `hierarchy` / `link`） |
| `source_file` | 原始 Excel 路径 |

### 5.2 `graph_edges.csv` 主要字段

| 字段 | 说明 |
|------|------|
| `relation_type` | 关系类型（见上文映射表） |
| `scope` | 关系范围（如 `intra_layer`） |
| `product` | 产品上下文 |
| `src_name` / `tgt_name` | 源、目标节点名称（需能在节点表中匹配） |
| `src_sublayer` / `tgt_sublayer` | 源、目标子层 |
| `source_file` | 原始 Excel 路径 |

### 5.3 更新数据

1. 用新的导出结果覆盖 `graph_nodes.csv` / `graph_edges.csv`
2. 保持表头字段名不变
3. 刷新浏览器页面即可

若新增了子层类型，还需在 `record.html` 的 `LAYER_GROUPS` 中补充对应配置与颜色。

---

## 6. 技术说明

| 项 | 说明 |
|----|------|
| 渲染 | [3d-force-graph](https://github.com/vasturiano/3d-force-graph)（WebGL / Three.js） |
| 数据加载 | D3 `d3.csv` |
| 布局 | 球面随机种子 + 力参数锁定；拖拽后弹簧回弹 |
| 连线实现 | 追溯边：`linkWidth(0)` 细实线；父子边：选中时用多段 `Line` 拼成虚线 |
| 依赖方式 | 全部本地 `lib/`，离线可用 |

---

## 7. 常见问题

### Q1：页面是黑的 / 没有节点？

- 确认是否用 `http://127.0.0.1:端口/record.html` 访问，而不是双击本地文件
- 确认 `graph_nodes.csv`、`graph_edges.csv` 与 `record.html` 在同一目录
- 打开浏览器开发者工具（F12）查看 Console / Network 是否有 CSV 加载失败

### Q2：端口被占用？

换端口启动：

```bash
python -m http.server 9000
```

### Q3：只有节点没有线？

这是预期行为：全局默认隐藏父子边；选中节点后才会显示局部追溯实线与父子虚线。

---

## 8. 快速指令速查

```bash
# 进入项目
cd "C:\Users\rma\Desktop\力向导图"

# 启动本地服务（推荐端口 8765）
python -m http.server 8765

# 浏览器访问
# http://127.0.0.1:8765/record.html
```

---

## 9. 许可证与依赖声明

- 本仓库业务代码与导出数据归项目使用者维护
- `lib/3d-force-graph.min.js`、`lib/d3.v7.min.js` 为其各自开源许可证所约束，使用时请遵守原项目许可条款
`)