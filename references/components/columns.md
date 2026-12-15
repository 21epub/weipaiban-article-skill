# 可编辑分栏

在同一屏比较照片、并列细节，或用一张主图带两张特写。只在确认目标服务支持 1.5 原生布局后使用。[组合指南](../layout-combinations.md) 提供旧接口写法。正文、短句对照、数据卡仍在 richText 内用 flex。

```html
<section data-type="columns" data-name="04 山与海" data-preset="左1右2" data-gap="6" data-cell-radius="4" data-fit="cover">
  <image href="{主图.src}" width="192" height="390"></image>
  <image href="{上图.src}" width="192" height="192"></image>
  <image href="{下图.src}" width="192" height="192"></image>
</section>
```

| data-preset 必填，逐字使用 | 格数和顺序 |
| --- | --- |
| 二分栏、三分栏、四分栏、五分栏 | 2、3、4、5，从左到右 |
| 四宫格、九宫格 | 4、9，先行后列，每行从左到右 |
| 左1右2、左2右1 | 3，先左列从上到下，再右列从上到下 |
| 1:2、2:1、1:3、3:1、1:4、4:1 | 2，按比例分宽，使用半角冒号 |
| 1:2:1、1:3:1、1:3:3、3:3:1 | 3，按比例分宽 |

- 默认锁定，可在编辑器调比例、解锁。data-gap 为 0–32，data-cell-radius 为 0–64，均默认 0。外框可另加[边框](section-border.md)和 data-corner-radius。格内图片统一用 data-fit，默认 cover，保留完整主体用 contain。
- 格数严格匹配。每格仅一个成对闭合的 image（href 用素材 src）或普通 svg，均写正 width、height。不要包行列 section，不用 img、richText、裸文本、交互、宽画布。普通 svg 按格子宽高比构图，保留原画布内容；图文 SVG 照计原配额。图注另起相邻 richText。
- 格子之外，四宫格、九宫格分别多计 2、3 行节点，左右拼图多计 1 列节点。总元素仍 ≤300，原生分栏自身也计 1 个。普通 section 与分栏的流式嵌套不超过 5 层。
- 先检查同组素材各不重复且关键主体裁后可见。数量不足就换小预设，只有一张用常规单图。保留用户明确指定的图片和占位要求。四、五分栏及窄侧栏只放轮廓清晰的图，避免文字、二维码和细节密集的图。

## 计算素材目标尺寸

W 是 390 逐层减去外壳和本层左右边框后的内容宽度，g 是间距。计算过程保留小数，给 OSS 的目标尺寸最后四舍五入为正整数。

- 等分或比例一排 n 格，各格宽为 (W − (n−1)g) × 本格权重 / 权重总和，高均为 W/n。例：W=390、g=6、1:2 得 128×195、256×195。
- 宫格每行 n 格，边长 (W − (n−1)g)/n。例：左右各 1px 边框、g=8 的四宫格，每格 190×190。
- 左右拼图列宽 (W−g)/2，大格高 W，小格高 (W−g)/2。
- 画布用自身坐标尺寸。图片 width / height 对应素材处理后的实际宽高，最终格子大小由编辑器计算。完整例子见 [拼图](../../examples/split-gallery.html)、[宫格](../../examples/grid-gallery.html)。
