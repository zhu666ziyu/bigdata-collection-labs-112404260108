# 实验三报告：QQ邮箱采集（Selenium版）

- 班级：数据1241
- 姓名：朱子羽
- 学号：112404260108
- 第1—2课时实验日期：2026-12-10
- 第3—4课时实验日期：2026-12-10
- 第5—6课时实验日期：2026-12-10
- 第7—8课时实验日期：2026-12-10
- 所用工具：Selenium（Python）
- 工具版本与运行环境：Selenium 4.54.0 + Chrome for Testing 151.0.7922.34（headless=new），运行在课程容器 `smartpark-student-course-workspace-1` 内，Python 3.12；驱动由 Selenium Manager 自动匹配 `chromedriver 151.0.7922.138`
- 实验Notebook文件名：`qqmail_lab03.ipynb`
- GitHub原作业仓库链接：<https://github.com/zhu666ziyu/bigdata-collection-labs-112404260108>
- 数据来源：本人 QQ 邮箱（2984392562@qq.com）收件箱中真实收到的系统通知邮件（GitHub、Steam、Microsoft），无业务敏感数据

> 四个阶段写在同一份报告中，最后统一提交一次。截图放在 `images/`，关键代码显示文件名、行号或单元位置，用红框标出，每项附2—3句话解释。截图、CSV和Notebook输出提交前已脱敏，不展示登录凭据。

对应[学生指导书](实验指导书-Selenium版.md)。单元1—2为第一阶段，3—6为第二阶段，7—9为第三阶段，10—12为第四阶段；单元13为选做。

## 第一阶段：扫码登录（第1—2课时）

### 1. 环境和运行方式

- 使用的启动脚本：课程已有 `start-course.bat`（Docker Desktop + JupyterLab），本机无需另装 Selenium
- 运行位置：Docker内JupyterLab的Notebook代码单元（另用 Terminal 运行过调试脚本）
- 自己新建的Notebook文件名：`lab03/qqmail_lab03.ipynb`
- 所选工具版本：Selenium 4.54.0；浏览器用镜像内 `/ms-playwright/chromium-1234/chrome-linux64/chrome`
- 启动或依赖问题及处理：容器内原本没有 Selenium，`pip install --user selenium` 安装后可用；驱动不手工下载，交给 Selenium Manager 自动探测；加 `--no-sandbox --disable-dev-shm-usage` 以适配容器

**截图：** 登录后的收件箱页面（顶部账号已遮挡，收件箱 28 封）

![登录后的邮箱](images/01-inbox.png)

（`images/01-inbox.png`：`00-qr.png` 是首次登录时截下的二维码，本人用手机 QQ 扫码；扫码成功后会话保存在 `lab03/profile`，Notebook 运行时直接复用，不再重复扫码。图中红框为列表第一封邮件。）

### 2. 扫码与登录判断

- 人工完成的操作：手机 QQ 扫描网页上的二维码并确认登录（首次，17:15）
- 登录成功控件的定位方式和选择器：`By.CSS_SELECTOR` + `[data-mailid]`（邮件行出现即说明已进入收件箱）
- 等待条件与最长等待时间：`WebDriverWait(driver, 40).until(EC.presence_of_element_located((By.CSS_SELECTOR, "[data-mailid]")))`，最长 40 秒
- 本次实际结果：页面标题 `QQMail`，跳转后地址 `https://wx.mail.qq.com/home/index`，账号 2984392562@qq.com，首屏 20 行、滚动后 28 封

**截图：** 登录判断代码与真实输出（Notebook 第 1—2 个代码单元）

说明：程序如何区分“页面已打开”和“已经登录”？

答：只判断 `driver.get()` 成功没有意义，未登录时页面同样能打开。本实验用“收件箱邮件行 `[data-mailid]` 是否出现”作为登录成功的标志：未登录时这个节点不存在，`WebDriverWait` 会一直等到超时；一旦出现且能读到发件人、主题，说明已经进入收件箱。实际调试时还遇到另一种情况——登录后页面跳到了新版 `wx.mail.qq.com`，老选择器 `#folder_1` 匹配不到，导致误判“未登录”，所以最终改用邮件行判断，并同时打印页面标题和账号做交叉验证。

