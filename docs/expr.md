# 动画表达式参考（`animation.expr`）

表达式可以完全接管桌宠的「画哪一帧、怎么动」。写在 `pet.json` 的 `animation.expr`（整个包默认），
或者某一套动作的 `clips[].expr`（只覆盖那一套）。

- 不写表达式：按「拍位 → 帧」规则取帧，再应用呼吸 / 浮动 / 摇摆效果。
- 写了表达式：`frame`、`dx`、`dy`、`rot`、`scale`、`alpha` 由表达式算；没写的变量沿用默认值。
- 表达式是**沙箱方言**，不是真的 Python / JVM：没有字符串、没有文件 / 网络 / 反射。

## 能读的变量

| 变量 | 含义 |
|---|---|
| `beat` | 绝对拍位（跟音乐走；暂停时不动） |
| `phase` | 0~1，当前在一轮动画里的位置 |
| `bpm` | 速度（读不到时按 120） |
| `playing` | 1 = 引擎在播，0 = 停 |
| `t` | 桌宠自己跑的秒数（**不受暂停影响**，做待机小动作很有用） |
| `frames` | 这个桌宠实际有几帧（`frame_N` 的个数） |
| `size` | 当前显示边长（像素） |
| `framePrev` | 上一帧的帧号（0 基） |
| `bar` | 第几小节（按 4 拍一小节：`floor(beat / 4)`） |
| `beatInBar` | 小节内第几拍（0~4） |
| `beatsPerLoop` | 当前这套动作一轮占几拍 |

## 能写的变量

| 变量 | 含义 |
|---|---|
| `frame` | 帧号，0 基；写 `< 0`（常用 `-1`）表示「这一帧回落到按拍取帧」 |
| `dx` / `dy` | 像素偏移（右 / 下为正） |
| `rot` | 旋转角度（度） |
| `scale` | 缩放，1 = 原样 |
| `alpha` | 不透明度，0~1 |

没写的变量保持默认（`dx=dy=rot=0`、`scale=1`、`alpha=1`、`frame=-1` 即按拍取帧）。

## 语法

三种方言写法都认，可以混着用：

```c
// C / Java 风格
if (beat % 1 < 0.5) { frame = 1; } else { frame = 2; }
for (i = 0; i < 8; i++) { tmp += i; }
let k = 2.5; k += 1; k--;
```

```python
# Python 风格
frame = 1 if beat % 1 < 0.5 else 2
x = 2 and 3
y = not 0
```

- 语句用 `;` 或换行分隔；`//` 和 `#` 都是注释。
- 支持 `if / else`、`for`、`while`、`+ - * / %`、比较、`&& || !`（以及 `and or not`）、`?:`、
  `+= -= *= /=`、`++ --`、`let / var` 声明（也可以直接赋值）。
- 数字都是双精度浮点；`true` 是 1，`false` 是 0。

## 函数与常量

| 分类 | 可用的名字 |
|---|---|
| 三角 | `sin cos tan asin acos atan atan2` |
| 取整 | `floor ceil round` |
| 幂与根 | `pow exp log log2 sqrt` |
| 极值 | `min max clamp` |
| 插值/阶跃 | `lerp step smoothstep` |
| 符号/取模 | `sign mod` |
| 随机/噪声 | `rand noise` |
| 常量 | `pi`（也可写 `PI`） |

- `pow(a, b)`（b 缺省 2）、`min/max` 可传多个参数、`clamp(x, lo, hi)`（默认 0~1）、
  `lerp(a, b, t)`、`step(edge, x)`（x ≥ edge 返回 1）、`smoothstep(lo, hi, x)`。
- `mod(a, b)` 结果永远非负（`mod(-1, 8) = 7`）。
- `rand(seed)` 是**确定性**伪随机：同一个 seed 永远同一个结果（不会每帧乱跳）。
- `noise(x)` 是平滑噪声：相邻 x 之间连续变化，适合做轻微抖动/漂浮。

## 例子（直接抄）

| 想要 | 表达式 |
|---|---|
| 每拍 4 帧、循环 | `frame = floor(beat * 4) % 8` |
| 只在换拍时切帧 | `frame = floor(beat) % 8` |
| 反着放 | `frame = 7 - floor(beat * 4) % 8` |
| 跟着拍子抖 | `frame = floor(beat * 8) % 8; dy = sin(beat * 6.283) * 4` |
| 没事干的时候慢慢晃 | `dx = sin(t * 1.5) * 6; frame = 0` |
| 只在播放时动，停了就定格 | `frame = playing ? floor(beat * 4) % 8 : 0` |
| 一整套呼吸（缩放 + 上浮） | `frame = mod(floor(beat * frames * 0.5), frames); s = abs(sin(t * 2.0)); scale = 1.0 + 0.18 * s; dy = -20.0 * s;` |
| 待机轻轻呼吸，播放才全幅 | `s = abs(sin(t * 2.0)); if (playing == 0) { s = s * 0.3; } scale = 1.0 + 0.08 * s;` |
| 按小节换表情（每 4 拍切一帧） | `frame = floor(bar) % frames` |

> `frames` 是实际帧数。表达式里 `dx`/`dy`/`rot`/`scale`/`alpha` 的初始值来自呼吸 / 浮动 / 摇摆效果；表达式写哪个变量就覆盖哪个，没写的保留效果值。

## 限制与出错行为

- 表达式长度上限 **6000 字符**；一次求值最多 **12000 步**（每条指令算一步），超了当帧放弃。
- 运行期出错（比如除以 0、步数超预算）**不会停动画**：这一帧回落到按拍取帧，下一帧继续。
- 语法错误会在保存/校验时直接报位置（「这里缺一个值，实际是 …（位置 N）」）；写进 `pet.json` 的表达式
  如果没有经过面板校验，出错时同样只是回落，不会崩。
- 表达式在**工程停止时也会运行**（`playing = 0`），所以待机动作是包说了算：
  - 待机完全静止：`if (playing == 0) { scale = 1; dy = 0; }`
  - 待机小幅呼吸：`if (playing == 0) { s = s * 0.3; }`
  - 待机也全幅：什么都不判断
- `t` 是桌宠自己的秒数，不受暂停影响；`beat` 在暂停时不动。
- `frames` 是实际帧数（不是 `playFrames`）；想按播放位数循环就用 `mod(..., frames)` 或 `beatsPerLoop`。
- 待机时如果表达式算出来的变换和上一帧一样，不会重绘（不会白烧 CPU）。

## 在 `clips` 里用表达式

每套动作可以有自己的 `expr`：

```json
"clips": [
  { "id": "idle", "name": "待机", "dir": "images", "expr": "frame = 0; s = abs(sin(t * 1.5)); scale = 1.0 + 0.03 * s;" },
  { "id": "dance", "name": "跳舞", "dir": "images", "beatsPerLoop": 2,
    "expr": "frame = floor(beat * 4) % frames; dy = sin(beat * 6.283) * 6;" }
]
```

- 某套写了 `expr` 就只管那一套；没写就继承顶层 `animation.expr`。
- 写成空字符串 `""` 表示这套**不用**表达式（回落按拍取帧），不会残留上一套的效果。
- 表达式里的 `frames` 是**这套目录里实际帧数**；`beatsPerLoop` 是这套自己的每轮拍数。
