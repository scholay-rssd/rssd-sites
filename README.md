# RSSD Sites

RSSD 十个示范站的公开配置：站点与工作空间 ID、栏目、导航、展示模块、公开地址、RSS 来源和品牌素材。在组合工作区中位于 `sites/`。

**完整玩法、资源准备、流程与十站预览，请看 [RSSD 主仓](https://github.com/scholay-rssd/rssd)。**

## 配置入口

- `profiles.json`：站点身份、公开地址、主题、导航与展示配置。
- `organization/`：内容栏目、长期页面与归属配置。
- `language/`：各站在其他语言页面上的站名、slogan、署名与栏目名（每站一个文件）。文章正文不在这里翻译。
- `notice/`：站点的隐私说明（每站一个 Markdown 文件）。站点在 `profiles.json` 的 `services.account.notice` 里写上路径后，引擎把它原样放到那个地址，登录页的同意勾选框链接到它。范本见主仓的 `docs/privacy-notice-template.md`。
- `terms/`：站点的用户协议，写法和 `notice/` 一样。路径写在 `services.account.terms`，要和隐私说明一起设，登录页的同一个勾选框链接到两页。
- `pricing/`、`acceptable-use/`：站点的会员价格页和《使用规范》，写法和 `notice/` 一样（每站一个 Markdown 文件）。引擎现在只发布 `notice/` 和 `terms/`，这两个目录要等引擎支持后才会出现在站点上。
- `branding/` 与 `rss/`：品牌素材及公开订阅来源。

引擎通过鉴权的发布接收器取得内容。此仓库的历史文章种子为空，运营凭据和实际内容单独保存。

## 独立构建

使用 Node.js 24+，在本仓库运行 `npm run build`。构建会按 `compatibility.json` 固定的公开核心版本，在 `.local/` 组装依赖、叠加站点配置并写入产物，无需私有仓库或账号。

构建不执行部署。实际站点接入与发布方式见主仓的[接收器部署](https://github.com/scholay-rssd/rssd/blob/main/docs/receiver-deployment.md)。