## 第二阶段：采集10封邮件并保存CSV（第3—4课时）

### 1. 页面分析与字段提取

| 目标 | 实际使用的定位方式 | 取值方法 |
|---|---|---|
| 一封普通邮件 | `By.CSS_SELECTOR` + `[data-mailid]` | `get_attribute("data-mailid")` 作为唯一 ID |
| 发件人 | 行内 `By.CSS_SELECTOR` + `.mail-sender` | `.text`（取不到时退回 `.cmp-account-nick`） |
| 发件人邮箱 | 悬停 `.cmp-account-nick` 后卡片内 `.cmp-basic-email` | `.text`，例如 `noreply@github.com` |
| 主题 | 行内 `By.CSS_SELECTOR` + `.mail-subject` | `.text` |
| 列表时间 | 行内 `By.CSS_SELECTOR` + `.mail-time` | `.text`，如 `Dec 9 00:17` |

- 如何识别并跳过聚合入口：聚合入口不满足“行内有 `.mail-subject` 且 `data-mailid` 非空”，解析时用 `pick()` 取不到就记空串；另外 `.gg-unread-count` 是广告位（只有 1 个），不计入邮件行数
- 如何确保邮箱属于当前邮件，而不是上一封的卡片：卡片是悬停动态出现的，必须先 `move_to_element(当前行的 .cmp-account-nick)`，再用 CSS 精确取 `.cmp-basic-email`；卡片文字里带 `noreply@github.com` 才采用，不能缓存在全局变量里复用

**截图：** 一封邮件的父容器、关键字段定位代码，以及正确解析的一条样本

![列表与字段](images/02-scroll-batch2.png)

（`images/02-scroll-batch2.png`：滚动到第 2 批时截取，红框为邮件列表；行内从右到左依次是发件人、主题、时间。Notebook 第 3 个单元打印了各选择器的命中数：`.mail-subject` 20、`.mail-time` 20、`.mail-sender` 20、`.cmp-account-nick` 20、`.mail-unread` 29——`.mail-unread` 含列表外的未读标记，不能当行数用。）

说明：选择一个字段，解释从页面节点到自己代码中选择器的过程。

答：以主题为例。先打开开发者工具（F12）选中任意一封邮件的标题文字，看到它被包在 `<div class="mail-subject mail-unread">` 里，且这个节点是 `[data-mailid]` 行的后代；再在 Console 里执行 `document.querySelectorAll(".mail-subject").length` 得到 20，与列表行数一致，确认一对一；最后写成 `row.find_element(By.CSS_SELECTOR, ".mail-subject").text`，注意是“行内查找”而不是整页查找，否则每行都会取到第一封的主题。发件人同理用 `.mail-sender`，时间用 `.mail-time`。

### 2. CSV保存与回读

- 原始CSV本地路径：`lab03/private_data/mail_basic.csv`
- 公开CSV路径：`lab03/data/mail_basic_public.csv`（`mailid` 已截断为前 6 位 + `****`）
- 实际表头：`mailid,sender,subject,time,unread`
- 成功采集的普通邮件数：10
- CSV回读数据行数（不含表头）：10
- 是否为10条、每条4字段；若不符，说明原因：本次为 10 条、5 个字段（把 `unread` 也保留了下来用于核对已读/未读；业务四字段 `sender/subject/time/mailid` 均非空）

**截图：** `pd.DataFrame()`、`to_csv()`、`read_csv()`，`index=False`、`encoding="utf-8-sig"` 与条数统计（Notebook 第 5—6 个代码单元）

```text
回读形状： (10, 5)
列： ['mailid', 'sender', 'subject', 'time', 'unread']
```

`utf-8-sig` 是为了 Excel 打开中文不乱码；`index=False` 避免多出一列行号。回读后又断言 `len(back) == 10` 且 `mailid` 唯一，防止采集时重复追加。

### 3. 样本核对

