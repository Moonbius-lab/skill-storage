---
name: firefly-site-maintenance
description: 维护 Firefly Astro 博客站点(Moonbius 的博客,仓库 Moonbius-lab/Firefly,线上 moonbius.vercel.app)。适用于:写/改博客文章或动态、改站点配置(src/config 下所有配置)、Markdown 高级语法(提醒框/Mermaid/PlantUML/KaTeX/加密文章/图片网格)、检查构建(astro check/pnpm build)、部署上线(git push 触发 Vercel)。当任务涉及 Firefly 博客仓库、文章内容或站点配置维护时使用。
---

# Firefly 博客站点维护

维护 Moonbius 的 Firefly 博客(基于 Astro 7 + Svelte + Tailwind 的博客主题)。本 skill 汇总了仓库内置示例文章与官方文档(docs-firefly.cuteleaf.cn)的全部要点。

## 仓库与部署链路

- 本地路径:**多机使用不写死**。定位顺序:① 环境变量 `FIREFLY_REPO_PATH`(推荐,新机器用 `setx FIREFLY_REPO_PATH "<路径>"` 永久设置)② 本机已知位置
- 已知位置:
  - 这台电脑:`D:\code\Firefly`
  - 原电脑(旧机器):`D:\AIshit\Firefly`
- 远程:`https://github.com/Moonbius-lab/Firefly.git`(`master` 分支)
- 线上站点:`https://moonbius.vercel.app/`(Vercel 从 GitHub 自动部署,推送到 master 即触发)
- 中国大陆网络访问 GitHub/线上站点**需要代理**(git 全局代理已配 `http://127.0.0.1:7897`,新机器需自查,代理端口每台机器可能不同)
- 官方文档站:`https://docs-firefly.cuteleaf.cn/`(源码仓库 `CuteLeaf/Firefly-Docs`,VitePress)
- 主题上游:`https://github.com/CuteLeaf/Firefly`(更新时 merge upstream/master)
- 文中所有命令默认在仓库根目录下执行;环境底线 **Node.js 22+、pnpm、Git**

## 新机器初始化(首次使用)

```powershell
# 1. 配 git 代理(大陆网络必配,端口以本机为准)
git config --global http.proxy http://127.0.0.1:7897
git config --global https.proxy http://127.0.0.1:7897
# 2. 克隆博客仓库
git clone --branch master https://github.com/Moonbius-lab/Firefly.git D:\code\Firefly
# 3. 设置环境变量,让 skill 每次都能定位到仓库
setx FIREFLY_REPO_PATH "D:\code\Firefly"
# 4. 安装依赖
pnpm install
```

## 环境与命令

环境底线:**Node.js 22+、pnpm、Git**。项目强制 pnpm(preinstall 脚本)。

```bash
pnpm install       # 安装依赖
pnpm dev           # 本地开发 (http://localhost:4321)
pnpm check         # astro check:内容集合 schema + 类型诊断(改内容必跑)
pnpm type-check    # tsc --noEmit(⚠️ 仓库有既有的 --isolatedDeclarations 报错,与内容改动无关)
pnpm format        # Biome 格式化 src
pnpm lint          # Biome 检查 src
pnpm build         # 完整构建:icons + LQIP + Astro + 字体子集化 + Pagefind,产物在 dist/
pnpm preview       # 预览生产构建
pnpm new-dynamic <文本>   # 快速新建动态 (别名 new-d)
```

验证标准:改文章/配置后跑 `pnpm check`;渲染改动用 `pnpm dev` 手工验证;发布前 `pnpm build`。Vercel 构建失败时本地重跑 `pnpm build` 复现。

## 文章写作(src/content/posts/)

### Frontmatter(schema 见 src/content.config.ts)

