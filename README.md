# FLM 桌宠 · 自定义桌宠包制作

FL Studio Mobile（5.0.5 / 5.0.4 汉化客户端）里的「桌宠」可以换成你自己做的角色。
这份文档讲怎么做一个桌宠包（一个 `.zip`），以及怎么导进 FLM。

> 适配：**FLM 5.0.4 / 5.0.5 汉化客户端**，桌宠插件 **1.0.2（5.0.4）/ 1.0.3（5.0.5）**。
> 两个版本用的是同一套桌宠包格式，一个包可以同时在两边用。
> 插件入口：FLM 面板 → 顶部 tab「桌宠」。插件页最底下「查看桌宠的制作」会打开这个仓库。

## 一句话流程

1. 照下面的格式做一个文件夹：`pet.json` + 图片素材（`images/`；要多套动作再加 `clips/`）。
2. 把这个文件夹里的内容打成 **zip**（zip 打开后第一层就是 `pet.json` 和 `images/`）。
3. FLM → 面板 → 顶部 tab「桌宠」→ 点「导入」→ 选你的 zip。
4. 桌宠出现；在缩略图列表里点一下切换；长按可以看详情、导出、删除。

- 一个包可以带**多套动作**，面板的「动画」那一排胶囊会列出来，点哪套播哪套。
- 不做动画也行：只放一张 `idle.png` 就是静态桌宠。
- 用到的图片和音效只保存在本机插件数据目录，不上传、不联网。

## 目录结构

### 标准结构（单套动作）

```
我的桌宠.zip
├── pet.json                  ← 配置（必填）
├── images/                   ← 图片素材
│   ├── idle.png              ← 待机图（必填，或 idle.jpg）
│   ├── frame_1.png           ← 动画帧（可选）
│   ├── frame_2.png
│   ├── ...                   ← 想加几帧加几帧
│   ├── drag.png              ← 拖动时的静态图（可选）
│   ├── drag_1.png            ← 拖动时的动画帧（可选，有就优先于 drag.png）
│   ├── escape_1.png          ← 挣脱动画帧（可选）
│   └── ...
└── audio/
    └── escape.mp3            ← 挣脱音效（可选）
```

### 多套动作（可选）

```
我的桌宠.zip
├── pet.json
├── images/                   ← 待机 / 拖动 / 挣脱永远放这里（整个宠物共用）
│   ├── idle.png
│   ├── frame_1.png …         ← 第一套动作的帧
│   ├── drag.png
│   └── escape_1.png …
├── clips/
│   ├── wave/frame_1.png …    ← 第二套动作
│   ├── pulse/frame_1.png …   ← 第三套动作
│   └── ...
└── audio/escape.mp3
```

### 文件说明

