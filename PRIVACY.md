# 隐私与数据说明 / Privacy and data

Honest disclosure for Obsidian Community review and for users. 与真实行为一致，不美化。

最后更新 / Last updated: 2026-12-27

## 什么会离开本机 / What leaves your computer

- When you start a **conversion**, selected **PDF files** are uploaded to the **Recto backend**. To
  finish parsing, summary, and translation, that content **may be forwarded to third-party
  processing services** chosen by Recto (vendor names intentionally omitted here; they can change as
  the service evolves).
  你发起**转换**时，所选 **PDF** 会上传到 **Recto 后端**；为完成解析、摘要与翻译，内容**可能转发至
  Recto 选用的第三方处理服务**（此处不列厂商名；服务选型可能随运营调整）。
- When you start **translation-only**, the plugin uploads the paper's **Sidecar** (structured text
  derived from the earlier parse), not the PDF again. That payload may likewise be processed by
  third-party services via the Recto backend.
  **只翻译**时上传的是该篇的 **Sidecar**（此前解析得到的结构化文本），不再传 PDF；同样可能经 Recto
  后端交由第三方处理。
- Account, billing, and session traffic also goes to Recto (`api.rectoai.uk` / `rectoai.uk`),
  including email for auth and payment handoff pages.
  账号、计费与会话流量也走 Recto（含认证邮件与支付交接页）。

- When you choose to **translate an existing Markdown file**, its text is sent to Recto as
  structured content for translation and may be processed by third-party services. Choosing to
  translate one file does not upload the rest of your vault.
  主动选择**翻译已有 Markdown 文件**时，该文件文本会以结构化内容发送至 Recto，并可能交由第三方
  服务处理。选择一个文件不会上传 vault 中的其他笔记。

- When you **ask a question in AI Q&A** (signed in, after agreeing to cloud processing), the plugin
  sends the current paper's full text (abridged when very long, starting with the references), the
  passage you selected, your question, the earlier turns of this conversation and, if you filled it
  in, the "Answer preferences" text from Recto settings to the Recto backend, which
  passes them to a third-party model service to write the answer. Recto's servers do not keep the
  question, the answer, your preferences or the paper text; they record only usage (number of questions, token counts,
  context size and timing; kept 180 days) for the free daily allowance and cost control. The
  third-party service handles the content under its own terms and may keep it briefly (for example,
  in a cache); we do not promise zero retention or that it is never used for training. Conversations
  are saved only in your vault, in each paper's `recto/chats/` folder, so they travel with whatever
  sync or backup tool you use for the vault; deleting one follows your Obsidian trash setting.
  使用 **AI 问答**提问时（需登录并已同意云端处理），插件会把当前论文正文（过长时精简，先去掉参考文献）、
  你选中的段落、你的问题、本段对话此前的内容，以及你在 Recto 设置里填写的「回答偏好」（填了才有）发送至
  Recto 后端，再交由第三方模型服务生成回答。Recto 服务器不保存问题、回答、偏好与论文正文，只记录用量（提问次数、token 数、上下文大小与耗时，保留 180 天），
  用于每日免费额度与成本控制。第三方服务按其条款处理，可能短期保留（例如缓存）；我们不承诺第三方零保留
  或不用于训练。对话只保存在你的库里（每篇论文文件夹下的 `recto/chats/`），会随你给库用的同步 / 备份
  工具同步；删除对话按 Obsidian 的回收站设置处理。