| 属性 | 必填 | 说明 |
|---|---|---|
| `title` | 是 | 标题 |
| `published` | 是 | 日期 `YYYY-MM-DD`(决定排序与是否可见) |
| `updated` | 否 | 默认用 published |
| `description` | 否 | 首页卡片摘要 |
| `image` | 否 | 封面(见路径三规则;`api` = 随机图,需 coverImageConfig) |
| `tags` | 否 | `string[]` |
| `category` | 否 | 分类字符串 |
| `draft` | 否 | true = 不显示 |
| `pinned` | 否 | 置顶 |
| `lang` | 否 | 与站点默认语言不同时才设(如 `zh-CN`) |
| `author` / `comment` / `licenseName` / `licenseUrl` / `sourceLink` | 否 | 元信息 |
| `password` / `passwordHint` | 否 | AES-256-GCM 加密文章(PBKDF2 100k 次迭代,客户端 Web Crypto 解密;密码明文只在构建时用;弱密码可被暴力破解) |

**实际 gotcha**:frontmatter 里的 `slug` 字段在代码中从未被使用——URL 由**文件名**决定(`[...slug].astro` 用 `entry.id`)。文件名用英文连字符命名即可。

### 路径三规则(全站通用)

1. `/` 开头 → `public/` 目录,不做优化
2. 非 `/` 开头 → `src/assets/` 等 src 目录,**自动优化(推荐)**;⚠️ Astro 只优化 src 目录图片,src 图越多构建越慢
3. `https://` → 远程 URL,不做优化(确保体积小)

### 封面 image 取值

相对路径 `./cover.jpg` | public `/assets/...` | 网络 `https://...` | `api`(随机图,依次尝试 coverImageConfig.randomCoverImage.apis,全失败用 fallback)

### Markdown 高级语法

**提醒框 Admonitions**(主题在 `siteConfig.rehypeCallouts.theme`,四种风格;⚠️ 改主题后**必须重启 dev server**):
- GitHub/VitePress 风格:`> [!NOTE]` `> [!TIP]` `> [!IMPORTANT]` `> [!WARNING]` `> [!CAUTION]`,支持自定义标题 `> [!NOTE] 自定义标题`
- Docusaurus 风格:`:::note` `:::tip` `:::info` `:::warning` `:::danger`、`:::tip[自定义标题]`
- Python-Markdown 风格(需 `enablePythonMarkdownAdmonitions: true`):`!!! note`、`!!! tip "标题"`、`??? note`(折叠)、`???+ tip`(默认展开);仅 obsidian 主题完美支持

**GitHub 仓库卡片**:`::github{repo="CuteLeaf/Firefly"}`(构建后由 GitHub API 动态加载)

**剧透**:`:spoiler[被隐藏了 **哈哈**]`(内容支持 Markdown)

**图片网格**:`[grid]` 与 `[/grid]` 包裹多张图片(最多 4 张并排,自动补齐高度,图注底端对齐)

**KaTeX 数学**:行内 `$...$`;块级 `$$...$$`(居中);支持矩阵 `\begin{pmatrix}`,求和 `\sum`,极限 `\lim`,化学 `\ce{CH4 + 2O2 -> CO2 + 2H2O}`

**Mermaid 图表**(` ```mermaid `):构建时用 merman 渲染为亮暗两套静态 SVG(不依赖客户端 JS)。支持 graph/flowchart、sequenceDiagram、classDiagram、stateDiagram-v2、erDiagram、xychart-beta、gantt、pie、mindmap、timeline、journey、gitGraph、kanban、sankey-beta 等。渲染失败→构建日志报错、页面降级显示源码。

**PlantUML 图表**(` ```plantuml ` + `@startuml`/`@enduml`):构建时编码为服务器 SVG 地址,页面端按亮暗主题切换图源,支持缩放拖拽全屏。总开关 `plantumlConfig.enable`;主题注入规则:代码块已含 `!theme` 或 `skinparam backgroundColor` 时不重复注入。⚠️ 改配置后必须重启 dev server。

