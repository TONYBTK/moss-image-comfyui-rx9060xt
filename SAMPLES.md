# MOSS-Image 实测图集与提示词

本页展示在 **AMD Radeon RX 9060 XT（16 GB VRAM）+ ComfyUI v0.50.0 + MOSS-Image** 环境下生成的 **14 张实测样张**与完整原始提示词。

所有图片均保留**脱敏后的 ComfyUI `prompt` 元数据**（仅将输出前缀替换为 `samples/<文件名>`，不含任何本地路径或个人标识），可直接拖入 ComfyUI 窗口复现工作流与参数。

## 公共生成参数

* **底模**：`moss_image_sft_int8_convrot.safetensors`
* **文本编码器**：`moss-te-heretic-dhq-K-4.7G.gguf`（`DualHeadDragonLoader`，`vram_mode = "cpu_resident"`）
* **VAE**：`flux2-vae.safetensors`
* **分辨率与采样**：`1280×720` · `euler` / `simple` · `25 steps` · `cfg = 3.0` · 负向提示词留空 `""`

## 总览索引

| 序号 | 文件 | 测试场景 | 种子 | 大小 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [01_miner_portrait.png](./samples/01_miner_portrait.png) | 写实纪实人像（英文提示词 · 煤矿工人） | `97061086` | 1313.2 KB |
| 2 | [02_hands_coffee.png](./samples/02_hands_coffee.png) | 手部动作与复杂交互（手冲咖啡） | `20261226` | 1212.7 KB |
| 3 | [03_text_bookstore.png](./samples/03_text_bookstore.png) | 中英文混合文字渲染（雨夜书店） | `20261226` | 1323.9 KB |
| 4 | [04_count_binding.png](./samples/04_count_binding.png) | 属性绑定与精准数量控制（桌面静物） | `20261226` | 875.8 KB |
| 5 | [05_optics_mirror.png](./samples/05_optics_mirror.png) | 玻璃折射与镜面反射（浴室光学） | `20261226` | 1234.9 KB |
| 6 | [06_perspective_station.png](./samples/06_perspective_station.png) | 复杂空间透视与大远景人群（古典车站） | `20261226` | 1890.0 KB |
| 7 | [07_anime_action.png](./samples/07_anime_action.png) | 动态张力与二次元 / 插画（暴雨天台） | `20261226` | 1609.2 KB |
| 8 | [08_surreal_submarine.png](./samples/08_surreal_submarine.png) | 反直觉 / 超现实脑洞（花田潜艇与浮空锦鲤） | `20261226` | 1613.9 KB |
| 9 | [09_ink_wash.png](./samples/09_ink_wash.png) | 国风留白水墨（枯梅与麻雀） | `20261226` | 1330.9 KB |
| 10 | [10_female_portrait_01.png](./samples/10_female_portrait_01.png) | 黄金时刻写实女性人像（候选 1/5） | `546261972` | 1062.1 KB |
| 11 | [10_female_portrait_02.png](./samples/10_female_portrait_02.png) | 黄金时刻写实女性人像（候选 2/5） | `546261973` | 1130.8 KB |
| 12 | [10_female_portrait_03.png](./samples/10_female_portrait_03.png) | 黄金时刻写实女性人像（候选 3/5） | `546261974` | 1079.3 KB |
| 13 | [10_female_portrait_04.png](./samples/10_female_portrait_04.png) | 黄金时刻写实女性人像（候选 4/5） | `546261975` | 1175.9 KB |
| 14 | [10_female_portrait_05.png](./samples/10_female_portrait_05.png) | 黄金时刻写实女性人像（候选 5/5） | `546261976` | 1262.8 KB |

---

## 1 至 9：多维度能力测试

### 1. 写实纪实人像（英文提示词 · 煤矿工人）

![写实纪实人像（英文提示词 · 煤矿工人）](./samples/01_miner_portrait.png)

* **参数**：`1280×720` · `euler` / `simple` · `25 steps` · `cfg 3.0` · `seed 97061086`
* **观察验收点**：人物五官真实感、皮肤毛孔与煤灰污渍质感、衣着纹理、自然阴天光线、无磨皮与无影棚感。

```text
Candid 35mm documentary waist-up photograph of a 33-year-old northern Chinese male coal miner standing outside an old industrial coal mine building. Grounded, masculine, naturally good-looking everyday Chinese face with well-balanced features, straight nose, clear steady eyes, strong jawline, neat short black crew cut, light natural beard shadow, and healthy sun-tanned real skin with visible pores and authentic smudges of black coal dust across his cheek, neck, and shoulders. Naturally sturdy, solid working-class athletic build with broad shoulders, muscular upper arms, and veined forearms developed from real manual labor, realistic grounded proportions. Wearing a worn-out, stretched, frayed dirty dark charcoal-gray cotton ribbed sleeveless tank top dusted with coal grime and sweat patches, paired with dusty dark navy heavy canvas work trousers and a scuffed black leather belt. Holding a scratched dirty yellow miner safety helmet with an unlit headlamp casually against his hip in one calloused grimy hand. Background shows aged concrete mine walls, rusted iron railings, dark steel doorway, and blurred dark coal yard mounds under soft overcast natural daylight, 50mm lens, shallow depth of field, subtle natural film grain, authentic everyday realism, no makeup, no studio lighting, no oil sheen, no text, no watermark.
```

