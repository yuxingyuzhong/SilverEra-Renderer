    [ER-count] MISS     [ER-lock] MISS     [ER-out] MISS     [ER-pre] MISS     [ER-5b] MISS     [ER-5a] hit # SilverEra Renderer · Vulkan 渲染器（个人实现）

> 个人仓库：`yuxingyuzhong/SilverEra-Renderer`　默认分支：`main`
> 个人仓库，独立维护。

基于 **Vulkan** 的通用 3D 渲染器（个人实现）：覆盖多物体写实、人物二次元与强光照表现，支持逐物体 / 逐材质风格配置，写实与二次元可在同一帧混用。公共主头不暴露 Vulkan / VMA；SDL3 已下沉 EngineSystem，本层只链接 `EngineSDL3.lib`。

---

## 一、架构总览

渲染核心以「门面 + 六域子渲染器」组织：

| 域 | 职责 |
| --- | --- |
| 设备域 | Vulkan 实例 / 物理设备 / 逻辑设备 / 调试信使 / 队列 / 设备级管线缓存 |
| 资源域 | 网格、纹理、材质、管线、渲染目标、字体 |
| 场景域 | 相机、光照、雾、场景装配、绘制项 |
| 计算域 | Compute 管线、GPU 驱动剔除 |
| 粒子域 | CPU/GPU 粒子模拟与绘制 |
| 界面域 | 原生 UI 控件树与文字 |

门面 `Renderer` 负责六域容器、生命周期转发与对外 API；每帧链路为：

```text
平台事件泵 → 帧槽录制（阴影 / 场景 pass）→ 后处理链 → 原生 UI 阶段 → 呈现
```

---

## 二、模块职责一览

| 模块 | 目录 | 一句话职责 |
| --- | --- | --- |
| 门面 | `src/render/Renderer/` | 根入口 `Renderer`，六域容器与生命周期转发 |
| 六域子渲染器 | `src/render/Renderer/core/` | 六域边界与运行链 |
| 设备 | `src/render/Device/` | Vulkan 设备与 `Device_Core` 进程级共享 |
| 平台与表面 | `src/render/Platform/` | 仅 Vulkan 表面；窗口、事件泵与输入聚合已下沉 EngineSystem |
| 交换链 | `src/render/Swapchain/` | 交换链创建、重建与呈现同步 |
| 帧 | `src/render/Frame/` | 帧槽、命令录制、场景 / 后处理 / UI / 呈现链路 |
| 内存与资源 | `src/render/Memory/` | VMA 分配与资源句柄 |
| 着色器 | `src/render/Shader/` | GLSL → SPIR-V 加载与校验 |
| 管线 | `src/render/Pipeline/` | 图形管线与描述符布局 |
| 网格 | `src/render/Mesh/` | 网格数据、加载与顶点/索引缓冲 |
| 场景与相机 | `src/render/Scene/` | 相机、光照、雾与场景装配 |
| 纹理 | `src/render/Texture/` | 纹理创建、采样器与解码 |
| 渲染目标 | `src/render/RenderTarget/` | 离屏目标与格式 / 深度附件 |
| 文字 | `src/render/Text/` | TTF 图集、文字布局与几何 |
| 界面控件树 | `src/render/UI/` | 原生 `Ui_Context` 控件树与 `Ui_Renderer` |
| 粒子系统 | `src/render/Particle/` | CPU/GPU 粒子模拟与绘制 |
| 计算 | `src/render/Compute/` | Compute 管线与 GPU 驱动剔除 |
| Cluster | `src/render/Cluster/` | 光照分簇 |
| HiZ | `src/render/HiZ/` | 深度金字塔与遮挡测试 |
| GPU 驱动 | `src/render/GPU驱动/` | 实例包围体与 GPU 剔除数据 |
| 线程 | `src/render/Thread/` | 作业分派与并行录制 |
| 动画 | `src/render/Animation/` | 片段 / 骨架 / 采样 / 姿态 / 混合 / 调色板池 |
| 资产加载 | `src/render/Asset/` | OBJ / 蒙皮资产与缓存 |
| 关卡 | `src/render/Level/` | 关卡文本解析、装载与材质实例 |

---

## 三、能力矩阵

### 3.1 生命周期与帧
- 幂等初始化 / 关闭、失败逆序回退
- 每帧推进与像素回读（RGBA8 紧排）
- 窗口尺寸变更触发交换链重建，延迟销毁旧资源
- 全屏切换、DPI 缩放查询、帧等待同步
- 帧统计：主机 / GPU 耗时分段、绘制量、上传字节、采样数、剔除数、合批命中
- SSAA（1..4×）与 MSAA（2/4/8）可叠加；能力上限查询
- 管线缓存持久化与设备级缓存借用

