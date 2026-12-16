# 深海快讯 · 科技新闻与发布速报

冰蓝底、清蓝字，居中的短标题两侧各有三根蓝青色信号短线。白底蓝灰细框收拢同一条消息的正文、图片与图注。延续[活力橙](theme-vibrant-orange.md)的分章方式，用细小的信号线呼应科技快讯的栏目感。

[手机预览](../assets/deep-sea-wire.png) · [完整排版示例](../examples/deep-sea-wire.html)

## 适用场景

| 场景 | 章节标题示例 | 配图重点 |
| --- | --- | --- |
| 发布会速报 | 新增了什么 → 快了多少 → 谁能先用 | 真机、同条件实测、开放范围 |
| 科技周报 | 首颗样片亮相 → 开发工具更新 → 新规落地 | 一条消息一框，每框标明来源 |
| 技术现场 | 第一次演示 → 换个环境再试 → 还有哪些限制 | 同一设备在两种环境下的表现 |

章节流按消息或问题分章，叙事流按现场进展分章。以作者观点和长段评论为主时，可选[科技蓝简报](theme-tech-blue.md)。

## Token

```
主色 primary   #2465C5
深青 strong    #08767E
边线 line      #C9DFF4
标题底 titleBg #E8F3FF
底线 rule      #95DDE4
图表底 chartBg #F1F7FF
辅色 accent    #18B7BC
正文 text      #35485D
次要 muted     #596D82
浅底 wash      #FFFFFF
作品底 canvas  #F8FBFF
```

## 版式

- 版首居中排栏目名和领域，12px 深青色，字距 2px，距主标题 12px。有明确日期时可用日期替换领域。
- 主标题 25px，章节标题 17px。两级均为清蓝字、700 字重、行高 1.45、字距 1px。冰蓝底随文字宽度收紧，内边距 5px 14px，底边 2px 浅青实线。标题独立用 richText，放在框外，上留 24px，下留 12px。长标题可折行，保持居中。
- 标题左右各留 10px，再放一组宽 15px 的信号短线。三根线宽 3px，从标题向外依次高 16、10、5px，颜色依次为蓝、青、浅蓝。两组镜像排列，与标题垂直居中。折行时只让中间的标题收窄。
- 导语先交代谁做了什么、影响谁。正文 15px，行高 1.9，字距 0.6px，左齐，首行不缩进，段距 10px。每框只挑一个关键数字或结论用深青色加粗。青色用于信号短线和图表重点条，浅底小字用深青。
- 结尾可用最后一框交代适用范围、未验证的问题或下一次更新时间。来源与图注紧跟对应材料，12px 次要色，居中。AI 声明独立无框。

## 章节容器

1. 确认服务支持普通 section 的 padding 和[原生边框](../references/components/section-border.md)后，外层用 `padding:0 10px;`，内层白底直角、1px 蓝灰实线。正文内边距 15px。整章共用一道框，不加阴影。
2. 配图、画布或滑图紧接正文，图注在框内另起一个 richText。接图时正文底部留 12px，图注用 `padding:8px 15px 15px;`。390px 屏宽下框内宽 368px，扣除两侧内边距后正文宽 338px。
3. 多张同场景照片可沿用[活力橙的横向滑图](theme-vibrant-orange.md#正文与横向滑图共框)，替换外框、背景及文字色。保留独立滑图外壳和 scroller 内唯一的宽 SVG。
4. 只支持边框时可用通栏框。未确认支持原生边框时按[兼容方案](../references/layout-combinations.md)在正文内层用 CSS 描边，独立保留画布、滑图与图注，说明无法共框。

## 标题与数据

```html
  <section data-type="richText" data-name="快了多少标题">
    <section style="padding:24px 10px 12px;text-align:center;">
      <section style="display:flex;justify-content:center;align-items:center;">
        <section style="display:flex;align-items:center;justify-content:space-between;flex:0 0 15px;margin-right:10px;">
          <section style="width:3px;height:5px;border-radius:2px;background-color:#ACD9FF;"></section>
          <section style="width:3px;height:10px;border-radius:2px;background-color:#18B7BC;"></section>
          <section style="width:3px;height:16px;border-radius:2px;background-color:#649DF1;"></section>
        </section>
        <section style="min-width:0;background-color:#E8F3FF;border-bottom:2px solid #95DDE4;padding:5px 14px;color:#2465C5;font-size:17px;line-height:1.45;letter-spacing:1px;font-weight:700;">
          <p style="margin:0;">快了多少</p>
        </section>
        <section style="display:flex;align-items:center;justify-content:space-between;flex:0 0 15px;margin-left:10px;">
          <section style="width:3px;height:16px;border-radius:2px;background-color:#649DF1;"></section>
          <section style="width:3px;height:10px;border-radius:2px;background-color:#18B7BC;"></section>
          <section style="width:3px;height:5px;border-radius:2px;background-color:#ACD9FF;"></section>
        </section>
      </section>
    </section>
  </section>
```

[示例第二框](../examples/deep-sea-wire.html)用浅蓝底横条对比同条件下的两组数据。条长从零起算，以较大值为 100%，基准组用浅蓝，重点组用青色。深灰蓝字直接标出数值和单位，图下注明比较条件。只有定性描述时保留正文即可。示例数据为虚构，正式稿按来源替换数值并重算条长。

## 挑图气质

- styleAnchor：科技新闻摄影，冷灰环境中的设备细节、演示现场与真实界面，少量青色指示灯
- lightingHint：中性柔光保留金属纹理，屏幕高光不过曝，界面保持原色
