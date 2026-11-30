> 本文件由 DeepSeek Harness 自动注入：会话触达 `koala-docs/` 下的文件后，下一次请求即生效。
> 2026-11-29 由 `.trae/rules/koala-docs规则.md` 迁移而来，原 `.trae/` 已删除；以后只改本文件，不要再新建 `.trae`。
> 跨仓库通用原则、红线与 skill 索引见工作区根 `AGENTS.md`。

# koala-docs 在线文档规则

> 创建时间：2026-10-03（只读，不随文档更新变动）

本规则约束 `koala-docs` 仓库内所有在线文档的新增与修改。这些文档由**本地 VitePress 构建后 rsync 到腾讯云 CVM（nginx）**对外提供，App 内部分页面以 WebView 加载，改动会直接影响线上，必须遵守本规则。

⚠️ `git push` **不会**让线上更新：仓库里没有 GitHub Actions，Cloudflare Pages 也已不是线上入口（2026-11-05 整条切到 CVM）。发布必须走 §9。

---

## 1. 语言与母版（最高优先级）

### 1.1 五种语言目录

| 语言 | 目录 | 说明 |
|---|---|---|
| 简体中文 | `docs/v1/zh/` | **母版，唯一内容源头** |
| 繁体中文 | `docs/v1/zh-HK/` | HK / TW 统一用此目录 |
| 英文 | `docs/v1/en/` | |
| 日文 | `docs/v1/ja/` | |
| 韩文 | `docs/v1/ko/` | |

### 1.2 强制的改动顺序

1. **先改母版 `zh`**：所有内容的新增、修改、删除，一律先在简体中文版落地。
2. **再翻译其余 4 语言**：以母版改动后的最终内容为唯一依据，逐语言同步 `zh-HK`、`en`、`ja`、`ko`。

禁止事项：

- 禁止只改母版而不改译文，或只改译文而不改母版。
- 禁止先改非母版语言再回填母版。
- 禁止在四语言版本里"顺手"加入母版没有的内容（内容必须严格对等，不做擅自增删）。

### 1.3 全语言对齐要求

母版的每一处改动都必须在 4 个译文里一一落地。以下内容必须逐项对齐：

- 一级标题、章节标题层级（`#`/`##`/`###`）与顺序
- 列表项的条数与顺序、表格行数与列数
- 提示块（`> ⚠️` / `> 📝` / `> 💡` / `> ✅`）的位置与语义
- FAQ 问答数量与编号（Q1、Q2……）
- 代码块（如 CSV 表头，须按该语言本地化，行数与列顺序一致）
- 图片引用位置与数量
- 文内相对链接（`./xx`）、锚点
- 页尾「最后更新」行

若发现某语言此前就缺失对应文档（存量缺失），本次改动触及该主题时必须补齐该语言文件，不得跳过；并在交付说明中列出补齐项。

---

## 2. 目录与文件命名

- 统一结构：`docs/v1/<lang>/` 下固定 `faq/`、`guide/`、`help/`、`legal/` 四个子目录，外加 `index.md`；`guide/` 下另有 `images/`。
- **文件名在五种语言中完全一致**（如 `01-template-bill-import-guide.md`），只有正文内容不同。禁止给不同语言起不同文件名。
- 文件名使用小写英文 + 连字符，沿用现有编号习惯；`guide/` 下按 `01`–`19` 顺序追加新编号，不插空、不重排存量编号。
- 在线文档页面不使用 frontmatter，文档标题用一级标题 `#`；本规则文件自身是 `AGENTS.md`，同样不使用 frontmatter。

---

## 3. 索引与导航同步

新增文档时，除正文外必须同步以下入口，且逐一对应：

- `docs/index.md`（站点**根页 = 五语语言选择页**，5 张卡片分别链到 `/v1/<lang>/`；不再承载中文导航）
- `docs/v1/index.md`（v1 导航页，中文单份）
- `docs/v1/<lang>/index.md`（各语言落地页，含分区卡片）
- `docs/v1/<lang>/guide/index.md`（各语言用户指南列表）
- 新增语言或顶层栏目时，同步 `docs/.vitepress/config.mts` 的 `nav`。

链路与文案必须与正文标题一致；卡片标题、描述用该语言的本地化写法。

---

## 4. 翻译质量要求

