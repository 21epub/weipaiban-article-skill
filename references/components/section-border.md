# 原生区块边框

用于把多块标题、图、正文归为一组。只包同一件事。整篇按主题沿用一种描边，已有底色或分割足够清晰时留空。需要阴影、单侧线或外边距的单块卡片，保留主题原有 richText CSS。

仅当目标服务已支持 1.5 原生布局时使用。普通流式 section（含根）及 columns 可写，通常不要给整篇作品加框。不要给 richText 标签本身、轮播或交互外壳加这些属性。原生外壳放在 richText **外面**。

| 属性 | 值 |
| --- | --- |
| data-border-width | 非负 px 数值，0 不绘制。主题一般 1 或 2 |
| data-border-color | 主题描边，hex、rgb 或 rgba，透明度写在颜色里 |
| data-border-style | solid 实线、dashed 虚线、dotted 点线 |
| data-corner-radius / data-background | 外框圆角、底色，沿用原有属性 |

三项边框属性全省略时无边框。写任意一项则其余默认 1、#000000、solid。创作时显式填主题线宽和颜色，不借默认黑色替代主题色。单侧引用线、关键词下划线仍在 richText 内写 CSS。卡片内留白放在正文内层，勿重复描边。

## 活页公告的虚线票券

```html
<section data-name="07 入场须知" data-border-width="1" data-border-color="#1E5C56" data-border-style="dashed" data-corner-radius="4" data-background="#E7F0EE">
  <section data-type="richText" data-name="07 时间地点">
    <section style="padding:16px;color:#1E5C56;font-size:16px;line-height:1.8;">
      <b>周六 09:00 · 图书馆南门</b>
      <p style="margin:6px 0 0;color:#3F3F3F;">带上借阅证和一本想交换的书。</p>
    </section>
  </section>
</section>
```

未确认服务支持时，单卡将背景、圆角与 border:1px dashed #1E5C56 写在上述 richText 内层 section 的 style，去掉原生外框。多块组合拆回相邻的原有流式块，保留交互和图注。示例见 [活动卡](../../examples/border-card.html)。


## 章节正文与交互共框

把标题放在框外。外层普通 section 用 `style="padding:0 10px;"` 负责左右留白，里面再用带原生边框的普通 section 包住正文 richText、横向滑图外壳或普通 SVG、图注 richText。滑动层仍只放一块宽画布。不要把交互嵌入 richText。见[活力橙的留白与宽度计算](../../themes/theme-vibrant-orange.md#章节容器)和[完整示例](../../examples/vibrant-orange.html)。


## 普通 section 的内边距

仅在已部署内边距解析的转换器使用。普通流式 section（含根）支持内联 `padding`、`padding-top/right/bottom/left`，以及 `data-padding` 和对应的四个单侧属性。取非负像素数，可带 px。简写按 CSS 的 1–4 值规则展开。内联样式按声明顺序应用，随后依次应用 data-padding 和单侧 data 属性。不要把百分比、em 或 calc() 传给此接口。

普通 section 的内边距与边框分别计入内容尺寸。不要用同色或透明边框模拟内边距。columns、交互外壳与 richText 标签本身不使用这组属性。需要包住它们时把内边距写在外层普通 section，富文本内部的 CSS 不受影响。
