# 科技蓝简报 · 冷调评论长文

深蓝灰正文、科技蓝编号块、居中浅蓝金句。极简单栏，无卡片无阴影。适合以观点停顿带动的长文。建议语法：章节流、叙事流。

全篇靠字号、加粗、浅底停顿和章节下的通栏细线分层。不要渐变短线，不要栏目色条。

## Token

```
主色 primary     #1B5FA8
辅色 accent      #00A2C7
正文 text        #34495E
次要 muted       #7A8699
图注 caption     #96A0AF
线   line        #E4E7EB
浅底 wash        #EAF3FC
作品底 canvas    #FBFDFE
```

主色只用于章节编号块、列表圆点、版首可选的 2px 通栏线。章节标题文字保持正文色，不用主色铺标题。辅色只用于三级小标题和引用左边线。不要第三种彩色，不要暖色。

正文用 `#34495E`，不用纯黑。作品底用 `#FBFDFE`，不用纯白。编号块上的数字用作品底色 `#FBFDFE`，看起来是白字；不要写 `#FFF` / `#FFFFFF`。

分割线只用 `#E4E7EB`。不要再引入另一条灰线。

段距 `0.8em`（14px 下约 11px），落在通用表 8–12px 内，不要改成 18px。章节前 28px，用来断开章节。金句和引用前后 18px，是停顿，不是段距。

## 形态（一篇一套）

- **版首**：不写大标题。文章标题由微信原生头部承担。顶部一行题图（内容宽 100%、圆角 6px）。紧接一行居中灰色小字「全文约 X 字 ｜ 预计阅读 Y 分钟」（12px / `#7A8699` / 字距 0.5px）。可选一条 2px 主色通栏线，放在题图上方。没有栏目小标。
- **金句高亮**：居中、加粗、浅蓝底。用行内 `span`（`display:inline-block`），不要拉成通栏卡片。`background-color:#EAF3FC`，`padding:8px 12px`，`14px / 700 / #34495E`。段距前后各 18px。这是正文里唯一的停顿底。
- **章节标题**：单行「科技蓝数字块 + 标题」。数字块 `background:#1B5FA8; color:#FBFDFE; font-size:13px; font-weight:700; padding:2px 6px; display:inline-block`，文字是 `01.` 这种带点编号。标题 `18px / 700 / #34495E / line-height 1.4 / 左齐`。数字块和标题都 `vertical-align:middle`。标题行下方 10px 一条通栏线 `height:1px; background:#E4E7EB`。章节前留 28px。不要编号胶囊圆角，不要左竖条。
- **三级小标题**：左齐，`16px / 700 / #00A2C7`，上 22px 下 8px。不加竖条、不加底。辅色只出现在字上。
- **正文**：`14px / line-height 2 / #34495E / 左对齐 / 段距 0.8em`。左右页边距 10px。关键判断用 `<b>` 加粗，不换色。
- **引用**：浅蓝底 `background-color:#EAF3FC` + `border-left:3px solid #00A2C7`，`border-radius:0 6px 6px 0`，文字 `14px / line-height 2 / #34495E`，内边距 `12px 16px`，前后 18px，无阴影。引用复用金句的同一浅底，不再另做卡片。
- **列表**：正文同款 14px / 行距 2。项目符号用主色圆点或主色序号，不加底色。
- **图片**：文中图居中，宽 92%，`border-radius:6px`，无描边无阴影。图注 12px / `#96A0AF` / 居中，图下 10px。全篇图注居中。版首题图用内容宽 100%，圆角仍是 6px。
- **分割**：通栏细线。章节标题下 1px `#E4E7EB` 是全文主分割，每章重复。版首那条 2px 主色线可以留，也可以去掉；去掉后版首只剩题图和阅读提示。不要渐变，不要色条，不要装饰分隔符。
- **结尾**：一句收束居中加粗（正文色），下面一行 12px 灰色小字，无框无底。
- **圆角**：图片 6px、引用右侧 6px。全篇只有这两处。图文 SVG 主图圆角跟图片，用 6px。
- **下划线**：不用。强调只用加粗和金句浅底。
- **不要**：`font-family`、`transform`、`backdrop-filter`、`text-shadow`、`box-shadow`。

## 流式组合建议

保持单栏与原有图宽、6px 图片圆角。不开分栏或整卡边框。

## 写法参考

版首（可选主色细线 + 题图 + 阅读提示）：