### 3.2 网格
- 用户网格加载 / 卸载、实例化绘制、局部包围盒、顶点/索引数量查询
- 12 种程序化图元：三角形、立方体、球体、二十面体球、圆柱、圆环、圆锥、四棱锥、胶囊、平面、圆盘、细分平面

### 3.3 纹理与采样器
- 像素上传 / 文件加载 / 棋盘格 / 卸载；整幅与子区域读回
- 动态贴图子区域更新并自动重建 mip 链
- 寻址（重复 / 钳边 / 镜像）、mip 过滤、LOD 范围与偏置、各向异性
- 绑定纹理或把渲染目标当纹理

### 3.4 材质与管线
- 具名管线、材质（管线 + 纹理 + 混合档）、混合档（不透明 / 源 alpha / 加法）
- 静态合批（仅不透明项，相邻等价绘制项合并）
- 逐物体 PBR（粗糙度缩放 / 金属度覆盖）、反照率色调、自发光、自发光贴图、AO 贴图、金属度贴图
- UV 旋转、Alpha 裁剪
- 清漆层（F0 = 0.04 的独立 GGX 反射）
- 二次元：光照色阶量化、菲涅尔边缘光、暗部色调化、卡通高光阈值、反向外扩描边
- 材质位掩码 PBR 特性：多重散射补偿、Fresnel-roughness、各向异性、皮肤 SSS、布料 sheen、光泽度映射
- 逐材质色调算子：ACES / 胶片 / 指数 / 扩展 Reinhard / AgX，同帧可混用
- 场景管线变体：显式声明颜色格式 / 采样数 / 深度格式

### 3.5 光照与阴影
- 方向光、点光源（最多 8 盏）、聚光灯、环境光（半球混合）、补光
- 方向光阴影：分辨率 / 软度 / 强度 / 法线偏移 / 按需重绘 / 正交范围 / 1–3 级级联 / 接缝淡化
- 视锥剔除（整物体与逐实例），剔除计数可观测

### 3.6 场景效果与后处理
- 距离雾（起止距离 / 边界 / 指数平方 / 高度衰减）
- 3D LUT 色彩查找；SSAO；FXAA；深度描边；法线描边
- 色调映射（ACES / 指数 / Reinhard 等）
- 泛光（显式装配：3 个 16F 中间目标 + 提取 / 模糊 / 叠加三条管线）
- N 级后处理链（≤ 8 级，目标轮转），预设覆盖反色、亮度阈值、灰度、模糊、对比度、饱和度、暗角、锐化、色差、色调分离、胶片颗粒、像素化、色相旋转、曝光、伽马校正等

### 3.7 文字与原生 UI
- TTF 字体加载、中文字形惰性补烘、文字描边、文本测量与布局（对齐 / 换行宽度 / 行距 / 字距 / 首行缩进）
- 文本网格 LRU 缓存与命中统计
- 控件：面板、按钮、标签、文本框、复选框、滑动条、进度条、单选、开关、下拉框、列表、图片九宫格
- 布局：锚点、百分比、横纵流式、弹性权重、换行、交叉轴对齐、主轴分布、内外边距、脏标记
- 样式：主题色板、样式角色、不透明度、圆角、描边、嵌套裁剪、滚动容器与滚动条
- 交互：焦点导航、长按、双击、工具提示、文本框编辑（光标 / 选区 / 复制粘贴 / 输入法 / 多行）

### 3.8 粒子、动画与加速结构
- 粒子：CPU/GPU 模拟与绘制、事件化粒子系统
- 动画：片段 / 骨架 / 采样 / 姿态 / 混合 / 调色板池 / 门面，支持蒙皮
- 计算：Compute 管线、GPU 驱动剔除
- Cluster 光照分簇、HiZ 深度金字塔与遮挡测试
- 多线程：实例剔除 / 扫描 / 缓存回写按块并行，阈值可配

### 3.9 设备共享（2026-12-05）
- `Device_Core` 进程级共享：实例 / 调试信使 / 物理设备 / 逻辑设备 / 图形与呈现队列 / 能力上限 / 设备级管线缓存
- `Device_Context` 双所有权：共享注册表 + pin 计数；兼容校验失败自动退回独占
- 公共面 `device_shared_pin` / `device_shared_unpin` / `device_shared_create_count`
- 最后一个持有者释放时按「管线缓存 → 逻辑设备 → 调试信使 → 实例」逆序销毁
- `Renderer_Config.device_shared` 默认开启

