# SenseNova U1.6 × ComfyUI ｜ 一张商品图，五款中文海报

![同一瓶 FENORIV 香水的四种创意方向，从左到右为窗边无花果、沙丘水景、果园静物和复古红幕](docs/Overview.jpg)

**[下载工作流和示例素材 ZIP](https://github.com/0xMomo-NGClubs/comfyui-sensenova-u1.6-ecommerce-poster/archive/refs/heads/main.zip)**　·　[单独下载 JSON](https://raw.githubusercontent.com/0xMomo-NGClubs/comfyui-sensenova-u1.6-ecommerce-poster/main/FENORIV-DualMode-U16.json)　·　[查看高清节点图](docs/B-Nodes.png)

给一瓶琥珀木质香水做「香气漫游」系列海报，我想试试，同样的包装和两行中文，能讲出几种不同的故事？

第一张，我在提示词里写了午后的窗光、亚麻布和两颗无花果。接着打开画布左上角的开关，固定商品图、文案和种子，只换第二张参考图。**SenseNova U1.6** 把同一瓶香水带到了沙丘水畔、满框梨果之间，又放进了红丝绒垂幕的光影里。

这套工作流把两种创作方式放进了 **一份 JSON**。全程使用 ComfyUI 原生节点。页首是四种布景，下面再试一次参考排版。五张海报均以 **8 步**生成，尺寸为 **1760 × 2368**。瓶身字标、中文标题和小字都随画面一起生成，点击下方图片可以查看直出原图。

## 照着一张老广告，给自己的香水换个版式

[![左为商品白底图，中间是 Coty 香水广告，右为参考构图生成的 FENORIV 中文海报](docs/Coty.jpg)](docs/Coty.jpg)

[商品图](input/SN26_Fenoriv.png)　·　[Coty 参考海报](input/SN3_Coty_1923.jpg)　·　[查看 4 MP 直出](results/B-Coty.png)

把中间和右边两张图放在一起看。Coty 广告把文字放在右上方，香水瓶偏左下方，深色圆盘衬在瓶后。换成 FENORIV 后，中文标题仍在右上，瓶子、圆盘和花纹礼盒的前后关系也保留下来。瓶子在画面里放大了，原来垂向右下角的绿穗变成一束沿盒边铺开的丝线。

**提示词里没有写“圆盘”“花纹礼盒”“绿色丝线”，也没有指定“标题靠右”。** 我只告诉模型两张图各管什么。看图 1 的酒红球盖、侧面竖棱和 FENORIV 字标，再看图 2 的陈列方式，就能分清两张参考图各自起了什么作用。

### 在同一份工作流里复现

将 `#20` 打开，`#23` 选 `SN3_Coty_1923.jpg`，把下面这段复制到红色的 `#13`。商品图、共用文案、种子和采样设置全部保留默认值。

> 图2是平面构图模板。精确保留图2的构图、商品的相对位置和大小、背景、衬托道具以及留白的空间分布。只将图2原商品替换成图1的香水瓶，画面仅一瓶，酒红球盖和琥珀玻璃，写实静物摄影。清空图2中全部文字和标识，在原文所在的留白位置仅排两行中文，第一行大号宋体，第二行小号宋体。除瓶身自带FENORIV外，海报文字仅限下列中文。

## 再看红纱如何变成丝绒布景

| 图 1 · 商品白底图 | 图 2 · De Luzy 香水广告 | SenseNova U1.6 · 双图直出 |
|:---:|:---:|:---:|
| [![FENORIV 商品图](input/SN26_Fenoriv.png)](input/SN26_Fenoriv.png) | [![Cappiello 红幕海报](input/SN3_Cappiello_Art.png)](input/SN3_Cappiello_Art.png) | [![香气漫游红幕版](results/B-Cappiello.png)](results/B-Cappiello.png) |

图 2 是 **Les Parfums de Luzy** 在 1921 年为香水 **Pourpre Antique** 推出的广告，由 Leonetto Cappiello 创作。仔细看红纱上缘，能找到一双眼睛。原画中，一位女子展开双臂举起红纱，整张海报没有画出香水瓶。[法国文化部馆藏记录](https://pop.culture.gouv.fr/notice/joconde/08770017388)里也有这幅画的介绍。

我喜欢这次改编中红纱的变化。SenseNova U1.6 把画里的红纱变成了瓶后的帷幕，又让它顺着瓶底铺成丝绒台面。高光沿着玻璃侧棱落下来，琥珀色透过厚底玻璃，和暗红的褶皱拉开了层次。标题落在左上方的深色留白里，缩到手机屏幕上也容易读。

## 从窗边到果园，再试三种场景

| A · 午后窗光 | B · 沙丘水畔 | B · 果园静物 |
|:---:|:---:|:---:|
| [![窗边的无花果与亚麻布](results/A-Free.png)](results/A-Free.png) | [![水面反光和琥珀色叶片](results/B-Garden.png)](results/B-Garden.png) | [![梨果环绕的香水瓶](results/B-Orchard.png)](results/B-Orchard.png) |
| 枝影落在纸墙上，亚麻布衬出玻璃的通透感。 | 叶片和瓶身一同透光，水面把远处的暖色带到前景。 | 梨皮的细小斑点与光滑的瓶盖形成质感对比。 |

做系列图时，我会先用 **A** 确定商品特征和标题，再用 **B** 比较不同的布景。页首四张图里都能读到「香气漫游」「琥珀木质香水」和瓶身的 FENORIV。把它们放在一起，酒红球盖和琥珀色瓶身让这一组图有了统一的视觉线索。

## 快速开始

1. 下载并解压 [完整示例包](https://github.com/0xMomo-NGClubs/comfyui-sensenova-u1.6-ecommerce-poster/archive/refs/heads/main.zip)，把 `input/` 里的 **两张 PNG 和一张 JPG** 复制到 `ComfyUI/input/`，保留文件名。
2. 下载下表两个模型文件，分别放进对应目录。刷新 ComfyUI，检查 `#30` 和 `#32` 的下拉框已选中对应文件。
3. 将 [FENORIV-DualMode-U16.json](FENORIV-DualMode-U16.json) 拖进画布，直接运行得到窗光版。将左上角 `#20` 切到 **true**，再运行一次，体验红幕版。每次输出一张，保存在 `ComfyUI/output/FENORIV_v3/`。

| 模型下载 | 放置目录 |
|---|---|
| [SenseNova U1.6 8B MoT · INT8 ConvRot](https://huggingface.co/Comfy-Org/SenseNova-U1/resolve/main/checkpoints/sensenova_u1.6_8b_mot_int8_convrot.safetensors) | `ComfyUI/models/checkpoints/` |
| [SenseNova U1.6 · 8 步 LoRA](https://huggingface.co/Comfy-Org/SenseNova-U1/resolve/main/loras/sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors) | `ComfyUI/models/loras/` |

> **单图模式也请保留图 2 的默认文件。** ComfyUI 会先校验画布上的图片文件。A 模式只有图 1 参与生成。只下载了 JSON 时，可暂时给两个图片节点选择同一张商品图，切到 B 时再替换图 2。

## 换成自己的商品

| 左上角开关 | 素材 | 创意提示词 | 适合的场景 |
|---|---|---|---|
| **A** · `#20 false` | `#21` 商品图 | 绿色 `#11` | 有明确的布景、光线或排版想法 |
| **B** · `#20 true` | `#21` 商品图和 `#23` 参考海报 | 红色 `#13` | 已有喜欢的广告构图，想为自己的商品重新设计 |

[查看 A 模式操作区](docs/A-Control.png)　·　[查看 B 模式操作区](docs/B-Control.png)

**先填两个共用字段。** 上传自己的商品图后，在 `#10` 写清轮廓、材质、颜色和字标，在 `#12` 填海报上要新增的文字。切换模式时这两项会保留。下面是这组香水海报的实际写法。

**商品特征**　`#10`

> 图1是唯一商品。保持宽方圆角厚底玻璃瓶、侧面竖棱、淡琥珀液体、金色短颈、酒红色球盖及瓶身字标“FENORIV”。

**海报文案**　`#12`

> 标题“香气漫游”，小字“琥珀木质香水”。

**A 模式**　用 `#11` 指定光源、道具数量和文字位置。

> 香水杂志广告。米白手工纸墙面，下午的窗光投下几道细长的枝条影子。单瓶完整正立在画面右下浅米色亚麻布上，左下角有两颗自然开裂的紫色无花果。左上大号深酒红色宋体标题，下一行小字。

**B 模式 · 默认创意提示词**　用 `#13` 分别说明两张图片的作用。替换商品时，把最后两句的配色和字体一并改成自己的设计要求。

> 参考图2的商品位置、构图、光影和环境关系，重新设计场景与道具。忽略图2中的商品外形、标志和文字。保留图1的酒红与琥珀配色。中文宋体标题与小字排在留白处。

## 画布里的 SenseNova U1.6

[![双图模式节点连线全景，点击查看原图](docs/B-Nodes.png)](docs/B-Nodes.png)

[放大查看单图模式](docs/A-Nodes.png)　·　[放大查看双图模式](docs/B-Nodes.png)

1. **切换创意。** `#20` 同时控制提示词和图像条件。`#14` 选择 A 或 B 的场景描述，`#16` 将其与商品特征、海报文案合并。运行后在 `#17` 就能读到完整提示词。
2. **组织参考图。** `#22` 将商品参考调整至约 0.36 MP，`#24` 将海报参考调整至约 0.18 MP。A 通过 `#55` 传入商品，B 通过 `#52` 依次传入商品和海报。`#53`、`#54` 同步选择对应的正负条件。
3. **生成海报。** `#30` 加载 SenseNova U1.6，`#31` 的 Shift 为 3。`#80 SenseNovaConditioning` 选用 `image` 任务，`#81 KSampler` 以 Euler / simple 采样，`#82` 解码，`#91` 保存原图。

| 想调整什么 | 操作 |
|---|---|
| 快速尝试多个创意 | `#33` 默认开启，联动 8 步 LoRA、8 步采样和 CFG 1。关闭时切换为基础模型、50 步和 CFG 4。 |
| 比较不同参考图 | 保持 `#35` 的种子为 42，固定 B 模式和提示词，只替换 `#23`。 |
| 改海报尺寸 | 在 `#36` 单独选择输出比例与像素数。示例选用 3∶4、约 4 MP，宽高按 32 的倍数对齐。 |

### 实测记录

这五张图使用 ComfyUI 0.46.0、RTX 3060 12 GB 低显存模式、8 步 LoRA、CFG 1、种子 42。红丝绒、沙丘水畔和果园静物三组 B 使用相同的默认提示词，只替换了参考海报。Coty 案例使用上方单列的版式提示词。耗时取单次执行记录，不含排队时间。

| 创意 | 输入海报 | 直出原图 | 单次耗时 |
|---|---|---|---:|
| A · 午后窗光 | 仅商品图 | [1760 × 2368](results/A-Free.png) | 104.96 秒 |
| B · 复古礼盒 | [Coty，1923 年](input/SN3_Coty_1923.jpg) | [1760 × 2368](results/B-Coty.png) | 117.86 秒 |
| B · 红丝绒 | [De Luzy，1921 年](input/SN3_Cappiello_Art.png) | [1760 × 2368](results/B-Cappiello.png) | 114.01 秒 |
| B · 沙丘水畔 | [Hermès 香水广告](https://models.com/work/herms-fragrance) | [1760 × 2368](results/B-Garden.png) | 113.48 秒 |
| B · 果园静物 | [Jo Malone London 产品视觉](https://www.jomalone-sa.com/en/product/english-pear-freesia-cologne) | [1760 × 2368](results/B-Orchard.png) | 113.73 秒 |

## 素材与许可

- 本项目为 SenseNova U1.6 推广演示。FENORIV 为演示拟名，商品白底图由 ImageGen 生成。`results/` 中的五张 PNG 均由 SenseNova U1.6 工作流直接生成，无额外修图、补字、换标或放大。两张对照图另做了拼版与说明标注。
- [Coty 的 Émeraude 香水广告](https://commons.wikimedia.org/wiki/File:Parfum_Emeraude.jpg)刊于 1923 年 7 月的《Arts & Decoration》。Wikimedia Commons 将其标注为在美国属于公有领域。
- 默认示例海报为 Leonetto Cappiello 在 1921 年为 De Luzy 创作的《Pourpre antique》，原藏法国国家图书馆。[原图及公有领域说明](https://commons.wikimedia.org/wiki/File:Pourpre_antique._Un_parfum..._De_Luzy_-_affiche_-_Leonetto_Cappiello_-_btv1b9015083d.jpg)见 Wikimedia Commons。示例输入已缩小并裁去扫描边和色卡。
- 另两张现代广告仅列来源，仓库不分发原图。参考品牌与本项目无合作或背书关系。替换参考海报时请选择有权使用的素材。
- 工作流按 [MIT 许可](LICENSE) 发布。模型权重及第三方素材适用各自的许可。