- When you **ask about a category or your whole library** (AI Q&A Beta, off until you turn it on in
  Recto settings), the model asks to search within that scope. The search runs on your computer, and
  the plugin sends only what it finds: the titles, bibliographic details and abstracts of matching
  papers, relevant passages, and snippets of your notes and quick notes. For a small category (up to
  30 papers) it may instead send the text of every paper in it, together with your notes and quick
  notes on those papers. It never sends your whole library.
  This content is handled exactly like single-paper Q&A above (not kept on Recto's servers; usage
  records also note whether a question covered one paper, a category or the library, and how many model
  calls it took). These conversations are saved in your vault's paper library under `_recto/chats/`.
  对**一个分类或整个论文库提问**时（AI 问答 Beta，需在 Recto 设置中开启），模型会请求在该范围内检索；
  检索在你的电脑上完成，插件只发送检索到的内容：命中论文的题录与摘要、相关段落、你的笔记与速记片段。
  分类中论文不多时（最多 30 篇），也可能直接发送该分类中每篇论文的正文，以及你对这些论文的笔记与速记。插件不会发送整个论文库。
  这些内容的处理方式与上面的单篇问答相同（Recto 服务器不保存；用量记录另记提问范围是单篇、分类还是全库，
  以及调用模型的轮数）。这类对话保存在论文库的 `_recto/chats/` 下。

## 操作诊断 / Operation diagnostics

When you use conversion, translation or recovery, Recto records operation starts, stages and outcomes,
including local checks that stop a request before submission. When another request to the Recto service
(such as AI Q&A, account or purchase) fails and the plugin can only show a generic error, it records that
failure as well. Errors in features that run only on your device (such as Zotero import or renaming and
deleting papers) are not reported, and nothing of this kind is recorded while signed out or before cloud
processing is enabled. After cloud processing is enabled and
while signed in, it silently sends structured diagnostics to Recto for support. Reports contain random
operation/request IDs, the associated task ID, plugin/app versions, plugin source hash, operating system, timing, numeric sizes,
stable error codes and code locations/cause codes; for file errors also the system call name (such as stat or mkdir) and the step that failed. They do not contain document text, PDF copies,
filenames, local paths, passwords/tokens, arbitrary exception messages or HTTP bodies/headers.
They are not forwarded to processing providers and do not track reading or browsing activity.
The Recto service also records its own failed requests (server errors on any endpoint, and AI Q&A answers
that fail or stop midway): the endpoint pattern with IDs removed, error code, stage and timing, linked to
your account when signed in. Questions, answers and document text are never recorded.
Recto also records, at startup and when side-by-side reading opens, whether a fixed list of Obsidian
internals it depends on is available (capability name and available/missing only), once per plugin and
app version, so compatibility breaks after an Obsidian update are noticed early.

使用转换、翻译或恢复时，Recto 记录操作开始、阶段及结果，包括提交请求前的本地拦截。
使用 AI 问答、账号、购买等其他 Recto 云端服务时，请求失败且插件只能给出通用提示的，也记录一条。
只在本机运行的功能（如 Zotero 导入、改名或删除论文）出错不上报；未登录或未启用云端处理时，这类错误不记录。
启用云端处理且登录后，插件静默向 Recto 上传结构化诊断，供排障使用；包括随机操作/请求编号、
关联任务编号、插件/应用版本、插件源码哈希、操作系统、耗时、数字量级、稳定错误码、代码位置及原因链错误码；文件读写出错时另记系统调用名（如 stat、mkdir）与出错步骤名。
诊断不含正文、PDF 副本、文件名、本地路径、密码/凭据、任意异常消息或请求/响应内容，
不转发至处理供应商，不跟踪阅读或浏览行为。
Recto 服务端也会记录自己处理失败的请求（任何接口的服务器错误，以及失败或中途中断的 AI 问答）：
只记去掉编号的接口路径、错误码、阶段与耗时，登录时关联账号；从不记录问题、回答或文档内容。
另外，启动时及打开双栏对照时，Recto 会检查它依赖的一组固定的 Obsidian 内部能力是否可用（只记能力名与可用/缺失），
每个插件与应用版本只记一次，用于在 Obsidian 升级后尽早发现兼容问题。