### 2. 手部动作与复杂交互（手冲咖啡）

![手部动作与复杂交互（手冲咖啡）](./samples/02_hands_coffee.png)

* **参数**：`1280×720` · `euler` / `simple` · `25 steps` · `cfg 3.0` · `seed 20261226`
* **观察验收点**：双手五指比例与弯折、木柄握持贴合度、水流连续落点、电子秤数字清晰度。

```text
中近景摄影，一位老年咖啡师正在手冲咖啡，双手清晰入镜：右手稳稳握住铜质细嘴手冲壶的木质手柄，正缓慢倾倒出一道细长连续的热水柱，水流准确落在玻璃滤杯的咖啡粉中心；左手扶在电子秤边缘，秤面数字清晰显示“18.4”。画面中每只手都有五根比例自然的手指，指关节褶皱和手背淡青色血管清晰可见，热水上方升起淡淡的半透明蒸汽。
```

### 3. 中英文混合文字渲染（雨夜书店）

![中英文混合文字渲染（雨夜书店）](./samples/03_text_bookstore.png)

* **参数**：`1280×720` · `euler` / `simple` · `25 steps` · `cfg 3.0` · `seed 20261226`
* **观察验收点**：汉字笔画完整度、英文拼写与标点（JING'AN）、手写白纸告示排版与路面反光。

```text
傍晚细雨中的上海老街角，一家复古独立书店的橱窗和门头特写。木质门头上悬挂着一块暖黄色灯箱招牌，上面用工整的衬线体写着“静安旧书社”，下方小字英文写着“JING'AN RARE BOOKS”。橱窗玻璃上贴着一张手写白纸告示，清晰写着：“今日营业 10:00 - 21:00 / 满100元赠手绘书签”。湿润的柏油路面反射出招牌的模糊暖光，暖色调纪实街拍。
```

### 4. 属性绑定与精准数量控制（桌面静物）

![属性绑定与精准数量控制（桌面静物）](./samples/04_count_binding.png)

* **参数**：`1280×720` · `euler` / `simple` · `25 steps` · `cfg 3.0` · `seed 20261226`
* **观察验收点**：5 组物品数量与左右顺序、3 个红色马卡龙计数、各物体颜色互不串色。

```text
极简主义静物摄影，一张纯白色哑光圆桌上整齐摆放着5件物品，从左到右依次为：一个装着橙汁的透明玻璃杯、一本合上的深绿色布面精装书、一个黄色的陶瓷鸭子摆件、一把蓝柄小剪刀，以及三个并排叠放的红色马卡龙。柔和的顶侧自然光在桌面投下干净的浅灰色阴影，平视微俯拍角度，背景为浅米色无缝墙面。
```

### 5. 玻璃折射与镜面反射（浴室光学）

![玻璃折射与镜面反射（浴室光学）](./samples/05_optics_mirror.png)

* **参数**：`1280×720` · `euler` / `simple` · `25 steps` · `cfg 3.0` · `seed 20261226`
* **观察验收点**：吸管入水处光学折射错位、镜中杯子背面与对面墙画的反射一致性。

```text
高细节室内静物与空间摄影，浴室洗漱台的大理石台面上放着一只装满半杯水的透明切面威士忌杯，杯中斜插着一根银色不锈钢吸管，透过水面观察到的吸管部分发生真实的光学折射错位。杯旁是一面圆形黄铜边框的镜子，镜子中清晰且正确地反射出杯子的背面轮廓以及对面墙壁上挂着的一幅小型植物线稿画。清晨冷白光，锐利焦外。
```

### 6. 复杂空间透视与大远景人群（古典车站）

![复杂空间透视与大远景人群（古典车站）](./samples/06_perspective_station.png)

* **参数**：`1280×720` · `euler` / `simple` · `25 steps` · `cfg 3.0` · `seed 20261226`
* **观察验收点**：穹顶钢架与棋盘格两点透视、丁达尔光束方向、远景小人物比例递减且不崩坏。

```text
广角建筑摄影，清晨的欧洲大型古典火车站大厅内部。高耸的弧形铸铁玻璃穹顶形成严谨的对称两点透视，阳光透过高处玻璃栅格斜射下数道清晰的丁达尔光束。大厅中央是一块挂在半空的双面复古翻页时刻表，地面是擦得反光的黑白棋盘格大理石。大厅中有大约十几名拖着行李箱、穿着不同颜色大衣的旅客正在走动，人物比例随纵深严格递减。
```

### 7. 动态张力与二次元 / 插画（暴雨天台）