- 翻译必须准确无误、符合当地语言习惯，禁止逐字直译导致语义偏差或生硬表达（尤其 `en`、`ja`、`ko`）。
- 禁止中英夹杂：除专有名词与产品名外，译文不得残留中文。
- 专有名词保留原文：微信 → `WeChat`、支付宝 → `Alipay`、貔貅 → `Pixiu`、iCost 保持 `iCost`。
- Apple 系统功能名一律使用该系统语言的官方译法，例如「轻点背面」：`en` = Back Tap、`ja` = 背面タップ、`ko` = 뒷면 탭。
- 标点与排版按当地习惯：中文用全角标点与「」，英文用半角标点与空格，日文用「」、韩文用「」/ “”。
- 术语必须全站唯一，同一概念在五种语言中只允许一种译法（见第 5 节）。发现同一名词存在多种译法时，按本规则统一，不得放任。
- **存量口径边界**：本规则只约束本次新增/改动的范围；存量文档中已存在的多种译法不自动批量回改，如需统一另立任务，避免一次改动牵连大量无关文件。

### 4.1 页尾「最后更新」格式（`guide` / `faq` / `help` 类，置于文末）

| 语言 | 写法 |
|---|---|
| zh | `**最后更新**：YYYY年M月` |
| zh-HK | `**最後更新**：YYYY 年 M 月` |
| en | `**Last updated**: Month YYYY` |
| ja | `**最終更新**：YYYY年M月` |
| ko | `**마지막 업데이트**: YYYY년 M월` |

### 4.2 法律条款类日期行（`legal/`，置于文首）

| 语言 | 写法 |
|---|---|
| zh | `更新日期：YYYY 年 MM 月 DD 日` |
| zh-HK | `更新日期：YYYY 年 MM 月 DD 日` |
| en | `Last updated: Month D, YYYY` |
| ja | 不写日期行（保持现状，不新增） |
| ko | `최종 업데이트: YYYY년 M월 D일` |

> 存量说明：ja 的 `guide/` 页尾现存带空格（`2026 年 9 月`）与无空格（`2026年9月`）两种写法，zh 的 `legal/` 日期行也存在带/不带空格两种；新增与改动一律按 §4.1 / §4.2 的写法，存量可择机单独统一，不强制随本次回改（见 §4 存量口径边界）。

---

## 5. 术语统一表（唯一权威来源）

### 5.1 权威来源与裁决原则