---

## 四、目录结构

```text
EngineRenderer/
├── CMakeLists.txt
├── CMakePresets.json
├── 源文件列表.cmake
├── assets/shaders/         # GLSL → SPIR-V（约 84 份）
├── cmake/对外接口.cmake    # 对外面（公共头 SDL/Vulkan-free）
├── common/                 # 预编译头与公共工具
├── external/               # glm / stb / VulkanMemoryAllocator（SDL3 已下沉）
├── src/render/             # 渲染源码（见「模块职责一览」）
├── tests/                  # 渲染层用例（独立测试工程，约 203 份源文件）
└── out/build/x64-{Debug,Release}/
```

---

## 五、对外接口契约

- 公共主头包含闭包零 Vulkan / VMA；SDL3 已下沉 EngineSystem，本层不对外暴露其类型，应用层只需包含门面头。
- 三层对外面变量前缀 `BYJY_RENDERER_*`；渲染层不向下层传递 Vulkan / VMA 包含根，SDL3 头由系统层通过 `BYJY_ENGINE_SYSTEM_IMPL_INC` 提供。
- 应用层只链接已构建的 `EngineRenderer.lib` 与合并头快照，不编译渲染层源码。

---

## 六、构建

### 6.1 前置

按 Foundation → System → Renderer 顺序构建静态库：

```powershell
cd Engine/EngineFoundation
cmake --preset x64-Debug
cmake --build --preset build-Debug

cd ../EngineSystem
cmake --preset x64-Debug
cmake --build --preset build-Debug

cd ../EngineRenderer
cmake --preset x64-Debug
cmake --build --preset build-Debug
```

Release 换 `x64-Release` / `build-Release`。

前置：EngineSystem 已产出 `EngineSDL3.lib`；本层链接该库并使用系统层提供的 SDL3 头，不再就地编入 SDL3。命名空间为 `SilverEngine`。

### 6.2 产物

- `out/build/<配置>/lib/EngineRenderer.lib`
- 额外链接：`EngineSDL3.lib`（系统层产物）
- 头快照：`out/build/<配置>/include/Engine/EngineRenderer/...`
- 着色器：`assets/shaders/*.vert|frag` 经 glslc 编译为 SPIR-V
- 本层构建成功后发布版本缓存，供应用层按同版次编译

### 6.3 版本锁

全链共享 `Engine/版本锁.cmake`，具体值以文件为准（由工作站 `升级测试锁.ps1` 写入）；2026-12 平台下沉后已更新。

### 6.4 环境注意

1. 配置期使用 UTF-8 代码页（`chcp 65001`），且在进入 VS 开发人员环境之后。
2. `TMP` / `TEMP` 必须为纯 ASCII 路径，否则 `D8050`。
3. 中文对象名链接由 `cmake/link_rsp_bom.ps1` 补 UTF-8 BOM。
4. Debug / Release 主工程输出同名，切换配置前先删除旧 exe。

---

## 七、测试

| 项目 | 内容 |
| --- | --- |
| 工程 | `tests/`，独立 CMake，googletest |
| 产物 | `tests/EngineRendererTests.exe` |
| 规模 | 约 203 份用例源文件（新增输入聚合、用户界面闭环用例） |
| 用例数 | Release / Debug 各 **1220 例全部通过** |
| 耗时 | 单进程约 212s；3 分片并行约 94s |
| 资源 | 配置期从本层构建树拷贝 SPIR-V 到测试工程根 |
| 设备 | 套件级 `Shared_Device_Listener` pin / unpin，结束时打印设备核心创建次数 |

分片并行脚本：工作站 `工具/并行跑渲染测试.ps1`（LPT 分片、多进程、Fast/Slow/All 分层）。

---

## 八、文档

- 完整模块架构：工作站 `Doc` 分支 `项目导航合集/main/` 下 `模块架构/Renderer/`（23 份）。
- 渲染能力逐轮清单：`自主迭代合集/渲染核心/深研计划合集/参考/渲染层能力汇总.md`。
- 测试用例说明：`模块架构/Test/单元测试-渲染.md`。


---

## 十、典型使用流程

> 以下为示意，实际签名以 `src/render/Renderer/渲染器.h` 与各域公共头为准。

### 10.1 初始化与配置

