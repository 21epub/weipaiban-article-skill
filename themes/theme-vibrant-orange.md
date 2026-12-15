# 活力橙 · 精彩活动特刊

橙底白字短标题居中，正文、配图、滑图与图注共用章节细红框。适合把一次活动写成几个精彩瞬间，也适合跟着一个人或一支队伍讲完整段经历。

## 适用场景

| 场景 | 章节标题示例 | 配图重点 |
| --- | --- | --- |
| 校运会、球赛、城市马拉松 | 起跑前一分钟 → 最后的弯道 → 终点见 | 选手动作、场边助威、冲线瞬间 |
| 企业团建、亲子闯关、社区趣味赛 | 临时组队 → 最难的一关 → 全员通关 | 分工协作、道具特写、通关合影 |
| 技能大赛、创意竞赛、成果展示 | 第一次试做 → 现场演示 → 作品亮相 | 操作细节、台上互动、成品近景 |

章节流按项目或环节分框，同一环节的多张照片可横滑。叙事流跟随参与者的视角，在关键转折处分章。若稿件主要是社团招新、报名条件和日程清单，可优先看[青春校园](theme-campus-board.md)。

## Token

```
主色 primary   #F7623A
深色 strong    #C53D1D
边线 line      #EF4232
反白 inverse   #FFFFFF
辅色 accent    #FFDA68
正文 text      #403A36
次要 muted     #796B63
浅底 wash      #FFFDFC
作品底 canvas  #FFFAF2
```

## 版式

- 版首栏目名居中，12px 深橘色。主标题 25px，章节标题 17px，字重 700，字距 1.5px。两级标题都用居中的橙底白字，底色只包住标题，内边距 4px 16px，底边 3px 实线。标题下留 12px，章节间距 24px。
- 赛事和颁奖稿的标题左上放流星、右下放奖杯。无评奖的活动可只在左上保留流星，右侧留等宽空位，确保标题居中。两端等宽，主标题用 34px，章节用 28px，各向标题内收 8px。沿用[校运会示例](../examples/vibrant-orange.html)中的透明图。长标题允许居中折行。不要加前置序号或通栏分割线。
- 标题在框外，单独用 richText。导语、各章和结束语各用一组普通 section。结束语居中加粗，深橘色。AI 声明独立无框。
- 正文 15px，行高 2，字距 1.2px，两端对齐，首行缩进 2em，段距 10px。图注居中，12px 次要色。

## 章节容器

确认服务支持普通 section 的 padding 和[原生边框](../references/components/section-border.md)后，按下列顺序排。完整标题和图文见[校运会示例](../examples/vibrant-orange.html)。

1. 外层普通 section 用 `style="padding:0 10px;"` 提供左右各 10px 留白。只在内层画边框。标题块单独控制上下间距。
2. 内层普通 section 用 1px 红色实线、浅底、直角。正文、画布、滑图外壳或轮播、图注按阅读顺序放在里面。不要把整章塞进 richText，也不要给每个子块重复描边。
3. 正文内层留白 15px，接滑图时底部留 12px。图注单列在滑图外壳之后、红框闭合之前。普通 SVG 可直接作为正文的同级节点。横向滑图保留自己的外壳，宽 SVG 是 scroller 唯一子节点。
4. 390px 设计宽度减去两侧留白和红框后，框内剩 368px。下例用两张 306 × 204 的图，间隔 10px，首尾各 15px，合计 652px。首屏露出第二张图的一部分。按实际屏宽检查滑动和框线。
5. 仅支持原生边框的旧服务可保留通栏内容框，说明缺少外侧留白。不要用同色边框代替 padding。未确认原生边框支持时按[兼容方案](../references/layout-combinations.md)只给正文内层加 CSS 边框，保留独立滑图、画布和图注，并说明无法共框。

## 正文与横向滑图共框

```html
  <section data-name="04-2 接棒留白" style="padding:0 10px;">
    <section data-name="04-2 接棒内容框" data-border-width="1" data-border-color="#EF4232" data-border-style="solid" data-background="#FFFDFC">
      <section data-type="richText" data-name="04-2 接棒正文">
        <section style="padding:15px 15px 12px;color:#403A36;font-size:15px;letter-spacing:1.2px;line-height:2;text-align:justify;">
          <p style="margin:0 0 0;text-indent:2em;">先听到的是一个破了音的“预备——”。紧接着，我的名字从看台上滚下来，平时说话最轻的班长，这回举着纸喇叭，喊得比谁都响。</p>
          <p style="margin:10px 0 0;text-indent:2em;">她踩到标记，我起跑，向后伸出手。掌心轻轻一沉，那根黄棒就到了我手里。</p>
        </section>
      </section>
      <section data-name="04 跑道与看台">
        <section data-type="scroller" data-scroll-direction="horizontal" height="204">
          <svg data-max-width="none" width="652" height="204" data-name="从接力区到看台">
            <image href="https://svg-cdn.creatby.com/0/0cea84991a31d431607dc3f176b21c037749ab88.jpg?x-oss-process=image/resize,m_lfit,w_1080,h_720" x="15" y="0" width="306" height="204" data-fit="cover"></image>
            <image href="https://svg-cdn.creatby.com/0/f2fab9dfcf21d19e7808e78e50ec91a068db36b2.jpg?x-oss-process=image/resize,m_lfit,w_1080,h_720" x="331" y="0" width="306" height="204" data-fit="cover"></image>
          </svg>
        </section>
      </section>
      <section data-type="richText" data-name="04 图注">
        <section style="padding:8px 15px 15px;line-height:1.6;">
          <p style="margin:0;text-align:center;font-size:12px;color:#796B63;">← 向左滑，看看是谁喊得最响</p>
        </section>
      </section>
    </section>
  </section>
```

## 挑图气质

- styleAnchor：活动现场抓拍，突出人物动作、团队互动和成果细节，橘红与明黄点缀
- lightingHint：户外用晴日侧光，室内选人物和作品清晰的明亮画面