**代码块(Expressive Code)**:语法高亮、`title="..."` 编辑器/终端框架、`frame="none|code"`、行标记 `{1,4,7-8}` / `del={2}` `ins={3-4}` / `"文本"` / `/regex/`、`wrap`、`collapse={1-5}` 折叠、`showLineNumbers`、`startLineNumber=5`、`diff` 语言。主题在 `expressiveCodeConfig.ts`(⚠️ 改后重启 dev server)。

**嵌入视频**:直接贴 iframe。YouTube:`https://www.youtube.com/embed/VIDEO_ID`;Bilibili:`//player.bilibili.com/player.html?bvid=BV_ID&p=1&autoplay=0`

**MDX 文章**(`.mdx`):可 `import { Icon } from 'astro-icon/components'`、写 JSX、`export const year = ...` 用变量。无复杂需求推荐纯 Markdown。

### 动态(src/content/dynamic/)

- 一个 md 文件一条动态;frontmatter 只需 `published: 2026-07-15 16:15:29`,可选 `location`、`pinned`
- CLI:`pnpm new-dynamic <文本>` / `pnpm new-d <文本>`
- 数据源可切换为 Memos(`dynamicConfig.memos`,客户端实时拉取)或自定义 API(返回 `[{id, published(ms), html, images, searchText, pinned, location}]`)
- 总开关:`siteConfig.pages.dynamic`(关掉则动态页/导航入口/侧边栏全隐藏)

## 配置总览(src/config/ + src/types/ 一一对应)