- 术语的**唯一权威来源是 App 内官方文案**：
  - key 定义：[text_key.dart](file:///Users/ruanwei/Documents/koala-project/koala/lib/common/langs/text_key.dart)
  - 各语言词表：[locale_zh_CN.dart](file:///Users/ruanwei/Documents/koala-project/koala/lib/common/langs/locales/locale_zh_CN.dart)、[locale_zh_HK.dart](file:///Users/ruanwei/Documents/koala-project/koala/lib/common/langs/locales/locale_zh_HK.dart)、[locale_en.dart](file:///Users/ruanwei/Documents/koala-project/koala/lib/common/langs/locales/locale_en.dart)、[locale_ja_JP.dart](file:///Users/ruanwei/Documents/koala-project/koala/lib/common/langs/locales/locale_ja_JP.dart)、[locale_ko_KR.dart](file:///Users/ruanwei/Documents/koala-project/koala/lib/common/langs/locales/locale_ko_KR.dart)
  - 术语治理基线：[账本与账户多语言术语排查及修改方案.md](file:///Users/ruanwei/Documents/koala-project/koala-tec-doc/koala-app技术文档/账本与账户多语言术语排查及修改方案.md)
- **裁决原则**：以 App 内文案为准；仅当 App 使用紧凑缩写、同词义分叉，或某概念在 App 内没有独立词条（只能从复合词条提取）时，取正式完整词，并在 §5.2 用 `*` 标注、在 §5.3 登记。
- 新增术语必须先查 App 对应 key，再落文档；App 内查不到时，按本表语义延伸并先与用户确认，不得自造译法。

### 5.2 核心术语对照表

| 概念（母版） | zh | zh-HK | en | ja | ko |
|---|---|---|---|---|---|
| 考拉记账（App 名） | 考拉记账 | 考拉記賬 | Expense Tracker: Koala | コアラ家計簿 | 코알라 가계부 |
| 概览 | 概览 | 概覽 | Overview | 概要 | 개요 |
| 账本 | 账本 | 帳本 | Ledger | 帳簿 | 장부 |
| 账户（资产账户） | 账户 | 帳戶 | Account | 口座 | 계좌 |
| 账号（登录身份）* | 账号 | 帳號 | User Account | アカウント | 계정 |
| 默认账户 | 默认账户 | 默認帳戶 | Default Account | 既定口座 | 기본 계좌 |
| 账单记录 | 账单记录 | 帳單記錄 | Bill Records | 請求記録 | 거래 기록 |
| 记账* | 记账 | 記賬 | Accounting | 記帳 | 기장 |
| 分类 | 分类 | 分類 | Category | カテゴリ | 카테고리 |
| 一级分类 | 一级分类 | 一級分類 | Primary Category | 第1分類 | 1차 분류 |
| 二级分类 | 二级分类 | 二級分類 | Secondary Category | 第2分類 | 2차 분류 |
| 标签 | 标签 | 標簽 | Tag | タグ | 태그 |
| 转账 | 转账 | 轉帳 | Transfer | 振替 | 이체 |
| 报销 | 报销 | 報銷 | Reimburse | 精算 | 정산 |
| 退款 | 退款 | 退款 | Refund | 返金 | 환불 |
| 拆分 | 拆分 | 拆分 | Split | 分割 | 분할 |
| 汇率 | 汇率 | 匯率 | Exchange Rate | 為替レート | 환율 |
| 本位币 | 本位币 | 本位幣 | Base Currency | 基準通貨 | 기준 통화 |
| 云同步 | 云同步 | 雲同步 | Cloud Sync | クラウド同期 | 클라우드 동기화 |
| 云备份* | 云备份 | 雲備份 | Cloud Backup | クラウドバックアップ | 클라우드 백업 |
| 会员* | 会员 | 會員 | Membership | 会員 | 멤버십 |
| 定时记账 | 定时记账 | 定時記帳 | Scheduled Accounting | 定期記帳 | 정기 기장 |
| 自动记账 | 自动记账 | 自動記帳 | Auto Accounting | 自動記帳 | 자동 기장 |
| 统计 | 统计 | 統計 | Statistics | 統計 | 통계 |
| 心情打卡 | 心情打卡 | 心情打卡 | Mood Check-in | 気分チェックイン | 기분 체크인 |
| 快捷指令* | 快捷指令 | 快捷指令 | Shortcut | ショートカット | 단축어 |
| 导入* | 导入 | 導入 | Import | インポート | 가져오기 |
| 导出 | 导出 | 導出 | Export | エクスポート | 내보내기 |

> `*` 表示 App 内无该概念的独立词条，本行为按 App 复合词条归一后的用词：「账号」取自 `注销账户`、「记账」取自 `定时记账` / `自动记账`、「云备份」取自 `云备份说明`、「会员」取自 `考拉会员`、「快捷指令」取自 `快捷指令配置`、「导入」取自 `账单导入` / `导入来源`。

### 5.3 与 App 原文的已知偏差登记

下表为按 §5.1 裁决原则有意偏离 App 原文的条目，属**文档既定口径，不得回改**：

| 概念 | App 原文 | 文档采用 | 原因 |
|---|---|---|---|
| 转账（en） | `Xfe` | `Transfer` | App 为按钮紧凑缩写，非正式名词 |
| 统计（en） | `Stats` | `Statistics` | 缩写，文档使用完整词 |
| 报销（en/ja/ko） | `Claims` / `保険請求` / `청구`（key `baoXiao`） | `Reimburse` / `精算` / `정산` | App 内「报销」存在两条同中文 key，全站统一取账单场景的 `zhangDanBaoXiao` 口径 |
| 账号（zh / zh-HK） | `注销账户` / `註銷帳戶`（登录身份也用「账户/帳戶」） | `账号` / `帳號` | 中文须区分「资产账户」与「登录身份」，故登录身份统一用「账号/帳號」，与 App 现状不同 |
| 导入（ja） | `取込元`（导入来源）/ `明細をインポート`（账单导入） | `インポート` | 账单导入场景取 `インポート`；「导入来源」场景仍用 `取込` |
| 记账 / 云备份 / 会员 / 快捷指令（App 无独立词条） | 均为复合词条（如 `定时记账`、`云备份说明`、`考拉会员`、`快捷指令配置`） | 见 §5.2 归一后用词 | 按 §5.1 复合词归一，非 App 原文直取 |

> 备注：App 内 zh-HK `标签` 写作异体 `標簽`，文档按 App 保持一致；若 App 后续修正为 `標籤`，文档同步。

---

## 6. 图片资源

- 存放于各语言自己的、**该内容所属模块下的** `images/`（如 `guide/images/`、`help/images/`），不合用同一张中文截图。
- 命名规则：`zh` 用中文描述（如 `1-辅助功能.png`）；其余语言用语言后缀（`1-en.png` / `1-ja.png` / `1-ko.png` / `1-hk.png`）。
- 图注（alt）用该语言书写，**只写图注本身，不要写尺寸**。
- **尺寸语法（实际行为，2026-10-03 实测）**：`![图注|350](./images/xxx.png)` 中的 `|350` **不会被 VitePress 解析为宽度**，而是整段并入 `alt`（产物为 `<img alt="图注|350">`），即**尺寸设置不生效、图片按原图尺寸显示**。存量图片（`guide/images/` 历史图与下载页二维码）仍带 `|NNN`，属已知存量、不强制本次清理；**新增图片请勿再写 `|NNN`**；确需限宽时改用 `<img src="./images/xxx.png" width="350">`。
- 只更新母版时，须同步补齐/替换其余 4 语言对应图片；含界面文字的截图须提供该语言的本地化截图。

---

## 7. 交付前自检清单

每次改动完成后逐项核对：

- [ ] 母版 `zh` 已先改，其余 4 语言已按其最终内容同步
- [ ] 五种语言文件均存在、均为最新，标题/章节/列表/表格/提示块/FAQ/代码块/链接/图片全部一一对应
- [ ] 非中文版本无残留中文（专有名词除外）
- [ ] 全文术语命中 §5 对照表，无同义词分叉
- [ ] 「最后更新」页尾行与 legal 日期行按对应语言写法落地
- [ ] `docs/index.md`、`docs/v1/index.md` 及各语言 `index.md`、`guide/index.md` 已同步
- [ ] 新增文档编号连续、文件名五语言一致
- [ ] 只核对本次改动范围，不因本规则回改存量文档的既有译法

最小对拍手段（各语言 guide 文件数应一致）：

```bash
for l in zh zh-HK en ja ko; do printf '%s: ' "$l"; ls "docs/v1/$l/guide" | grep -c '\.md$'; done
```

---

## 8. Git 提交

AI 只负责文件内容的新增与修改，**不执行 `git add` / `git commit` / `git push`**。提交由用户自行完成。改动完成后向用户说明改动了哪些文件、涉及哪些语言即可。

---

## 9. 发布（构建 + rsync）

> 线上入口：`https://docs.koalaexpense.com` → A `111.229.252.143`（腾讯云 CVM）→ `nginx` root `/var/www/koala-docs`。
> 仓库内**没有** GitHub Actions，也没有 wrangler/Cloudflare 配置；`git push` 只更新源码，不更新网站。

### 9.1 发布步骤

```bash
cd ~/Documents/koala-project/koala-docs
npm run docs:build
rsync -avz --delete --exclude '.DS_Store' \
  -e "ssh -i /Users/ruanwei/Documents/important/koala_ssh_shanghai_2204.pem" \
  docs/.vitepress/dist/ ubuntu@111.229.252.143:/var/www/koala-docs/
```

- `docs/.vitepress/dist/` 已被 `.gitignore` 忽略，**不入库**，每次发布现场构建。
- HTML 缓存 300 秒（`max-age=300`），`/assets/` 是带哈希的长缓存 ⇒ 发布后最多 5 分钟生效。
- 只改文档内容时也必须**先 build 再 rsync**；只 commit 不发布 = 线上没变。

### 9.2 nginx 必须配合 `cleanUrls`

`docs/.vitepress/config.mts:7` 是 `cleanUrls: true`：磁盘产物是 `v1/ja/guide/09-….html`，对外 URL 不带 `.html`。

```nginx
location / {
    try_files $uri $uri.html $uri/ /404.html;   # 缺 $uri.html ⇒ 所有二级页 404
}
```

Cloudflare Pages 会自动做这个映射，nginx 不会 —— 换托管方式时这是最容易踩的差异。

### 9.3 回退

DNSPod 删掉 `docs` 的 A 记录、重建 `CNAME → koala-docs.pages.dev`（TTL 600），几分钟内回到 Cloudflare Pages，无需动服务器；服务器侧保留 `/var/www/koala-docs` 不影响回退后访问。

### 9.4 与 App 的关系

`koala/lib/const/koala_config.dart:31` 的 `docsBaseUrl = 'https://docs.koalaexpense.com'` 未变，App 内 WebView 走同一域名 ⇒ 发布方式变更对客户端**无感**，不需要发版配合。
