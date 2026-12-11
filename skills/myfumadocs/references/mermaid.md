# Mermaid 图表写作规范

为 Markdown／MDX 选图、写图和审图。**先确定图必须说明什么，再选语法和布局。** 找不到需要展示的关系、顺序或数据，就用正文或小表格；不要为“有图”把段落搬进节点。

## 1. 先选图，不要一律用流程图

| 要表达的内容 | 优先选择 | 审查重点 |
| --- | --- | --- |
| 算法步骤、判断、异常分支 | `flowchart` | 边上的条件完整，循环有回边和退出路径 |
| 树、字段、内存分区、固定摆位的结构 | `block-beta`；简单树可用 `flowchart TD` | 同层要同高；左／右孩子、相邻块、端口方向不能靠自动布局猜 |
| 参与方之间按时间收发消息 | `sequenceDiagram` | 从上往下读时间；明确请求、响应和参与方 |
| 单个对象随事件发生状态变化 | `stateDiagram-v2` | 框写状态，箭头写事件；区分初始、终止及异常路径 |
| 数据表关系；类和接口 | `erDiagram`；`classDiagram` | 写清基数、继承／依赖方向，不用类图冒充数据表 |
| 云服务的分组、端口和拓扑 | `architecture-beta`；兼容性不足改用带子图的 `flowchart` | 画逻辑连接，不把部署拓扑当请求时序 |
| 报头或指令字位段 | `packet-beta` | 位号、位宽和保留位与来源一致；非等比例示意要注明 |
| 趋势、数值比较；总体构成 | `xychart-beta`；少分类时才用 `pie` | 标注单位、统计口径、分类和真实数值；线图需要自然顺序 |
| 事件回顾；有工期的计划；分支历史 | `timeline`；`gantt`；`gitGraph` | 分清事件与工期，明确日期、依赖或合并关系 |
| 知识层级和脑图 | `mindmap`；Study Docs 交互脑图按 [自定义组件](custom-components.md) 使用 Markmap | 两套语法不能混用；概念的归类不等于因果关系 |

## 2. 读得清，比“画得复杂”重要

1. **先列节点和连线。** 每个节点一个动作、状态或结构；用短标签。实线、虚线、单向和双向一旦有不同含义，就加图注。带权图写权值，树和链表保留指针方向；从原图重绘时逐条比对，不能为了美观删边或新增关系。
2. **左右和上下都试一下。** 分支多的 `TD` 常被横向撑宽，短链、双列或宽树可试 `LR`；长线性流程、时序与逐层结构通常更适合上下。树的左／右位置有语义时，不要为了变窄旋转成让人误解的图。多个独立主题按子任务拆开，保留共同的入口或图注。
3. **从内容下手，再调间距。** 先去掉标签中的重复措辞，将长标签在语义边界换行；只有目标渲染器支持才用 `<br/>`。需要时再用图级配置微调 `nodeSpacing`、`rankSpacing`、`padding`；不要用全局 CSS 或强缩字号掩盖过宽的图。局部配置优先用 Mermaid 围栏内的 YAML frontmatter；旧端只支持 `%%{init: …}%%` 时按实测使用，不把两套同时写进一张图。
4. **节点 ID 与显示文本分开。** ID 用简短 ASCII 字母开头，例如 `check`、`leaf1`；中文、括号、尖括号等标签尽量用双引号，尖括号不确定时写中文或数学符号 `≤`。避免保留字（如流程图中的小写 `end`）。不要假设数学公式插件会处理 Mermaid 围栏内部文本。
5. **不只靠颜色。** 分组、线型和文字应在浅色与深色主题下都能辨别；关键结论在正文再写一句。目标端支持时可补 `accTitle`、`accDescr`；不能用图替代正文唯一的题干、公式、表格或可检索答案。

## 3. 可复制的写法

每个示例都按目标文档的 Markdown 写法提供：在三反引号后标明 `mermaid`，一张图一个围栏。代码只是例子，不要无理由原样搬入不相干的文档。

### 流程图：判断的两个出口写全

~~~mdx
```mermaid
flowchart TD
    start["读取虚拟地址"] --> check{"TLB 命中？"}
    check -->|是| frame["取页框号"]
    check -->|否| lookup["查询页表"]
    lookup --> present{"页面在主存？"}
    present -->|是| frame
    present -->|否| fault["触发缺页异常"]
```
~~~

别用笼统的“否 → 失败”吞掉具体行为；题目若有保护异常等额外分支，按原题补。

### 块图：用列定位 B+ 树，而不是让叶链决定树的层高

~~~mdx
```mermaid
---
config:
  block:
    padding: 16
---
block-beta
    columns 3
    block:rootbox:3
        columns 3
        key1["30"] key2["60"] key3["90"]
    end
    leaf1["10 | 20 | 30"] leaf2["40 | 50 | 60"] leaf3["70 | 80 | 90"]
    key1 --> leaf1
    key2 --> leaf2
    key3 --> leaf3
    leaf1 --> leaf2
    leaf2 --> leaf3
```
~~~

上排三个键属于**同一个根结点**；例图采用“索引键等于对应子树最大关键字”的约定。向下是子树指针，叶结点之间从左到右是叶链。用 `columns`、`space`、`:跨度` 与 `block:分组ID:跨度` 控制摆位。上游文档有 `block` 写法；在现有 Mermaid 12 渲染端采用经验证的 `block-beta`，不要把它当更高级的流程图通用替代。

### 时序图：参与方明确，消息时间从上往下

~~~mdx
```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: SYN，seq=x
    S-->>C: SYN+ACK，seq=y，ack=x+1
    C->>S: ACK，ack=y+1
```
~~~