Pending reports are stored separately in the plugin directory (at most 250 events / 1 MiB).
Network failures are retried with backoff across restarts. Reports are bound to the original account;
signing into another account cannot upload them as that account. Reports created without an account
remain local. Local reports expire after 30 days; server reports become unavailable after 30 days
and are physically deleted by an hourly sweep. Only administrators can query them. A full queue may
discard its oldest events and record a gap count; corrupt queue contents are reset and the reset count
is recorded. An unreadable disk or permanent offline state can
prevent delivery. Contact the author using the details below for diagnostic deletion requests.
Reports that expire before confirmed delivery increment a persistent expiry gap count, included
in subsequent reports; expiry cannot establish whether a server received a report without its acknowledgment.

待传报告独立保存在插件目录，最多 250 条 / 1 MiB；断网时退避重传，重启后继续。
报告绑定原账号，换账号不会替原账号上传；未登录时产生的报告只留本地。
本地报告 30 天过期；服务端报告 30 天后不可查询，由每小时扫描物理删除，仅管理员可查。
队列满时可能丢弃最早报告并记录缺口计数，磁盘不可写或永久离线会阻止送达。
损坏的队列内容会被重建并记录重建次数。
送达未确认即过期的报告会累计持久化缺口计数，随以后的报告上传；缺少确认不代表服务器一定没收到。
如需删除诊断，可通过下方联系方式联系作者。

## 什么留在本地 / What stays local

- Your vault stores generated Markdown / images / Sidecar, `papers.jsonl`, and plugin settings
  (`data.json` on disk). Vault notes are not uploaded as a whole; text you explicitly select for
  cloud translation is sent as described above.
  生成的 Markdown / 图片 / Sidecar、`papers.jsonl` 与插件设置（磁盘上的 `data.json`）保存在本机。
  不会整库上传笔记；您主动选择云端翻译的文本按上述方式发送。
- **Zotero**: Recto may read your local Zotero database and **storage folder outside the vault**
  (read-only import). It does not upload your whole Zotero library; only PDFs (or Sidecars) you
  explicitly queue for cloud processing are uploaded.
  **Zotero**：Recto 可能读取 vault **之外**的本地 Zotero 数据库与 **storage**（只读导入）。不会整库
  上传；只有你明确加入云端处理队列的 PDF（或 Sidecar）才会上传。
- **Browser downloads**: to pick up PDFs saved by the Recto browser extension, Recto looks in the `Recto`
  folder inside your Downloads and Desktop folders, or in the folder you choose. While a download or a test
  is running it also checks the names, sizes and times of the browser's unfinished temporary files in the
  download folder, to tell whether the browser is waiting for you to choose where to save. It does not read
  their contents, and none of this is uploaded.
  **浏览器取件**：为了收取 Recto 浏览器扩展存下的 PDF，Recto 会查看「下载」「桌面」中的 `Recto` 文件夹，
  或你指定的文件夹。取件或检查进行时，还会查看下载文件夹里浏览器未完成的临时文件的名称、大小和时间，
  用来判断浏览器是否在等你选择保存位置；不读取内容，也不上传。
- Recto does **not** collect in-app behavior analytics (what you open, read, click or write in your
  vault) or ship ads.
  Apart from the operation diagnostics above, the only usage signal is the server-side daily activity
  record described below.
  插件不采集应用内行为统计（你在库里打开、阅读、点击或写了什么），不展示动态广告；除上面的操作诊断外，
  唯一的使用信号是下文所述的服务端每日活跃记录。

## 服务观测与反馈 / Service analytics and feedback

- The backend keeps operational metadata needed for billing, delivery, reliability, and support,
  such as task source/type, status, page or character counts, credit usage, processing timestamps,
  and error codes. This is **server-side service data**, not client-side behavioral telemetry.
  后端会保留计费、交付、可靠性与支持所需的服务元数据，例如任务来源/类型、状态、页数或字符量、
  额度用量、处理时间与错误码。这是**服务端服务数据**，不是客户端行为遥测。