| 文件 | 关键内容 |
|---|---|
| `siteConfig.ts` | 站点基础:title/subtitle/site_url/description/keywords/lang(zh_CN 等)、themeColor(hue 0-360, defaultMode light/dark/system)、pageWidth(rem)、navbar(logo 四种类型: icon/image/src/url)、favicon、timezone、rehypeCallouts、post(showLastModified/outdatedThreshold/sharePoster/generateOgImages)、postListLayout(见布局)、pagination、pages(开关: friends/sponsor/guestbook/bangumi/gallery/dynamic/booknav/anime 等)、bangumi、anime、analytics(googleAnalyticsId、microsoftClarityId、umamiAnalytics、la51Analytics)、imageOptimization(formats avif/webp/both、quality 70-85、noReferrerDomains 防盗链通配符) |
| `navBarConfig.ts` | 导航链接(LinkPresets: Home/Archive/Categories/Tags/Friends/Sponsor/Guestbook/About/Bangumi/Gallery/Booknav;自定义链接 name/url/icon/external/children/pageKey);pageKey 联动 pages 开关——页面关闭链接自动隐藏,只剩一个子项时去掉父级包裹 |
| `sidebarConfig.ts` | 侧边栏布局(position left/right/both、tabletSidebar、hideSidebarOnPostPage、showBothSidebarsOnPostPage);组件数组(type/enable/position top|sticky/showOnPostPage/hideOnNonPostPage/showTitle/specificConfig),可用:profile、announcement、music、categories、tags、stats、siteInfo、calendar(showHeatmap)、sidebarToc(仅文章页)、advertisement(可多个,title/content/closable/displayCount/expireDate/image/link/padding,⚠️ 过期完全不渲染,右下角可能挡返回顶部按钮);⚠️ 移动端(<768px)单独配 `mobileBottomComponents`,无 position 属性 |
| `profileConfig.ts` | avatar、name、bio、links(name/icon/url/showName) |
| `backgroundWallpaper.ts` | mode banner/fullscreen/overlay/none;src 三写法(单图/数组随机/随机图 API);⚠️ 不要重命名 d1-d6/m1-m6 默认图片;背景视频 playerEnable + src.playerUrl + playerMode;common: dimOpacity、postInfo.mode description/meta、homeText(打字机 typewriter)、navbar.transparentMode semi/full/semifull、waves.enable、gradient.enable(⚠️ 渐变与水波纹互斥)、carousel(fade/zoom/slide/kenburns);overlay: zIndex/opacity/blur/cardOpacity |
| `displaySettingsConfig.ts` | 用户设置面板开关:themeColorSwitchable、layoutSwitchable、cardBorderSwitchable、wallpaperModeSwitchable、wavesSwitchable、gradientSwitchable、bannerTitleSwitchable、overlaySwitchable、sakuraSwitchable;三个 Tab 外观/壁纸/特效,无可见项自动隐藏 |
| `commentConfig.ts` | type: none/twikoo/waline/giscus/disqus/artalk;Twikoo(envId/jsUrl CDN/cssUrl)、Waline(serverURL/emoji/login)、Giscus(repo/repoId/category/categoryId/mapping...参数从 giscus.app 获取)、Disqus(shortname)、Artalk(server/locale) |
| `musicConfig.ts` | showInNavbar/showInSidebar(⚠️ 侧边栏显示由这里控制)/mode meting|local/volume/playMode list|one|random/showLyrics;meting(server: netease/tencent/kugou/xiami/baidu, type: song/playlist/album/search/artist, fallbackApis);local.playlist(name/artist/url/cover/lrc) |
| `fontConfig.ts` | enable/selected/bannerTitleFont/bannerSubtitleFont/navbarTitleFont/codeFont;fontsList(name/cssVariable/provider google|fontsource|local|bunny|fontshare|npm/weights);内置 --font-zen-maru-gothic、--font-inter、--font-jetbrains-mono、--font-greatvibes;本地字体子集化:字体放 public/assets/fonts/ + provider local + subsetFonts 配 extraChars(⚠️ 子集化只含构建时页面字符,动态内容缺字用 extraChars 补) |
| `coverImageConfig.ts` | enableInPost、enableInPostOverlay、randomCoverImage(enable/apis/fallback);文章 `image: "api"` 启用 |
| `expressiveCodeConfig.ts` | darkTheme/lightTheme、pluginCollapsible(lineThreshold/previewLines/defaultCollapsed)、pluginLanguageBadge、pluginLanguageLogo(color mono/original/theme) |
| `mermaidConfig.ts` | lightTheme(editor-light/gruvbox-light/ayu-light)、darkTheme(editor-dark/one-dark/gruvbox-dark/ayu-dark) |
| `plantumlConfig.ts` | enable、server(可自建,结尾 `/` 自动归一化)、lightTheme/darkTheme(空=不注入) |
| `pioConfig.ts` | 看板娘,Spine 与 Live2D 二选一;Live2D 支持模型数组(自动出切换菜单)、menus.items/extraItems(action: home/scrollToTop/sleep/switchModel/github)、tips(welcomeMessage/messages)、responsive.hideOnMobile;⚠️ 右下角会挡返回顶部按钮 |
| `announcementConfig.ts` | title/content/icon/type info|warning|success|error/closable/link;⚠️ 显示隐藏在 sidebarConfig 的 announcement 组件 enable 控制 |
| `footerConfig.ts` + `FooterConfig.html` | enable=false 时页脚注入 HTML 开关;内容直接编辑 FooterConfig.html(如备案号) |
| `licenseConfig.ts` | enable/name/url(CC BY-NC-SA 4.0 等) |
| `friendsConfig.ts` | 友链页 title/description/showCustomContent(friends.mdx)/showComment/randomizeSort(⚠️ 开启忽略 weight 随机排序一次);friends 项 title/imgurl/desc/siteurl/tags/weight/enabled;自定义内容在 src/content/spec/friends.mdx(可 export site/notes) |
| `sponsorConfig.ts` | 打赏页 title/description/usage/showSponsorsList/showComment/showButtonInPost;methods(name/icon/qrCode/link/enabled)、sponsors(name/avatar/amount/date);⚠️ 评论基于固定路径 /sponsor/,不需要创建 spec/sponsor.md |
| `galleryConfig.ts` | 相册:照片放 `public/gallery/{id}/`,构建时自动扫描(jpg/png/webp/avif/gif);albums(id/name/description/date/location/tags/cover/password/passwordHint)、columnWidth 瀑布流;外部图片用目录内 urls.txt(每行一个 URL,# 注释);封面优先级:cover 属性 > cover.* 文件 > 文件名排序第一张;⚠️ 每加一个相册记得建对应子目录 |
| `dynamicConfig.ts` | 动态页 title/description/profileUrl/showComment/itemsPerPage/apiUrl;memos.enable/apiUrl/parent |
| `booknavConfig.ts` | 书签导航页:分组(id 锚点/name/icon/desc/weight/enabled/items)、书签项(title/url/desc/icon/weight/enabled);图标解析优先级:图片地址 > namespace:name(astro-icon) > favicon.api > 首字母块;页面有胶囊锚点+搜索过滤;开关 siteConfig.pages.booknav(关→导航隐藏/404/sitemap 移除) |
| `effectsConfig.ts` | 樱花特效 enable/sakuraNum/limitTimes/zIndex/size/speed(⚠️ fadeSpeed 不应大于 opacity.min,否则樱花立即消失) |
| `analyticsConfig.ts` | googleAnalyticsId、microsoftClarityId、umamiAnalytics(websiteId/scriptUrl/replaysScriptUrl/trackOutboundLinks/collectWebVitals/replays)、la51Analytics(Id/sdkUrl/ck/autoTrack/hashMode/screenRecord) |

新图标集需 `pnpm add @iconify-json/<name>`(预装:fa7-brands、fa7-regular、fa7-solid、material-symbols、simple-icons)。

## 布局系统

- 侧边栏:left / right / both;`showBothSidebarsOnPostPage` 可在文章页单独开双侧;平板(769-1279px)用 `tabletSidebar`;双侧边栏 <1280px 自动变单侧,TOC 转浮动导航
- 文章列表:`postListLayout.defaultMode` = list | grid(另有 mobileDefaultMode);list 可配 coverPosition/descriptionLines/tagsPosition(meta|bottom 二选一)/meta.*/stats.*;grid 配 masonry(瀑布流)/columnWidth(px,浏览器自动算列数)
- 响应式:<380px 列表自动转网格;网格列数随宽度自动增减
- 分类快捷栏:`siteConfig.categoryBar`

## 站点校验与发布工作流

1. 改完内容/配置:`pnpm check`(0 错误为通过;type-check 的既有报错忽略)
2. `pnpm dev` 验证渲染(注意站点 `trailingSlash: always`,URL 要带 `/`)
3. 发布:git add → commit(Conventional Commits,中文描述,如 `chore: 添加XXX文章`)→ `git push origin master` → Vercel 自动部署
4. 部署验证:轮询 `https://moonbius.vercel.app/<path>/` 直到 200
5. 提交前 `git status`/`git diff` 检查,只提交相关文件,不提交 secret

## 更新主题

```bash
git remote add upstream https://github.com/CuteLeaf/Firefly.git  # 首次
git fetch upstream && git merge upstream/master
```
建议只改 `src/config/`、`src/content/`、`public/`,尽量不动主题核心文件(冲突少);merge 后跑 `pnpm check` + `pnpm dev`,TypeScript 报错通常是类型定义变化需补必填字段。

## 常见坑速查

1. 改 `rehypeCallouts` 主题/Python 语法、`expressiveCodeConfig`、`plantumlConfig` 后必须重启 dev server
2. 图片路径三规则;src 目录图越多构建越慢
3. 外部图床(B站等)403 → `siteConfig.imageOptimization.noReferrerDomains` 配通配符(如 `*.bilibili.com`)
4. `slug` frontmatter 无效,URL 由文件名决定
5. 文章密码弱密码可被暴力破解;字体子集化对动态内容(评论/Bangumi)缺字用 `extraChars`
6. 不要重命名默认壁纸 d1-d6/m1-m6(更新会被覆盖)
7. `site_url`/`astro.config.mjs` 的 `site` 必须是实际域名;Node 22+
8. Vercel 部署失败优先本地 `pnpm build` 复现(会跑字体子集化/Pagefind)