时序例图中的虚线只是区分应答，不代表网络不可靠；需要展示超时、分支时再用 `alt`、`else` 或 `loop`。

### 状态图：框是状态，转换边是事件

~~~mdx
```mermaid
stateDiagram-v2
    state "就绪" as Ready
    state "运行" as Running
    state "阻塞" as Blocked
    [*] --> Ready
    Ready --> Running: CPU 调度
    Running --> Ready: 时间片用完
    Running --> Blocked: 等待 I/O
    Blocked --> Ready: I/O 完成
    Running --> [*]: 执行结束
```
~~~

### 数据模型：一对多不等于一对至少一

~~~mdx
```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER {
        int id PK
    }
    ORDER {
        int id PK
        int customer_id FK
    }
```
~~~

一个客户可以还没下单，`o{` 表示零到多。若在画类型实现／使用关系而非表关系，则改用类图。

~~~mdx
```mermaid
classDiagram
    class PageSource {
        <<interface>>
        +read(path)
    }
    class LocalSource {
        +read(path)
    }
    PageSource <|.. LocalSource
```
~~~

### 架构图：连接服务端口，不写业务执行步骤

~~~mdx
```mermaid
architecture-beta
    group site(cloud)[Docs site]
    service edge(internet)[Entry] in site
    service assets(disk)[Static assets] in site
    edge:R -- L:assets
```
~~~

图标使用目标端已有图标；旧版架构图解析器不接受中文标签时用简短英文，中文放图注。不要为了渲染一张文档图，引入外部图标请求或变更站点安全配置。

### 位段：和文字中的位号范围对照

~~~mdx
```mermaid
packet-beta
    0-3: "版本号"
    4-7: "首部长度"
    8-15: "服务字段"
    16-31: "总长度"
```
~~~

这是 IPv4 首部前 32 位，不是完整首部。若目标端不支持，回退到「起止位／宽度／含义」表格。

### 数值图：横纵轴、单位和数据应能核对

~~~mdx
```mermaid
xychart-beta
    title "每周完成题量（示例）"
    x-axis ["第 1 周", "第 2 周", "第 3 周"]
    y-axis "题数" 0 --> 30
    bar [12, 18, 25]
```
~~~

饼图只用于同一总体、相互排斥的组成；不拿完成率和错误率这种不同分母的指标拼饼图。若手机上轴标签拥挤，先简化标签或改用短表格。

~~~mdx
```mermaid
pie
    title "复习 10 小时的分配（示例）"
    "真题" : 6
    "复盘" : 3
    "笔记" : 1
```
~~~

### 时间与分支：选与时间含义匹配的图

~~~mdx
```mermaid
timeline
    title 修订流程的关键事件（示例）
    12 月 1 日 : 提交初稿
    12 月 3 日 : 完成复核
    12 月 4 日 : 发布
```
~~~

~~~mdx
```mermaid
gantt
    title 文档修订计划（示例）
    dateFormat YYYY-MM-DD
    section 修订
    整理初稿 : draft, 2026-12-01, 2d
    格式验收 : review, after draft, 1d
```
~~~

~~~mdx
```mermaid
gitGraph
    commit id: "初版"
    branch docs
    checkout docs
    commit id: "修改图表"
    checkout main
    merge docs
```
~~~

## 4. 生成或改图后，验证这些结果

- **核对目标端，不只用在线编辑器。** 先查仓库 Mermaid 依赖及封装，Android 另查实际内置版本和预处理。Starter、Beta 或新版语法不等于站点已经支持；语法不兼容时优先用目标端已支持的图种、原生表格或简明文字，不为一张图升级全站。
- **先解析，再真实渲染。** `mermaid.parse` 可先发现语法错误，但仍要看生成的 SVG、目标网页和移动端。320–390 px 是窄屏检查起点：确认未裁切、标签不重叠、箭头没有穿过不相关节点、边的端点接对。对于 B+ 树，检查叶结点的纵坐标相同；对于报文图，检查位段不重叠、不漏位。
- **更改既有页面时保语义。** 对照每个节点、指针、方向、权值、数字和单位；对比修改前后，不因渲染通过就判定内容正确。在支持多种导出的站点，核对网页、普通 Markdown、Android Markdown 中的围栏及实际渲染。不支持的端明确说明，不假称实机通过。
- **输出给读者时，不带过程噪音。** 图前给读图目标，图后用一两句解释最容易误读的关系。保留有用的原始来源链接，不附无关的生成过程和长提示。

## 官方参考

- [语法与版本入口](https://mermaid.js.org/intro/syntax-reference.html) · [官方图种示例](https://mermaid.js.org/syntax/all-examples) · [发布记录](https://github.com/mermaid-js/mermaid/releases)
- [流程图](https://mermaid.js.org/syntax/flowchart.html) · [块图](https://mermaid.js.org/syntax/block.html) · [图级配置](https://mermaid.js.org/config/configuration.html)
- [时序](https://mermaid.js.org/syntax/sequenceDiagram.html) · [状态](https://mermaid.js.org/syntax/stateDiagram.html) · [ER](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) · [类图](https://mermaid.js.org/syntax/classDiagram.html)
- [架构](https://mermaid.js.org/syntax/architecture.html) · [位段](https://mermaid.js.org/syntax/packet.html) · [XY](https://mermaid.js.org/syntax/xyChart.html) · [饼图](https://mermaid.js.org/syntax/pie.html)
- [时间线](https://mermaid.js.org/syntax/timeline.html) · [甘特图](https://mermaid.js.org/syntax/gantt.html) · [GitGraph](https://mermaid.js.org/syntax/gitgraph.html)