| 文件 | 必填 | 作用 |
|---|---|---|
| `pet.json` | ✅ | 名字、作者、动画参数 |
| `images/idle.png` | 建议 | 待机图。没有它也行：有 `frame_1` 时用第一帧兜底（也支持 `idle.jpg`） |
| `images/frame_N.png` | 可选 | 动画帧，N 从 1 开始；有几张就几帧 |
| `images/drag.png` | 可选 | 拖住桌宠时显示的静态图 |
| `images/drag_N.png` | 可选 | 拖住时循环播放的帧（速度 `animation.dragFrameMs`，默认 110ms） |
| `images/escape_N.png` | 可选 | 用力拖久了触发「挣脱」时的动画帧 |
| `audio/escape.mp3` | 可选 | 挣脱音效（mp3 / ogg / m4a，放 `audio/` 下任意文件名都行） |
| `clips/<id>/frame_N.png` | 可选 | 第二套起的动作帧（见 [clips](#一个包带多套动作clips)） |
| `clips/<id>/idle.png` | 可选 | 这套动作自己的待机图（没有就用根上的 `idle.png`） |

**素材规则**（插件只认这些，其余文件会被忽略）：

- 图片：`png` / `jpg` / `jpeg` / `webp`；同编号多种格式时优先 png，其次 jpg、jpeg、webp。
- 音效：`mp3` / `ogg` / `m4a`。
- 帧号必须**从 1 开始连续**：缺了 `frame_3.png` 就只认到 `frame_2.png`（后面的不要）。
  `escape_N`、`drag_N` 同理。帧数上限 2000。
- 图片**不用是正方形**：桌宠会在「大小」方框里等比适配并居中（contain），不会被拉扁；非正方形四周自然是透明留白。
- 建议用 PNG 透明背景；图片越大越占内存（插件按需解码、只缓存正在播的那几帧）。
- 没有 `images/` 目录、图片直接放 zip 根的老包也认（会按老规矩归到 `images/`）。

## 三种常见做法

`pet.json` 里的 `type` 只是一个**显示用标签**（`static` / `frames` / `auto`），不参与运动计算；
桌宠怎么动由**素材**和**参数**决定：

| 做法 | 素材 | 写法 | 效果 |
|---|---|---|---|
| 静态 | 只要 `images/idle.png` | `"type": "static"` | 站着不动（除非你又写了呼吸/浮动/摇摆效果） |
| 逐帧动画（推荐） | `idle.png` + `frame_1..N.png` | `"type": "frames"` | 按拍子逐帧播放 |
| 单图自动飘 | 只要 `images/idle.png` | `"type": "auto"` + `animation.float` | 一张图上下飘、呼吸或摇摆 |

> 只想让一张图飘起来，真正起作用的是 `animation.float.amp`（见下面的效果对象），只写 `type: auto` 不会自己动。

## pet.json 逐字段详解

### 完整模板（一眼看全）

```json
{
  "name": "桌宠名字",
  "author": "作者名（可选）",
  "type": "frames",

  "animation": {
    "playFrames": 8,
    "beatsPerLoop": 2,
    "frameMs": 0,
    "loopMode": "forward",
    "bpmSync": false,
    "dragFrameMs": 110,
    "breathe": { "amp": 0, "periodMs": 800 },
    "float":   { "amp": 0, "periodMs": 1000 },
    "sway":    { "amp": 0, "periodMs": 1200 }
  },

  "escape": {
    "dragSec": 6,
    "durationSec": 0,
    "autoDuration": false,
    "loops": 1,
    "shake": { "amp": 0, "periodMs": 300 }
  }
}
```

### 顶层

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `name` | string | ✅ | 桌宠名字，显示在列表和面板里 |
| `author` | string | 可选 | 作者名，显示在桌宠详情里 |
| `type` | string | 可选 | `static` / `frames` / `auto`，只用于显示（默认 `frames`） |
| `animation` | object | 可选 | 普通动画参数（下面） |
| `escape` | object | 可选 | 挣脱动画与音效参数（下面） |
| `clips` | array | 可选 | 多套动作（下面） |

### `animation`（普通动画）

| 字段 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `playFrames` | number | = 实际帧数 | 一轮播放几个「播放位」。可以大于实际帧数：比如 3 张图设 12，会自动循环 4 遍。也兼容旧名 `frames` |
| `beatsPerLoop` | number | 2 | 一轮动画占几拍（**单位是拍**）。旧名 `barsPerLoop` 仍兼容 |
| `frameMs` | number | 0 | 每帧毫秒。填 0 = 按拍子走；填 >0 = 固定速度、不跟 BPM |
| `loopMode` | string | `forward` | `forward` 正放 / `reverse` 倒放 / `pingpong` 乒乓 / `random` 随机 |
| `expr` | string | `""` | 动画表达式；写了就以表达式为准（见 [docs/expr.md](docs/expr.md)） |
| `bpmSync` | boolean | `false` | 呼吸 / 浮动 / 摇摆是否跟 BPM 变速（以 120 BPM 为基准） |
| `dragFrameMs` | number | 110 | 拖动动画（`drag_N`）每帧毫秒；会限制在 40~1000，不跟 BPM |
| `breathe` | object | 无 | 呼吸缩放：`amp` 是百分比（0~30），`periodMs` 是周期 |
| `float` | object | 无 | 上下浮动：`amp` 是像素（0~60），`periodMs` 是周期 |
| `sway` | object | 无 | 左右摇摆：`amp` 是像素（0~60），`periodMs` 是周期 |

**拍位规则（哪一拍画哪一帧）**

```
B = beatsPerLoop      一轮占几拍（默认 2）
N = playFrames        一轮播几个播放位（默认 = 实际帧数）

第 n 个播放位从拍位 B * n / N 开始，持续 B / N 拍
取帧：phase = (拍位 mod B) / B
      idx   = floor(phase * N)
      再按 loopMode 映射成实际帧号
```

例：8 帧 + `beatsPerLoop: 2` + 128 BPM → 每拍 4 帧、每帧约 117ms，两拍一轮。

**`frameMs` 与拍子**

- `frameMs: 0`（默认）：跟工程 BPM 联动，BPM 越快动画越快。
- `frameMs: 100`：固定每帧 100ms（每秒 10 帧），完全不跟 BPM。

**`loopMode`**

| 值 | 效果 |
|---|---|
| `forward` | 正放：1→2→…→N，然后回 1 |
| `reverse` | 倒放：N→…→2→1 |
| `pingpong` | 乒乓：1→2→…→N→…→2→1（N=1 时等价正放） |
| `random` | 确定性的随机顺序：同一拍永远同一张图 |

**效果对象**（`breathe` / `float` / `sway`）

```json
"animation": {
  "breathe": { "amp": 5,  "periodMs": 800 },
  "float":   { "amp": 10, "periodMs": 1000 },
  "sway":    { "amp": 8,  "periodMs": 1200 },
  "bpmSync": true
}
```

- `breathe.amp`：呼吸缩放百分比，0 = 关；`float.amp` / `sway.amp`：像素幅度，0 = 关。
- `periodMs`：一个完整来回的毫秒数。
- `bpmSync: true`：三个效果的频率跟着 BPM 变（以 120 BPM 为基准）。
- 这三个效果与 `type` 无关，写了就生效。

### `escape`（挣脱动画）

拖住桌宠超过 `dragSec` 秒会触发「挣脱」：播放挣脱帧 + 抖动 + 音效。

| 字段 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `dragSec` | number | 6 | 拖多久触发挣脱（秒） |
| `durationSec` | number | 0 | 挣脱动画总时长（秒）；0 = 按 150ms/帧 × 帧数 |
| `autoDuration` | boolean | `false` | `true` = 挣脱动画时长跟随挣脱音效长度（没有音效时仍按默认） |
| `loops` | number | 1 | 挣脱动画循环几遍 |
| `shake` | object | 无 | 挣脱抖动：`amp` 像素（0~60），`periodMs` 周期 |

- 挣脱帧数 = `images/escape_1..N` 的个数（没有 `escape_N` 就没有挣脱帧，只剩音效/抖动）。
- 音效放在 `audio/` 目录，支持 mp3 / ogg / m4a；优先读 `audio/escape.mp3`，没有就取目录里第一个支持的音频文件。
- 不想做挣脱：删掉 `escape` 字段即可；只想保留音效/抖动就不放 `escape_N` 图。

### 拖动表现（`drag.png` / `drag_N.png`）

- 有 `images/drag_1..N.png`（连续编号）时，拖住桌宠期间按固定速度循环播放，速度由 `animation.dragFrameMs` 决定（默认 110ms/帧，不跟 BPM）。
- 没有 `drag_N` 但有 `drag.png` 时，拖住期间就显示这张静态图。
- 都没有就继续显示当前待机/动画图。

### 一个包带多套动作（`clips`）

一个包可以带好几套动作，面板上会出现「动画」一排胶囊，点哪套播哪套。
不写 `clips` 的包不受影响，就用 `images/frame_1..N` 那一套。

```json
{
  "name": "小团子",
  "animation": { "playFrames": 8, "beatsPerLoop": 2, "loopMode": "forward" },
  "clips": [
    { "id": "stepping", "name": "踏步", "dir": "images", "beatsPerLoop": 2 },
    { "id": "wave",     "name": "挥手", "dir": "clips/挥手", "beatsPerLoop": 2 },
    { "id": "pulse",    "name": "呼吸", "dir": "images", "beatsPerLoop": 1,
      "expr": "frame = mod(floor(beat * frames * 0.5), frames); s = abs(sin(t * 2.0)); scale = 1.0 + 0.18 * s; dy = -20.0 * s;" }
  ]
}
```

| 字段 | 说明 |
|---|---|
| `id` | 稳定标识（记住用户上次选的那套靠它；改名会让选择丢失）。不写时用目录名或 `c0`、`c1`… |
| `name` | 胶囊上显示的名字 |
| `dir` | 这套的帧图目录，相对包根；不写 = `clips/<id>`；目录不存在时回落到 `images/` |
| `playFrames` | 这套一轮播几个播放位；**不写 = 这套自己实际有几个 `frame_N.png`**（不继承顶层） |
| `beatsPerLoop` | 不写继承顶层 `animation.beatsPerLoop` |
| `frameMs` | 不写继承顶层 |
| `loopMode` | 不写继承顶层 |
| `expr` | 不写继承顶层；写成空字符串 `""` 表示这套不用表达式 |
| `thumb` | 可选缩略图路径（目前面板的动画胶囊只显示名字，可不写） |

几个要点：

- **各套帧数可以不同**：上例 8 / 8 / 8；每套按自己目录里实际有的帧数播。
- **待机图、拖动图、挣脱图、挣脱音效是整个宠物共用的**，永远放根 `images/`；每套也可以放自己的 `idle.png` 到它那个目录（没有就用根上的）。
- 两套只差速度 / 循环方式时，可以让它们指向**同一个 `dir`**（共用图片，不复制）。
- 只有一套动作时面板不显示胶囊（界面跟单动画包一样）；两套起才显示。
- 打包时别把目录结构拍平（每套都有自己的 `frame_1.png`，拍平会互相覆盖）。

## 动画表达式（进阶，可选）

不想写代码可以完全跳过这一节 —— 用上面的拍位 + 循环模式就够做踏步、挥手、跳跃等动作。
想让桌宠「完全按你的想法动」（比如只在播放时动、待机时轻轻呼吸、跟着拍子抖），在 `animation.expr`
（或某套 `clips[].expr`）里写一段表达式即可。

```json
"animation": {
  "beatsPerLoop": 2,
  "expr": "frame = floor(beat * 4) % 8; rot = sin(t * 2) * 8"
}
```

- **能读**：`beat`、`phase`、`bpm`、`playing`、`t`、`frames`、`size`、`framePrev`、`bar`、`beatInBar`、`beatsPerLoop`。
- **能写**：`frame`（帧号，0 基；-1 = 回落到按拍取帧）、`dx` `dy`（像素）、`rot`（度）、`scale`（1=原样）、`alpha`（0~1）。
- 语法像 C / Java / Python 的混合体，支持 `if/else`、`for`、`while`、`+=`、注释；函数有
  `sin cos tan abs min max floor ceil round sqrt pow exp log clamp lerp step smoothstep sign mod rand noise` 和常量 `pi`。
- 它是**沙箱方言**，不是真的 Python/JVM：没有字符串、没有文件/网络/反射，循环有步数预算，
  表达式长度上限 6000 字符；写坏了不会崩，这一帧回落到按拍取帧。

完整变量表、语法、函数、示例和报错说明：[docs/expr.md](docs/expr.md)。

## 制作步骤（手把手）

### 第 1 步：准备图片

- 用绘图软件（PS / 画图 / AI 工具…）画桌宠形象；**PNG 透明背景、正方形**最省事（非正方形也支持，会等比适配）。
- 动画帧：画几个不同姿态，命名 `frame_1.png`、`frame_2.png`…（想加几帧加几帧）。
- 待机图：复制一张最满意的作为 `idle.png`。
- 可选：拖动的 `drag.png` / `drag_1..N.png`、挣脱的 `escape_1..N.png`、挣脱音效 `audio/escape.mp3`。

### 第 2 步：写 pet.json

用记事本 / VSCode 新建 `pet.json`，直接抄下面「模板」改，别手打。
注意 JSON 严格：英文半角引号和逗号，**最后一个字段后面不能多逗号**。

### 第 3 步：组织目录

```
我的桌宠/
├── pet.json
├── images/
│   ├── idle.png
│   ├── frame_1.png
│   ├── frame_2.png
│   └── ...
└── audio/          ← 可选
    └── escape.mp3
```

### 第 4 步：打包成 zip

- **电脑（Windows）**：选中文件夹里的内容（`pet.json`、`images/`…）→ 右键 → 压缩为 zip。
- **电脑（macOS）**：选中内容 → 右键 → 压缩。
- **手机**：用 RAR / ZArchiver 等 App 压缩。
- zip 打开后**第一层最好就是 `pet.json` 和 `images/`**；把整个文件夹压进去也会被自动剥掉外面那层，但直接压内容最稳。
- 不要加密、不要分卷；zip 里放了 `.exe/.dll/.py/.js` 之类会被忽略。

### 第 5 步：导入

把 zip 放到手机存储里（默认从 `/sdcard/Download` 开始找）→ FLM → 面板 → 顶部 tab「桌宠」→
点「导入」→ 选你的 zip → 完成。桌宠会出现在缩略图列表里，点一下即可切换。

> 导入/导出大小限制：zip 总解压后 ≤ 96 MB、单个文件 ≤ 16 MB、条目 ≤ 3000；超出会拒绝。
> 同名桌宠重新导入会自动替换旧的（算「更新」，不会留两份）。

## 可直接抄的完整模板

### 模板 1：静态桌宠（只要一张图）

```json
{
  "name": "我的桌宠",
  "author": "我",
  "type": "static"
}
```

素材：`images/idle.png`。

### 模板 2：标准 8 帧动画（推荐）

```json
{
  "name": "我的小猫",
  "author": "小明",
  "type": "frames",
  "animation": {
    "playFrames": 8,
    "beatsPerLoop": 2,
    "frameMs": 0,
    "loopMode": "forward",
    "breathe": { "amp": 5,  "periodMs": 800 },
    "float":   { "amp": 10, "periodMs": 1000 },
    "sway":    { "amp": 6,  "periodMs": 1200 },
    "dragFrameMs": 110
  },
  "escape": {
    "dragSec": 6,
    "durationSec": 0,
    "autoDuration": true,
    "loops": 2,
    "shake": { "amp": 12, "periodMs": 250 }
  }
}
```

素材：`images/idle.png`、`images/frame_1..8.png`、可选 `images/drag.png`、`images/escape_1..6.png`、`audio/escape.mp3`。

### 模板 3：乒乓 + 效果跟 BPM

```json
{
  "name": "进阶小怪",
  "author": "小明",
  "type": "frames",
  "animation": {
    "playFrames": 12,
    "beatsPerLoop": 2,
    "loopMode": "pingpong",
    "bpmSync": true,
    "breathe": { "amp": 8,  "periodMs": 800 },
    "float":   { "amp": 15, "periodMs": 1000 },
    "sway":    { "amp": 12, "periodMs": 1200 }
  },
  "escape": {
    "dragSec": 3,
    "durationSec": 2,
    "loops": 2,
    "shake": { "amp": 20, "periodMs": 200 }
  }
}
```

### 模板 4：一个包多套动作

```json
{
  "name": "小团子",
  "author": "我",
  "type": "frames",
  "animation": { "playFrames": 8, "beatsPerLoop": 2, "loopMode": "forward" },
  "clips": [
    { "id": "stepping", "name": "踏步", "dir": "images" },
    { "id": "wave",     "name": "挥手", "dir": "clips/wave" },
    { "id": "pulse",    "name": "呼吸", "dir": "images", "beatsPerLoop": 1,
      "expr": "frame = mod(floor(beat * frames * 0.5), frames); s = abs(sin(t * 2.0)); scale = 1.0 + 0.18 * s; dy = -20.0 * s;" }
  ]
}
```

素材：`images/frame_1..8.png`、`clips/wave/frame_1..N.png`、`images/idle.png`。

### 想让一张图飘起来

```json
{
  "name": "会飘的气球",
  "author": "我",
  "type": "auto",
  "animation": {
    "float": { "amp": 15, "periodMs": 1000 },
    "breathe": { "amp": 4, "periodMs": 800 }
  }
}
```

素材：只要 `images/idle.png`。

## 常见问题

**Q：图片不是正方形可以吗？**
可以。桌宠会在方框里等比适配并居中，不会拉伸变形；非正方形四周是透明留白。

**Q：帧数比图片多会怎样？**
自动循环用已有帧补足：3 张图设 12 个播放位，就 3 张图轮流用 4 遍。

**Q：导入提示「没有 pet.json」？**
检查 zip 里第一层有没有 `pet.json`；若整个文件夹被压进去了也会自动剥一层，但别套太多层。

**Q：导入提示「缺少待机图」？**
放一张 `images/idle.png`（或 `idle.jpg`），或者至少放一个 `images/frame_1.png`。

**Q：导入提示「打不开这个压缩包（不是 zip？）」？**
只支持 zip；rar / 7z 请先转成 zip。

**Q：不想做挣脱动画？**
删掉 `escape` 字段，或只保留音效/抖动、不放 `escape_N.png`。

**Q：想让桌宠一直浮动？**
设置 `animation.float.amp` 为 10~20、`periodMs` 约 1000，再点面板里的「显示」/重新导入即可。

**Q：想让桌宠动得和音乐一样快？**
默认就是自动跟随工程 BPM 与拍位；面板里「跟随 BPM」关掉后才用手动 BPM。
`animation.bpmSync` 只管呼吸 / 浮动 / 摇摆这三个效果要不要随 BPM 变速。

**Q：拖一下就挣脱？**
把 `escape.dragSec` 设为 1。

**Q：重新导入同一个桌宠包，会变成两个吗？**
同名包（`pet.json` 的 `name` 相同）重新导入会自动替换旧的，不会留两份。

**Q：想在 FLM 5.0.4 和 5.0.5 上都用？**
同一个 zip 两个版本都认，直接各自导入即可。

**Q：能不能在桌宠包里放脚本 / 插件？**
不能。只认图片、音效和 `pet.json`；其余扩展名会被忽略。

**Q：最多能放几只？**
面板「数量」1~8 只；大小 120~700 px。位置可以自己拖，重启会记住。

## 示例

`examples/` 里有两套原创示例（可以直接打包成 zip 导入，`packages/` 里也放了打好的包）：

| 示例 | 内容 |
|---|---|
| `examples/小团子/` | 最简的单动画桌宠：`pet.json` + `idle.png` + 8 帧 `frame_N.png`；带拖动图和 4 帧挣脱 |
| `examples/小团子_多动作/` | 一个包三套动画：踏步（`images/`）、挥手（`clips/wave/`）、呼吸（共享 `images/` + 表达式） |

`packages/小团子.zip`、`packages/小团子_多动作.zip` 是打好的包，可以直接拖进 FLM 导入。

## 相关链接

- 桌宠插件：`flm.pet`（FLM 插件市场 → 桌宠）
- FLM 汉化版主页：[Xovaryn/FLM_zh-cn](https://github.com/Xovaryn/FLM_zh-cn)
- FLM 插件开发文档与示例：[Xovaryn/flm-plugin-sdk](https://github.com/Xovaryn/flm-plugin-sdk)
- 启动页写法：[Xovaryn/flm-splash](https://github.com/Xovaryn/flm-splash)

---

*这个仓库就是桌宠插件里「查看桌宠的制作」打开的地方；格式更新会同步写在这里。*
