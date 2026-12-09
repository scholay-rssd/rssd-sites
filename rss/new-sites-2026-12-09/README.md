# 六个站补参考源（2026-12-09）

帮助中心、期刊指南、学者商学院、性格职场、全球研究生院、学者医学这六个站原来在订阅清单里没有空间。
本轮给每站加一个空间，分组按各站的栏目，共 257 条订阅、25 个分组（核验时是 258 条，上传后删掉一条，见文末），写进 [`../subscriptions.json`](../subscriptions.json)。
这批源会用在两处：各站的"延伸阅读"（只显示标题、来源和日期，见 rssd 的 `docs/source-digest.md`），
以及对内的选题线索。

| 站点 | siteId / spaceId | 订阅 | 分组 |
| --- | --- | ---: | --- |
| Scholay 帮助中心 | `scholay-help` | 41 | 文献检索与管理、写作与投稿、科研助手与绘图、方法图解、产品动态 |
| 期刊指南 | `scholay-journal` | 43 | 期刊百科、投稿实务、征稿特刊、出版观察 |
| 学者商学院 | `scholay-mba` | 43 | 院校项目、备考申请、管理研究、商科读博 |
| 性格职场 | `mbti` | 44 | 人格图鉴、人格研究、学术人格、性格职场 |
| 全球研究生院 | `scholay-univ` | 43 | 研究生院、科研实力、读研申请、学位认证 |
| 学者医学 | `scholay-med` | 43 | 医学科普、医学前沿、指南解读、临床研究 |

帮助中心的"产品动态"收的是同类科研工具和基础设施的动态，不是 Scholay 自己的更新。账户与会员、任务演示两个栏目没有对应的外部源。

## 核验

2026-12-09 逐条抓取：重定向后 HTTP 200，能按 RSS、Atom、RDF 或 JSON Feed 解析，至少一条条目，最新一条在 90 天以内。
258 条全部通过，结果见 [`verification.json`](verification.json)（每条的最新条目日期和条目数）。
最旧的几条接近期限：Psyche·Personality（74 天）、Ecctis（64 天）、Zotero Blog（64 天）。这些结果只说明当天可用，
不保证以后一直在更新，以后以 Center 源看板的活跃度为准。

清单格式与桌面导出一致：源 ID 是地址 SHA-256 的前 24 位，分组 ID 为 `folder-1` 起，刷新间隔 180 分钟。
rssd 的 `tests/rss-sources.test.mjs` 已用这份清单跑过同步、导出、再比对的往返测试。

## 选取原则

- 优先官方机构、期刊目录、出版方和学会、长期运营的专业媒体和学者博客。
- 不用公共 RSSHub、微信公众号、知乎、微博，不用要登录的地址、搜索结果页和带密钥的地址。
- 医学只收权威来源：期刊、卫生机构、循证医学组织；不收保健品、偏方和药企营销。期刊指南不收可疑期刊和出版社。
- 少数地址只能用 http：HBR（`feeds.hbr.org`）和 BMJ（`feeds.bmj.com`），它们的 https 地址不可用。
- 加拿大移民局的新闻源是官方新闻接口的查询地址，不带密钥。
- 知网的期刊目录源，条目链接带一个会过期的参数；旧链接失效时点进去会打不开，现有学术站的知网源也一样。

## 本轮剔掉的

核验通过但不适合放到公开站点上的：

- 三个 GitHub 发布源（茉莉花 Jasminum、MinerU、Zotero PDF Translate）：条目标题只有版本号。
- LINGUIST List 的期刊征稿：里面有些小期刊无法核实，期刊指南站不能冒险。
- ChaseDream 的两个论坛版块：用户帖子，标题质量没有保证。
- 科学网博客·科研笔记：夹有不靠谱的帖子。
- "Commission on Colleges and Universities"：自称认证机构，但没有说明受美国教育部或 CHEA 认可，不放进"学位认证"。

## 上传后删掉的

- Research Integrity and Peer Review（BMC，期刊指南·投稿实务）：核验时还能读到。当天上传到 Center 后，link.springer.com 对自动访问一律返回人机验证页，BMC 自己的地址也跳转过去，找不到别的可用地址。[`verification.json`](verification.json) 里保留了它当天的核验结果。

## 覆盖缺口

- 中国大陆的高校、教育部、留学服务中心、学信网、卫健委、中国疾控、中华医学会以及大部分心理学和管理学期刊，
  没有能用的 RSS。中文源主要来自科学网、知网期刊目录、中新网，以及港澳台的官方机构。
- 学位认证、人格图鉴、人格研究、院校项目这几个分组没有中文源。
- 一些重要来源从这里抓取时被拦（403、429 或人机验证），本轮没有收：NIH、FDA、Cochrane Library、COPE、
  Clarivate、Chronicle of Higher Education、Times Higher Education、INSEAD Knowledge 等。

## 注意：导出会覆盖清单

`npm run rss:sources:export` 只导出桌面上已有的空间，整份覆盖 `subscriptions.json`。如果在一台没有这六个空间的电脑上导出，
这六个空间会从清单里消失。导出前先在桌面端建好这六个空间，并用 `npm run rss:sources:sync -- --data-dir … --apply`
把清单同步进去。

桌面安装包内置的入门源包（[`../packs/`](../packs/README.md)）这次没有加这六个站：它编进了桌面程序，测试里固定为十个包，
要由桌面线另行更新。