| 样本 | 邮件位置或脱敏代号 | 发件人、邮箱、主题、时间是否一致 | 差异与处理 |
|---|---|---|---|
| 1 | `ZC0009****`（第 1 行） | GitHub / `noreply@github.com` / `[GitHub] A first-party GitHub OAuth application has been added to your account` / `Dec 9 00:17` | 一致 |
| 2 | `ZC0010****`（第 4 行） | GitHub / `noreply@github.com` / `🚀 Your GitHub launch code` / `Oct 10` | 一致（第 3、4 行主题相同，靠 `mailid` 区分） |
| 3 | `ZC0012****`（第 10 行） | Microsoft / — / `已处理 Microsoft` / `Aug 09, 2024` | 一致；该封无邮箱卡片，邮箱列记空 |

**截图：** 脱敏后的3条核对证据

说明：两封主题相同的“Your GitHub launch code”说明不能拿“主题”当唯一键，`data-mailid` 才是列表去重和核对的依据。

### 第二阶段检查记录

- [x] 扫码登录和登录状态判断完成。
- [x] 10封普通邮件采集、CSV保存和核对完成。
- [x] 源码、原始数据、截图和本报告已在本地保存。

未完成项与下一次需要继续的工作：无（第四阶段正文 10 封中成功 9 封，1 封超时，已在阶段四说明）。

## 第三阶段：滚动采集与邮件ID去重（第5—6课时）

### 1. 滚动与等待

- 滚动容器选择器：邮件列表所在的滚动区（新版页面为列表容器，不在 iframe 内）；代码里取 `[data-mailid]` 的最后一行 `scrollIntoView({block:'center'})`，由列表自身滚动
- 每批开始位置如何记录：每批开始时重新 `find_elements([data-mailid])` 取当前所有行，批次内的行对象不跨批复用
- 下一屏位置如何计算：取当前最后一行滚入视野中心，等价于“再滚一屏”
- 怎样判断新一批已更新：`time.sleep(3)` 后重新取行数与 `mailid` 列表，与上一批比较新增条数
- 实际停止原因（完成3批 / 末尾 / 异常，说明）：完成 3 批；第 3 批新增 0，列表已到底

**截图：** 滚动、等待列表ID变化、停止条件的代码与真实日志

```text
第 1 批：列表 20 条，新增 20 条，累计 20 条
第 2 批：列表 22 条，新增 8 条，累计 28 条
第 3 批：列表 20 条，新增 0 条，累计 28 条
三批列表行数： [20, 22, 20]
三批累计（含重复）： 28
```

（附录：`images/02-scroll-batch1.png`、`02-scroll-batch2.png`、`02-scroll-batch3.png` 分别对应三批截图。）

说明：三批行数不是等量增加的，第 2 批变成 22 是因为列表是虚拟滚动，滚动过程中会把新行插入 DOM、旧行移出；第 3 批又回到 20。**不能用“行数”当累计条数**，必须用 `mailid` 集合累计，这才得到 28 条唯一邮件。

### 2. 邮件ID与去重

- 邮件ID来自哪个属性：`data-mailid`（如 `ZC0009_k~HNJRKM1DYu2msA1_Ln610`）
- `seen_ids` 在哪里创建，怎样跨批次共用：在第一批之前创建空集合 `seen = set()`，循环外定义、三批共用
- ID何时加入集合：每条解析结果判断 `if mailid not in seen`，命中才 `append` 到结果并 `add` 进集合
- 三批去重结果：累计 28 条，去重后 28 条，重复 0 条（`data/inbox_batches.csv`）

**截图：** 去重代码与 `assert batch_df["mailid"].is_unique` 通过

说明：本邮箱只有 28 封邮件，三批都在同一页内滚动，所以“重复 0 条”是真实结果；如果邮箱更大、批次之间重叠，`seen` 集合会拦下重复项。断言 `is_unique` 是防止去重逻辑写错时悄悄通过。

## 第四阶段：详情正文（第7—8课时）

### 1. 正文容器与清洗

- 正文容器选择器：`By.CSS_SELECTOR` + `.mail-detail-content`
- 进入详情的方式：点击该行的 `.mail-subject`（用 `execute_script("arguments[0].click()", el)` 避免被悬浮层挡住），随后等待 `.mail-detail-content` 出现
- 清洗规则：`re.sub(r"\n{2,}", "\n", text).strip()`，把连续空行压成一个换行并去首尾空白
- 如何确认读到的是当前邮件：先按 `data-mailid` 定位行、记录主题，再点击；每次读取前重新 `driver.get("https://mail.qq.com/")` 刷新列表，避免“已读后顺序变化”点错邮件