```cpp
Renderer_Config cfg;
cfg.device_shared = true;          // 默认：进程级共享设备
cfg.render_threads = 4;            // 实例剔除 / 扫描 / 回写并行线程数，0 = 单线程
cfg.instance_capacity = 1024;      // 每帧实例存储容量
cfg.pipeline_cache_path = "cache/renderer_pipeline.bin";  // 可选：管线缓存持久化

Renderer renderer;
renderer.init(window, cfg);
```

### 10.2 资源装配

```cpp
Mesh_Id      mesh  = renderer.mesh_load("assets/meshes/模型.obj");
Texture_Id   tex   = renderer.texture_load_file("assets/textures/纹理.png");
Pipeline_Id  pipe  = renderer.pipeline_load("基础.vert.spv", "基础.frag.spv");
Material_Id  mat   = renderer.material_load(pipe, tex);

renderer.material_pbr_set(mat, 0.6f, 0.0f);   // 粗糙度 / 金属度
renderer.material_tint_set(mat, 1.0f, 0.95f, 0.9f);
```

### 10.3 场景与光照

```cpp
Camera_Data camera; /* 位置 / 朝向 / 投影 */
Light_Data  lights; /* 方向光 + 点光数组 + 聚光 + 环境光 */
Fog_Data    fog;
renderer.scene_apply(camera, lights, fog);
renderer.shadow_enabled_set(true);
renderer.shadow_cascade_set(3);
```

### 10.4 每帧与后处理

```cpp
renderer.clear_color_set(0.05f, 0.06f, 0.08f, 1.0f);
renderer.material_bind_set(mat);
renderer.mesh_draw(mesh, model_matrix);

Post_Stage_Id stages[3] = { 亮部提取, 模糊, 泛光叠加 };
renderer.post_chain_set(stages, 3);
renderer.post_stage_param_set(2, {0.5f, 0, 0, 0});

renderer.frame_render(readback_pixels, /* ... */);
```

### 10.5 原生 UI

```cpp
auto& ui = renderer.ui().ui_context();
Ui_Node_Id panel = ui.panel_create(nullptr);
ui.label_create(panel, "生命值");
Ui_Node_Id bar = ui.progress_create(panel);
ui.progress_value_set(bar, 0.75f);
// 每帧由渲染器在 UI 阶段绘制，无需外部 UI 通道
```

---

## 十一、常见问题与排错

| 现象 | 原因与处理 |
| --- | --- |
| 用例 / 应用读到旧着色器 | `.spv` 是渲染层构建期产物；改 `.frag` 后需先构建渲染层，再重新配置测试工程或应用工程 |
| `cl: 命令行 error D8050` | `TMP` / `TEMP` 指向含中文路径；改到 `C:\Temp` |
| `LNK1104` / 中文对象名链接失败 | 未走 `link_rsp_bom.ps1` 包装，响应文件缺 UTF-8 BOM |
| Debug / Release 产物混淆 | 双配置主工程同名输出；跑完 Release 后删除 exe 再链接 Debug |
| 编号通道读数异常 | 编号解码采样器必须用最近邻 ＋ 夹取边缘（`tone_id_sampler_get`）；`R8_UINT` 不支持线性过滤 |
| 逐材质色调不生效 | 必须经 `scene_pipeline_variant_load` 登记为场景管线变体，仅 `pipeline_load_ex` 会回落全局色调 |
| 后处理参数无效 | `post_stage_param_set` 必须在 `post_chain_set` 之后调用，级序越界会被忽略 |
| 设备创建频繁 | 确认 `device_shared` 未被关闭；测试入口应 pin 住共享设备 |
| 管线缓存无明显收益 | 设备级缓存实测收益在噪声级；跨进程持久化默认未开启 |

### 11.1 版本锁参考

版本锁随平台下沉已更新，具体以 `Engine/版本锁.cmake` 实际内容为准（由工作站 `升级测试锁.ps1` 写入），README 不再固化哈希。

---

## 十二、环境要求

- Windows x64，支持 Vulkan 的 GPU 与驱动。
- MSVC（C++20），CMake ≥ 3.24，Ninja 或 Visual Studio 多配置生成器。
- 配置期使用 UTF-8 代码页（`chcp 65001`），且在进入 VS 开发人员环境之后执行。
- `TMP` / `TEMP` 为纯 ASCII 路径。
- 着色器编译需要 `glslc`（Vulkan SDK）。

## 十三、许可

见仓库 `LICENSE`。
