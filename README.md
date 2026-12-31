# GSG Local · Houdini 本地素材浏览器

**v1.2.0　/　Windows · Houdini 22　/　中文界面**

选中模型，找到本地材质，点一次「应用到选择」。插件会按贴图文件名识别通道、建立材质节点，再把材质绑定到模型上。只想建材质节点，选一张材质卡，点「创建材质」。

**[下载 GSG Local 1.2.0 安装包](https://github.com/Guoobaa/GSG-Local-Houdini/raw/refs/heads/main/GSG-Local-Houdini-1.2.0.zip)** · ZIP 内含可读 Python 源码和安装说明。无需额外安装 Python。

> 这是个人制作的非官方 Houdini 工具，不是 Greyscalegorilla 官方产品。本仓库不提供 GSG 素材、缩略图库或会员服务。请使用你有权使用的本地文件。普通 PBR 贴图也可以。

## 01　安装

1. 下载上方安装包并解压。如果你点的是 GitHub 的 **Code → Download ZIP**，先解开仓库，再解开其中的安装包。
2. 在 Houdini 的 Python Shell 里运行 `print(hou.getenv("HOUDINI_USER_PREF_DIR"))`，确认自己的偏好目录。Windows 上通常是「文档」下的 `houdini22.0`。关闭 Houdini。
3. 在该目录下找到或新建 `packages`。把解压出的 **GSG_Local.json 和 GSG_Local 文件夹** 一起复制进去，两者必须同级。升级时请先把旧版本移到 packages 以外备份，不要覆盖其他插件。
4. 重启 Houdini，打开顶部菜单 **GSG Local → 素材浏览器 / Asset Browser**。也可以从面板菜单添加 GSG Local。

```text
houdini22.0/
└─ packages/
   ├─ GSG_Local.json
   └─ GSG_Local/
      ├─ MainMenuCommon.xml
      ├─ python_panels/
      └─ scripts/
```

## 02　第一次跑通：给球体套一套金属材质

用你自己的三张贴图替换下面的示例。三个文件放在同一目录，保持相同的名称前缀。示例演示命名规则，安装包不含贴图。

```text
Studio_Demo/
└─ Materials/
   └─ Metals/
      ├─ Amber_Metal_BaseColor.png
      ├─ Amber_Metal_Roughness.png
      └─ Amber_Metal_Metallic.png
```

1. 点面板右上方 **素材库 → ＋ 添加目录**，选 `Studio_Demo`，分类保持 **自动识别**，点 **保存并更新**。如果直接选择 `Metals`，把分类手动改为 **材质**。
2. 切到 **材质**，搜索 `Amber`，单击卡片后按 **空格**。先核对基础色、粗糙度、金属度是否聚在同一张卡片上。
3. 选择 **Redshift**，在 `/obj` 的 Geometry 里建一个 Sphere，选中模型节点。导入设置里让「材质与模型目标」保持自动，点卡片，再点 **应用到选择**。
4. 在 `/mat` 中打开新建的 `GSG_Amber_Metal`，检查三张纹理是否接入 RS 标准材质。回到模型确认材质已绑定；自动投影模式会尝试补全缺失的 UV。用测试副本检查比例后再保存工程。

这条路径已在 Windows、Houdini 22.0.508 的独立测试场景中用自制贴图验证：成功识别三个通道、创建 Redshift 材质并生成顶点 UV。不同模型仍需检查接缝、纹理方向及平铺尺寸。其他 Houdini 版本和下列所有组合未逐一验证。

## 03　常用操作

| 想做什么 | 怎么做 |
| --- | --- |
| 只创建，不改当前模型 | 双击卡片或按 Enter；单选材质时按钮显示「创建材质」，多选时显示「导入」 |
| 指定创建位置 | 右键材质卡片 → Redshift 或 Karma → 在 /mat 或 /stage 创建 |
| 在 Solaris 中绑定 | 选择包含目标的 LOP 节点和场景树图元，或在导入设置填写 USD 绑定路径，再点「应用到选择」 |
| 载入环境光 | 在 HDRI 分类右键卡片 → 用作环境光；Redshift 灯光在 /obj，Karma 灯光在 /stage |
| 新增文件后刷新 | 点「更新」或 F5；Ctrl + 滚轮调整卡片大小 |
| 换硬盘 | 在「素材库」里选中原记录 → 更换位置；工程里已有的失效引用另用「重新定位素材」 |
| 随工程整理引用 | 先保存 HIP，再用「收集工程素材」，确认要复制的内容后执行。文件放在 `$HIP/tex/GSG_时间戳`，请检查后手动保存 HIP。撤销参数不会删除已复制的文件 |

可添加多个目录。自动分类支持 Materials、HDRIs、Textures、Gobos、Bokeh、Models 等名称。仅有缩略图或 `.g2lib` 文件不能还原原始贴图。模型、光斑和遮片请按其类型查看，不要都归入材质。

## 04　排查与卸载

- **看不到菜单**：检查 JSON 上面是否多套了一层解压目录，确认找的是当前版本的偏好目录。参考 [SideFX Packages 文档](https://www.sidefx.com/docs/houdini/ref/plugins.html)。
- **扫描结果是 0**：先只加一个小目录，手动指定「材质」，检查贴图名是否以 `_BaseColor`、`_Roughness`、`_Normal` 等通道名结尾。不要把贴图放进 cache、backup 或 downloads 子目录。
- **Redshift 按钮是灰色**：当前会话没有加载对应节点。请检查 Houdini 的 Redshift 插件，或选择 Karma。浏览器本身不会安装渲染器。
- **节点有了但模型没变**：确认选择的是 Geometry / SOP 模型而不是材质节点，并使用「应用到选择」（窄窗口显示「应用」），不要点「创建材质」或双击。
- **卸载**：退出 Houdini，把上述 JSON 和同名文件夹移出 packages。自己的素材目录不要动。个人偏好和预览缓存独立保存在偏好目录下的 `gsg_local` 中。