- **Update check.** About 20 seconds after startup, and when you click "Check for updates", the plugin asks
  Recto which plugin version is the latest. Signed out, it asks an endpoint that needs no account and the
  request carries no account and does not count as daily activity.
  **检查更新**：启动约 20 秒后、以及点击「检查更新」时，插件会向 Recto 查询最新插件版本。未登录时走无需账号的接口，
  请求不带账号，也不计入每日活跃。
- **Daily activity (signed-in only).** Every request the plugin sends to Recto carries the plugin
  version and the plugin's interface language. When a signed-in request reaches the backend, it keeps
  one row per account per day (China Standard Time): the date, plugin version and interface language.
  It does not record which request it was, how many, or anything about your documents. This is used
  to see retention and which plugin versions are in use. Requests made while signed out are not recorded.
  **每日活跃（仅登录后）**：插件发往 Recto 的每个请求都带上插件版本与插件界面语言。已登录的请求到达后端时，
  后端按北京时间每个账号每天保留一行：日期、插件版本、界面语言。不记录是哪个请求、请求了几次，也不涉及你的文档。
  用于了解留存与各插件版本的使用情况。未登录时的请求不记录。
- **Sign-up source.** If you enter an invite code when signing up, the account keeps which code it was
  (a user's personal code or a campaign code Recto gives to a creator or channel), so invite rewards
  can be granted and each channel's sign-ups counted. Leaving the field blank records nothing.
  **注册来源**：注册时填写了邀请码，账号会记下是哪个码（某位用户的个人码，或 Recto 发给创作者 / 渠道的活动码），
  用于发放邀请奖励与统计各渠道的注册人数。不填则不记录。
- **Diagnostic daily totals.** Before diagnostic reports are deleted after 30 days, the backend keeps
  per-day totals (counts, durations, page sums by operation, outcome, error code and plugin version)
  without account identifiers.
  **诊断日汇总**：诊断报告 30 天后删除；删除前，后端按天汇总成不含账号标识的总量（按操作、结果、错误码与插件版本的次数、耗时与页数）并长期保留。
- The in-plugin feedback form stores only what the user actively submits: account, feedback category,
  message, any screenshots attached (PNG, JPG, GIF or WebP, up to 6), the plugin version and the
  submission time. With *Agent* turned on (Library → Connect your agent), the user's own agent can also submit feedback
  through the `_recto-intake/` hand-off folder in the library; the plugin sends it with the user's
  account, containing only the message and screenshots the agent wrote. Feedback does **not**
  automatically attach PDFs, paper text, vault paths, client logs, passwords, payment credentials,
  or session tokens.
  插件内反馈表只保存用户主动提交的内容：登录账号、反馈类型、说明、所附截图（PNG、JPG、GIF 或 WebP，最多 6 张）、
  插件版本与提交时间。开启「Agent」（论文库 → 连接你的 Agent）后，用户自己的 agent 也可以经论文库里的 `_recto-intake/` 交接文件夹提交反馈，
  插件用用户的账号发出，内容同样只有 agent 写的说明与截图。反馈**不会自动附带** PDF、论文正文、Vault 路径、
  客户端日志、密码、支付凭据或会话 token。

## 保留策略 / Retention

- **Task files** (uploaded PDFs or text/structure, intermediates and result packages) remain
  available for **24 hours from completion or failure**, including after the plugin acknowledges
  local writeback. Receipt does not extend the window. Files are private; authenticated administrators
  may download them within that window for support verification, with an audit record and stated reason.
  At expiry, all task-file endpoints deny access immediately. A scheduled sweep deletes the objects
  and historical versions, retries failed deletion, and uses a terminal-only storage lifecycle as a
  backstop. Physical deletion may lag access expiry during outages. Cancellation requests immediate
  deletion with retries; uploads never started expire after 24 hours. Active processing is not cleaned
  up based on upload age. A retry inside the failure window starts a new attempt and a new window
  when that attempt ends. Task outcome, receipt and file cleanup are separate metadata; diagnostic
  reports retain their independent **30-day** window. This is temporary verification, not a backup.
  Exception: if the text-recognition result returned for a conversion fails our validation (even if
  a backup service then completes the conversion), that raw recognition result, which contains the full
  document text, is kept for **at most 7 days** from completion or failure, only to investigate the
  conversion problem. No download endpoint serves it, and it is deleted when that period ends; the
  task's other files are still deleted after 24 hours.
  **任务文件**（上传的 PDF 或文本结构、中间产物和结果包）从**完成或失败时起保留 24 小时**，
  插件确认本地写回后仍保留；领取不延长窗口。文件私有，管理员可凭鉴权在窗口内下载核验，须填写理由并记录审计。
  到期立即禁止任务文件接口访问，应用定时删除对象及历史版本，失败重试，终态文件生命周期兜底；故障期间物理删除可能延迟。
  取消请求立即清理并重试；未启动的上传任务 24 小时后过期。在途处理不按上传年龄清理。
  在失败窗口内重试会进入新一轮，结束后重新计算保留窗口。处理结果、领取和清理分别记录；诊断仍独立保留 **30 天**。
  这是临时核验窗口，不是永久备份。
  例外：如果某次转换中文字识别服务返回的结果未通过我们的校验（即使随后改用备用服务完成了转换），
  这份原始识别结果（含文档全文）从任务完成或失败时起**最长保留 7 天**，仅用于排查转换问题，
  不通过任何下载接口提供，到期删除；该任务的其他文件仍在 24 小时后删除。

  Rollout: the T88-K backend migrations and private COS lifecycle rules went live on 2026-10-01.
  Acknowledgement now records receipt without immediately deleting the verification files.
  上线说明：T88-K 后端迁移及私有 COS 生命周期规则已于 2026-10-01 上线；领取只记录接收，不立即删除核验文件。
- **Account records** (email, membership, credit ledger, orders) are kept so billing and support
  remain consistent. There is currently **no self-service "delete my account" button** in the
  product; contact the author if you need account closure.
  **账号记录**（邮箱、会员、额度账本、订单）会保留以便计费与支持。产品目前**没有自助销户入口**；
  如需关闭账号请联系作者。
- **Feedback records** and their screenshots are retained while they remain useful for resolving the
  report and improving the service, and are deleted if the linked account is deleted. Do not paste
  paper content or secrets into the feedback form or screenshots; use the contact information shown
  in the plugin to request deletion or account closure.
  **反馈记录**及所附截图会在处理问题与改进服务仍有需要时保留。请勿把论文内容或秘密粘贴进反馈表单或截图；
  如需删除反馈或关闭账号，请使用插件内展示的联系方式；关联账号删除时，反馈记录与截图一并删除。
- Payment processing uses third-party payment rails through Recto's checkout pages; Recto does not
  ask the plugin to store card numbers.
  支付经 Recto 结账页走第三方支付通道；插件不采集或存储银行卡号。

## 账号与登录 / Account and sign-in

- Sign-up and sign-in happen in the browser on the Recto account site; the plugin never asks you to
  type a password into Obsidian.
  注册与登录在浏览器账号页完成；插件不会在 Obsidian 内收集密码。
- New accounts need **email verification** before the first Obsidian session.
  新账号须**先验邮箱**才能进入 Obsidian 会话。
- Browsing a local library you already built does not require being signed in; conversion, summary
  and translation do.
  浏览你已落在本地的论文库不强制登录；转换、摘要与翻译需要登录。

## 联系 / Contact

插件内「问题反馈」会展示当前公开联系方式；也可通过 GitHub
[@jensen-zheng-cmd](https://github.com/jensen-zheng-cmd) 的公开仓库 Issues 联系作者。