![动态张力与二次元 / 插画（暴雨天台）](./samples/07_anime_action.png)

* **参数**：`1280×720` · `euler` / `simple` · `25 steps` · `cfg 3.0` · `seed 20261226`
* **观察验收点**：纯日系动画线条干净度、低角度鱼眼透视冲击力、服饰武器结构与雨幕光效融合。

```text
高质量日系动画电影关键帧风格，黄昏暴雨中的天台边缘，一名穿着深红色机能风外套和黑色百褶裙的短发少女正在高速起跳，右手反握一把发光的青蓝色半透明能量长刀。镜头采用极低角度仰拍的广角鱼眼透视，狂风吹起她的发丝和外套下摆，雨滴在画面中拉出细长的动感轨迹，刀刃在雨幕中溅起细小的蓝色电弧。背景是暮色渐暗、灯火初上的赛博感密集高楼。赛璐珞与厚涂结合，线条干净锐利，无3D渲染油腻感。
```

### 8. 反直觉 / 超现实脑洞（花田潜艇与浮空锦鲤）

![反直觉 / 超现实脑洞（花田潜艇与浮空锦鲤）](./samples/08_surreal_submarine.png)

* **参数**：`1280×720` · `euler` / `simple` · `25 steps` · `cfg 3.0` · `seed 20261226`
* **观察验收点**：语义指令遵循度、陆地潜艇压痕阴影、半透明发光锦鲤与黄昏光线统一感。

```text
超现实主义电影剧照，一片广阔无垠、开满淡紫色薰衣草的田野中央，静静停放着一艘布满铜绿、巨大且锈迹斑斑的古老潜艇，潜艇的潜望镜处开着一簇白色的小雏菊。天空中飘浮着几条半透明、像水母一样发出微弱暖光的巨大锦鲤，正缓缓游过层云。黄昏柔和的金色光辉笼罩整片花田，胶片颗粒感，真实的空气透视和地面压痕阴影。
```

### 9. 国风留白水墨（枯梅与麻雀）

![国风留白水墨（枯梅与麻雀）](./samples/09_ink_wash.png)

* **参数**：`1280×720` · `euler` / `simple` · `25 steps` · `cfg 3.0` · `seed 20261226`
* **观察验收点**：宣纸肌理与留白克制感、墨晕飞白笔触、朱文印章位置、摆脱 3D CG 高光腔调。

```text
中国传统写意水墨画风格，宣纸底纹清晰可见，大幅留白。画面左下角一枝苍劲的枯梅斜向伸展，几朵淡朱砂色的梅花点缀其间，一只羽毛蓬松的麻雀缩着脖子停在细枝上，墨色由浓转淡、有自然的晕染和飞白笔触。右上角留白处钤有一枚小小的朱文红色方形印章。淡雅克制，绝无现代3D立体感或厚重油画高光。
```

---

## 10. 黄金时刻写实女性人像（同提示词 5 种子抽卡）

* **公共提示词**：

```text
电影感特写人像摄影，一位约22岁气质出众的东亚年轻女性站在黄昏黄金时刻的窗边，温暖的金色侧逆光洒在她的侧脸与蓬松微卷的黑茶色长发上，发丝边缘泛起柔和通透的金色轮廓光。她五官精致秀气、眉眼清澈温柔，嘴角带着极浅的自然笑意，白皙细腻的肌肤上可见柔和自然的健康光泽与真实微纹理，双颊透着淡淡粉晕，清亮有神的眼眸中映出窗户的柔光。她穿着柔软的米白色粗针织开衫，微凉晚风吹起耳侧几缕轻盈碎发，耳垂点缀着小巧的淡水珍珠耳钉。85mm f/1.4 中画幅胶片摄影质感，极浅景深，背景暖色调室内与翠绿植物虚化为奶油般的柔美光斑，空气感十足，色彩温润通透。
```

* **公共参数**：`1280×720` · `euler` / `simple` · `25 steps` · `cfg 3.0` · `cpu_resident`（热显存稳态约 `27.9 至 28.8 秒/张`）

### 黄金时刻写实女性人像（候选 1/5）（`seed 546261972`）

![黄金时刻写实女性人像（候选 1/5）](./samples/10_female_portrait_01.png)

### 黄金时刻写实女性人像（候选 2/5）（`seed 546261973`）

![黄金时刻写实女性人像（候选 2/5）](./samples/10_female_portrait_02.png)

### 黄金时刻写实女性人像（候选 3/5）（`seed 546261974`）

![黄金时刻写实女性人像（候选 3/5）](./samples/10_female_portrait_03.png)

### 黄金时刻写实女性人像（候选 4/5）（`seed 546261975`）

![黄金时刻写实女性人像（候选 4/5）](./samples/10_female_portrait_04.png)

### 黄金时刻写实女性人像（候选 5/5）（`seed 546261976`）

![黄金时刻写实女性人像（候选 5/5）](./samples/10_female_portrait_05.png)