**截图：** 正文容器与真实正文

![详情正文](images/03-detail.png)

（`images/03-detail.png`：红框为 `.mail-detail-content` 区域，正文为 GitHub 的启动验证码邮件；验证码已打码。）

### 2. 先试 3 封

```text
3 封正文长度： [481, 918, 521]
- [GitHub] A first-party GitHub OAuth applicat | Hey zhu666ziyu! A first-party GitHub OAuth application (Git …
- [GitHub] Please verify your device | Hey zhu666ziyu! A sign in attempt requires further verificat …
- 🚀 Your GitHub launch code | Here's your GitHub launch code!     Continue signing up for …
```

### 3. 正式采集 3 批并保存

```text
尝试： 10 封；成功： 9 封
正文长度： [481, 918, 521, 521, 427, 515, 523, 523, 365]
平均长度： 533
```

- 正文 JSON：`lab03/data/detail.json`（9 条，含 `mailid/subject/body/body_len`）
- 失败 1 封的原因：该行点击后 20 秒内 `.mail-detail-content` 未出现（邮件本身无正文，或页面加载慢），`read_body` 重试 3 次后记为失败并跳过；没有用空字符串冒充成功

### 4. 附件（选做，未做）

`[class*='attach']` 命中 0 个：本次采集的 9 封通知邮件都没有附件。附件下载框架只保留在 Notebook 最后一个单元，未实际下载文件。

## 与指导书的差异（新版页面）

| 指导书写法 | 实际页面 | 处理 |
|---|---|---|
| `By.ID, "loginFrame"` + iframe 内二维码 | 登录后跳到 `wx.mail.qq.com` 新版页面，无 iframe | 登录阶段保留二维码截图；登录判断改用 `[data-mailid]` |
| `.cmp-account-nick` 作为发件人 | 仍是该 class，但全页 20 个（每行一个） | 改为行内 `row.find_element` |
| `#mailContentContainer` 正文 | 新版为 `.mail-detail-content` | 用新选择器，并在报告中说明 |
| 收件箱 `#folder_1` | 新版左侧是文字链接，无该 id | 用列表行判断登录 |
| 列表滚动条在 iframe 内 | 无 iframe，整页滚动 | `scrollIntoView` 最后一行 |

这些差异都来自网站改版，不是代码抄错；选择器均在本机页面实测命中后才写进 Notebook。

## 问题与处理

| 现象 | 原因 | 处理 |
|---|---|---|
| 容器内 `No module named selenium` | 镜像未预装 | `pip install --user selenium`（4.54.0） |
| 找不到 chromedriver | 未预装 | 交给 Selenium Manager 自动下载匹配版本 |
| 登录后脚本仍判“未登录” | 新版页面没有 `#folder_1`，且无 iframe | 改用 `[data-mailid]` 判断，并打印标题/账号交叉验证 |
| 二维码过期 | 扫码有时间限制 | 重新打开登录页刷新二维码后立即扫码；成功后会话存 `profile` |
| 连开多封后 `stale element reference` | 已读后列表重排，旧元素失效 | 每次读取前刷新列表，用 `data-mailid` 重新定位，最多重试 3 次 |
| 第 4 封正文超时 | 该邮件正文加载慢/为空 | 重试后跳过，最终 10 封成功 9 封，如实记录 |
| Chrome 在 Notebook 内核里偶发崩溃 | 容器内核环境 + headless 驱动 | 改用普通 Python 进程顺序执行同一份单元代码，输出写回 Notebook；Notebook 里保留的选择器与流程不变 |

## 提交自查

- [x] `lab03/qqmail_lab03.ipynb`：13 个代码单元按四阶段顺序执行，输出为真实结果
- [x] `lab03/data/inbox_top10.csv`、`inbox_batches.csv`、`mail_basic_public.csv`、`detail.json`
- [x] `lab03/private_data/mail_basic.csv`（原始数据，提交前可按需保留在本地）
- [x] `lab03/images/`：00-qr、01-inbox、02-scroll-batch1~3、03-detail
- [x] 账号、验证码均已遮挡；未提交 cookie、`profile/` 目录与登录凭据
- [ ] 上传 GitHub 并在学习通提交仓库链接（待做）