```html
<section style="padding:0 10px;">
  <section style="width:100%;height:2px;background:#1B5FA8;margin:0 0 14px;"></section>
  <section style="text-align:center;line-height:0;"><img src="{src}" style="display:block;width:100%;max-width:100%;border-radius:6px;" /></section>
  <p style="margin:14px 0 0;font-size:12px;color:#7A8699;text-align:center;letter-spacing:0.5px;">全文约 1800 字 ｜ 预计阅读 5 分钟</p>
</section>
```

金句高亮（居中加粗 + 浅蓝底）：

```html
<p style="margin:18px 0;text-align:center;"><span style="display:inline-block;padding:8px 12px;background-color:#EAF3FC;font-size:14px;font-weight:700;color:#34495E;">把一句关键判断单独提出来，让读者停一下。</span></p>
```

章节标题（科技蓝数字块 + 标题 + 通栏细线）：

```html
<section style="margin:28px 0 0;padding:0 10px;">
  <p style="margin:0;font-size:18px;line-height:1.4;color:#34495E;">
    <span style="display:inline-block;background:#1B5FA8;color:#FBFDFE;font-size:13px;font-weight:700;padding:2px 6px;vertical-align:middle;">01.</span>
    <strong style="font-size:18px;font-weight:700;vertical-align:middle;">先把这一节的判断写清楚</strong>
  </p>
  <section style="margin-top:10px;width:100%;height:1px;background:#E4E7EB;"></section>
</section>
```

三级小标题 + 正文：

```html
<section style="padding:0 10px;">
  <p style="margin:22px 0 8px;font-size:16px;font-weight:700;color:#00A2C7;line-height:1.4;">这一层在讲什么</p>
  <p style="margin:0.8em 0;font-size:14px;line-height:2;color:#34495E;text-align:left;">段落里关键判断<b>只加粗、不换色</b>。</p>
</section>
```

列表（主色圆点，无底）：

```html
<section style="padding:0 10px;">
  <p style="margin:0.8em 0;font-size:14px;line-height:2;color:#34495E;text-align:left;"><span style="color:#1B5FA8;font-weight:700;">·</span> 第一条，写成完整的一句</p>
  <p style="margin:0.8em 0;font-size:14px;line-height:2;color:#34495E;text-align:left;"><span style="color:#1B5FA8;font-weight:700;">·</span> 第二条，仍然不加底色</p>
</section>
```

图片 + 图注（92% 居中、6px 圆角）：

```html
<section style="padding:6px 10px 0;">
  <section style="text-align:center;line-height:0;">
    <img src="{src}" style="display:block;width:92%;margin:0 auto;border-radius:6px;" />
  </section>
  <p style="margin:10px 0 0;font-size:12px;line-height:1.6;color:#96A0AF;text-align:center;">图注写在图下，说明这张图对应哪一处判断</p>
</section>
```

引用（浅蓝底 + 3px 青线 + 右侧圆角）：

```html
<section style="padding:0 10px;">
  <blockquote style="margin:18px 0;padding:12px 16px;background-color:#EAF3FC;border-left:3px solid #00A2C7;border-radius:0 6px 6px 0;font-size:14px;line-height:2;color:#34495E;">把一段原话或判断单独提出来。</blockquote>
</section>
```

结尾（居中加粗 + 一行灰字）：

```html
<section style="padding:0 10px 24px;">
  <p style="margin:28px 0 6px;font-size:14px;font-weight:700;line-height:2;color:#34495E;text-align:center;">用一句话收住全文。</p>
  <p style="margin:0;font-size:12px;line-height:1.9;color:#7A8699;text-align:center;">补充说明写在这里</p>
</section>
```

## 适配场景

深度评论、行业复盘、方法长文、财经观察，以及以金句停顿带动、文字量大、截图只作点缀的长文。冷调的工具教程复盘可以用本主题。

纯界面教程、科技产品拆解、SaaS 功能说明用 `blue-marker`。案例拆解、营销复盘、操作教程用 `red-marker`。深度报道、人物专访、品牌故事、财经深度用 `editorial-serif`。时评和剪报用 `newsprint`。暖调手账用 `collage-journal`。深底电竞用 `cyber-dark`。

## 挑图气质

- styleAnchor：冷调科技界面与信息图，蓝灰色系，近白微蓝底，信息密度偏高，克制留白
- lightingHint：冷色柔光，界面原色直出，不加暖色滤镜
