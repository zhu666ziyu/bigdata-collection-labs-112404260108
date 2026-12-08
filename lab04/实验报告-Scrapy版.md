# 实验四报告：古诗词采集（Scrapy版）

- 班级：数据1241
- 姓名：朱子羽
- 学号：112404260108
- 实验总学时：4课时（每阶段1课时）
- 第1课时实验日期：2026-12-08
- 第2课时实验日期：2026-12-08
- 第3课时实验日期：2026-12-08
- 第4课时实验日期：2026-12-08
- Python、Scrapy、MySQL实际版本：Python 3.12.3；Scrapy 2.19.0；MySQL 8.4.11
- GitHub原作业仓库链接：<https://github.com/zhu666ziyu/bigdata-collection-labs-112404260108>

对应[实验指导书](实验指导书-Scrapy版.md)。四阶段填写这一份报告，最后统一提交。截图放入 `images/`，显示文件名或Notebook单元位置，框出关键代码并用2—3句话解释。只填写真实结果；未完成时填写实际报错和原因。连接密码及认证信息打码。

## 第一阶段：建立工程、分析列表（第1课时，单元1—3）

### 1. 环境与工程

- 启动方式：Windows 课程目录双击 `start-course.bat` 启动 Docker 课程环境，浏览器打开 `http://127.0.0.1:8888/lab`（JupyterLab），在 Launcher 中新建 Terminal；本实验直接请求 HTML，没有启动 visual 浏览器。
- Terminal中实际工作目录：`/home/pwuser/workspace/lab04/shici`
- `scrapy.cfg` 的位置：`/home/pwuser/workspace/lab04/shici/scrapy.cfg`（外层工程目录，与内层 Python 包 `shici/` 同级）
- 工程名与爬虫名：工程 `shici`，爬虫 `tangshi`（`scrapy startproject shici`、`scrapy genspider tangshi www.bspider.top`）
- `scrapy list` 的结果：`tangshi`

**截图：** 版本、工程目录和爬虫名称。

![版本、工程目录与 scrapy list](images/01-env.png)

（`images/01-env.png`：Terminal 中依次执行 `pwd; python --version; scrapy version; scrapy list; cat scrapy.cfg`，可见工作目录在 `lab04/shici`、Python 3.12.3、Scrapy 2.19.0、爬虫名 `tangshi`，且 `scrapy.cfg` 位于外层工程目录。）

![工程文件结构](images/02-project-tree.png)

（`images/02-project-tree.png`：`find . -maxdepth 3 -type f` 的输出，包含 `scrapy.cfg`、`data/` 下 1 份 CSV 与 2 份 JSON、`logs/` 下四个阶段日志，以及内层包 `shici/` 的 `items.py`、`pipelines.py`、`settings.py` 和 `spiders/tangshi.py`。）

### 2. 网页分析与列表解析

| 目标 | HTML位置或属性 | 实际使用的XPath | 为什么这样写 |
|---|---|---|---|
| 一首诗的节点 | `div.typecont` 容器内的 `span` | `//div[@class='typecont']/span` | 列表按“五言绝句、七言绝句……”分组，每首诗是一个 `span`；先定位分组容器再取 `span`，不会把导航等其他链接算进来 |
| 名称 | `span` 内 `a` 标签的文字 | `./a/text()` | 诗名放在 `a` 里，`text()` 取文本；以 `./` 开头表示在当前 `span` 内取，而不是整页 |
| 作者 | `span` 的直接文本节点，形如 `(元稹)` | `./text()` 后用 `replace("(","").replace(")","")` 去括号 | 作者在 `a` 标签**外面**，是 `span` 的直接文本；`a/text()` 只能拿到诗名 |
| 详情链接 | `a` 的 `href` 属性，值是相对路径 | `./a/@href` | `@href` 读取属性而不是文本；取到的是 `/gushiwen/ts/shiwenv_xxx`，需要再拼站点域名 |

- 列表页实际地址、状态或跳转：请求 `http://www.bspider.top/gushiwen/ts`，服务器返回 **301** 跳转到 `https://www.bspider.top/gushiwen/ts/`，最终状态 **200**，页面 41328 字节。
- 本轮找到的节点数：10
- 为什么作者不能用 `a/text()` 提取：因为作者写在 `</a>` 之后、`</span>` 之前，是 `span` 的直接文本节点；`a/text()` 的作用范围只在 `a` 标签内部，只能得到诗名。
- 为什么字段提取用 `row.xpath()` 而不是从整张页面重新取第一条：`rows` 中的每一项 `row` 代表当前这一首诗，`row.xpath("./...")` 只在这首诗内部查找；若写成 `response.xpath(...)`，每轮都会从整页重新匹配，10 次都会取到第一首“行宫”。

**截图：** 一个真实HTML节点、关键XPath和10组名称作者输出。

![列表页 HTML 中的行宫节点](images/03-list-html.png)

（`images/03-list-html.png`：列表页“查看网页源代码”的 44—48 行，红框内即 `<span><a href="/gushiwen/ts/shiwenv_45c396367f59" target="_blank">行宫</a>(元稹)</span>`。可以清楚看到诗名在 `a` 内、`(元稹)` 在 `a` 外。）

![第一阶段 10 组名称与作者](images/04-stage1-output.png)

（`images/04-stage1-output.png`：Terminal 中运行第一阶段的 `parse()`，打印“列表节点数： 10”，随后是行宫/元稹、登鹳雀楼/王之涣、新嫁娘词/王建、相思/王维、杂诗/王维、鹿柴/王维、竹里馆/王维、山中送别/王维、问刘十九/白居易、哥舒歌/西鄙人。补全的三个 XPath 即上表所列。）

## 第二阶段：列表数据与CSV（第2课时，单元4—6）

### 1. Item与输出

- Item中声明的字段：`name`、`author`、`content`、`url`（均用 `scrapy.Field()` 声明）
- 本阶段实际赋值的字段：`name`、`author`（`content` 留到第三阶段；`url` 按教材要求只声明、本实验不赋值不导出）
- `yield item` 所在位置：`parse()` 的 `for row in rows:` 循环体末尾，每首诗执行一次
- 解释 `print()` 和 `yield` 的区别：`print(item)` 只是把内容打到终端，Item 不会被 Scrapy 接收；`yield item` 把这条数据交给引擎，才会继续走管道和导出器（CSV/JSON）。`yield` 写在循环里，每首产生一条，不会像 `return` 那样在第一条就结束整个函数。

**截图：** Item定义和输出代码。

![items.py 字段定义](images/05-items.png)

（`images/05-items.png`：`items.py` 中 `class ShiciItem(scrapy.Item)` 的四个字段。字段声明只表示“允许有哪些键”，不等于已经有值；本阶段只给 `name`、`author` 赋值。）

### 2. CSV保存与回读

- 实际运行命令：
  ```bash
  scrapy crawl tangshi -O data/tangshi_list.csv -s FEED_EXPORT_FIELDS=name,author -s FEED_EXPORT_ENCODING=utf-8-sig -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase2.log
  ```
- CSV路径：`/home/pwuser/workspace/lab04/shici/data/tangshi_list.csv`
- 编码与表头顺序：`utf-8-sig`（带 BOM，便于表格软件识别中文）；表头为 `name,author`
- CSV回读记录数（不含表头）：10
- 缺失数量与不同名称数量：`name` 缺失 0、`author` 缺失 0；不同名称 10 个
- `phase2.log` 的 `item_scraped_count`：10

| 样本 | 诗名 | 作者 | 与网页是否一致 | 差异与处理 |
|---|---|---|---|---|
| 第一条 | 行宫 | 元稹 | 一致 | 无 |
| 中间一条 | 杂诗 | 王维 | 一致 | 无 |
| 最后一条 | 哥舒歌 | 西鄙人 | 一致 | 无 |

**截图：** 实际表头、pandas回读结果及统计。

![CSV 回读与断言](images/06-csv-check.png)

（`images/06-csv-check.png`：Notebook 的 CSV 核对单元，`pd.read_csv(..., encoding="utf-8-sig")` 读回 10 条；统计显示 `记录数： 10`、`各列缺失数： {'name': 0, 'author': 0}`，四条 `assert` 全部通过并打印“列表CSV核对通过：10条，两列无缺失，名称无重复”。）

## 第三阶段：详情请求与正文（第3课时，单元7—9）

### 1. 请求与数据传递

- 一条真实相对链接：`/gushiwen/ts/shiwenv_45c396367f59`
- 补全后的实际请求地址：`http://www.bspider.top/gushiwen/ts/shiwenv_45c396367f59`
- Request中meta的键名和保存的对象：键名 `kk`，保存当前这首诗的 `item`
- callback指定的方法：`self.parse_detail`
- 接收Item的位置：`parse_detail()` 开头的 `item = response.meta["kk"]`
- 为什么callback后面不加括号：`callback` 要的是“函数对象”，Scrapy 在响应回来时自己调用；写成 `self.parse_detail()` 会立刻执行并把返回值传过去，等于没有回调。
- 为什么不能用一个全局变量保存“当前诗名”：详情请求是并发调度、完成顺序与列表顺序不一定相同；用全局变量会被后返回的请求覆盖，导致正文串到别的诗上。正确做法是每个 Request 用 `meta` 携带自己的 Item。
- 本阶段在哪里输出完整Item，列表回调中原有的 `yield item` 怎样处理：完整 Item 只在 `parse_detail()` 末尾 `yield item` 一次；`parse()` 中第二阶段的 `yield item` 已删除，改为 `yield scrapy.Request(...)`，否则会同时输出“只有名称作者”和“含正文”的两批记录（共 20 条）。

**截图：** 发出Request、传递meta、接收meta及输出Item的代码。

![tangshi.py 第三阶段代码](images/08-spider-code.png)

（`images/08-spider-code.png`：红框标出 `yield scrapy.Request(url, meta={"kk": item}, callback=self.parse_detail)` 及 `parse_detail` 中 `response.meta["kk"]`、`string(...)` 和最后的 `yield item`。列表回调里只发请求、不再输出 Item。）

### 2. 正文与JSON核对

- 正文XPath：`string(//div[@class='contson'])`
- 使用 `string(...)` 的原因：`string()` 取节点及其所有后代的文本，能跨过 `<br>` 把“寥落古行宫，宫花寂寞红。”和“白头宫女在，闲坐说玄宗。”合并成一段；若只取 `//div[@class='contson']/text()`，只能拿到 `<br>` 前半句。详情页里还有“相关推荐”等多个 `contson`，这里取文档中第一个，正好是目标诗的正文。
- 正文清洗去掉哪些字符，保留哪些内容：用 `replace("\n","")` 去掉换行、`replace(" ","")` 去掉半角空格；保留全角标点、诗句本身和网站提供的异文注释（如“山中送别”末尾的“(明年一作：年年)”）。
- JSON路径：`/home/pwuser/workspace/lab04/shici/data/tangshi_detail.json`
- 实际记录数、缺失数、不同名称数量：10 条；`name/author/content` 缺失均为 0；不同名称 10 个

| 诗名 | 作者是否正确 | 正文是否完整 | `<br>`前后诗句是否都保留 | 差异与处理 |
|---|---|---|---|---|
| 行宫 | 正确（元稹） | 完整：寥落古行宫，宫花寂寞红。白头宫女在，闲坐说玄宗。 | 是 | 无 |
| 自选：相思 | 正确（王维） | 完整：红豆生南国，春来发几枝。愿君多采撷，此物最相思。 | 是 | 无 |
| 自选：山中送别 | 正确（王维） | 完整：山中相送罢，日暮掩柴扉。春草明年绿，王孙归不归？(明年一作：年年) | 是 | 保留网站的异文注释，未删除 |

**截图：** 正文HTML、解析代码、统计和3首诗的网页与结果对照。

![详情页 contson 正文](images/07-detail-html.png)

（`images/07-detail-html.png`：详情页源代码第 62—63 行，红框内是 `<div class="contson" id="contson45c396367f59">` 及“寥落古行宫，宫花寂寞红。<br>白头宫女在，闲坐说玄宗。”，可直接看到 `<br>` 分隔的前后两句。）

![JSON 回读与统计](images/09-json-check.png)

（`images/09-json-check.png`：Notebook 的详情 JSON 核对单元用 `json.load` 读 10 条，缺失统计全 0，5 条 `assert` 通过；下方按名称列出各诗正文。行宫正文两句齐全，山中送别保留了异文注释。JSON 顺序与列表顺序相反，属正常现象，核对按名称而不是行号。）

## 第四阶段：MySQL入库与验证（第4课时，单元10—13）

### 1. 连接与建表

| 参数 | 实际值（密码打码） | 含义 |
|---|---|---|
| host | `mysql` | 课程 Docker 网络中的 MySQL 服务名 |
| port | `3306` | 容器网络中的 MySQL 端口 |
| user | `student` | 课程教学账号 |
| password | ****** | 教学账号密码（截图已打码） |
| database | `smartpark_lab` | 课程教学数据库 |

- 为什么host使用服务名而不是localhost：JupyterLab 和 Scrapy 运行在 `course-workspace` 容器里，`localhost` 指这个工作区容器自己；MySQL 在另一个容器 `smartpark-student-mysql-1` 中，必须用 Compose 网络里的服务名 `mysql` 才能解析到数据库容器。
- 建表执行结果；已有表是否保留：执行 `CREATE TABLE IF NOT EXISTS tangshi (...)` 成功；`IF NOT EXISTS` 保证已有同名表时只保留、不清空，本轮之前表内 0 条（首次建表）。
- 表中id的作用：`id INT PRIMARY KEY AUTO_INCREMENT`，数据库自动生成唯一编号，作为每条记录的主键；INSERT 时不必也不应自己填写。

**截图：** 配置（密码打码）、建表及本轮入库前条数。

![数据库配置、建表与入库前条数](images/10-db-config-table.png)

（`images/10-db-config-table.png`：Notebook 的数据库准备单元用 `runpy.run_path` 读取 `settings.py` 得到连接参数，打印时把 password 显示为 `******`；建表语句、`SELECT COUNT(*)` 与“本轮入库前条数： 0”都在同一单元的输出里。）

![settings.py 数据库配置与管道启用](images/12-settings.png)

（`images/12-settings.png`：`settings.py` 底部，`ITEM_PIPELINES = {"shici.pipelines.MySQLPipeline": 300}` 启用管道，下面是 `MYSQL_DB_HOST/PORT/USER/PASSWORD/NAME` 五个配置；密码一行已用黑块遮挡。）

### 2. 管道与字段对应

- 连接在哪个方法建立：`open_spider(self, spider)`，爬虫启动时建立一次连接和游标，不为每首诗重复连接
- 单条数据在哪个方法处理：`process_item(self, item, spider)`，每收到一条完整 Item 执行一次 INSERT
- 管道类怎样在settings.py中启用：`ITEM_PIPELINES = {"shici.pipelines.MySQLPipeline": 300}`，键是“包路径.类名”，`300` 是执行顺序（越小越先），不是采集数量
- `commit()` 和 `return item` 分别有什么作用：`commit()` 把本条 INSERT 提交到数据库，不提交则连接关闭时数据可能丢失；`return item` 把 Item 交回 Scrapy，让后面的管道或导出器（本次的 JSON 导出）仍能拿到这条数据

| SQL列名（按顺序） | 对应Item键 | 对应values中第几个值 |
|---|---|---|
| name | `item["name"]` | 第1个 |
| author | `item["author"]` | 第2个 |
| content | `item["content"]` | 第3个 |

**截图：** 管道代码、参数化SQL及启用配置。

![MySQLPipeline 代码](images/11-pipeline-code.png)

（`images/11-pipeline-code.png`：红框内 `values = (item["name"], item["author"], item["content"])` 与 `sql = "INSERT INTO tangshi(name,author,content) VALUES(%s,%s,%s)"`、`self.db_cur.execute(sql, values)`。三个 `%s` 与元组三个值、三个列名一一对应；SQL 用参数占位而不是字符串拼接，诗句里的引号和标点不会破坏语句。）

### 3. 本轮入库核对

- 本轮实际运行命令：
  ```bash
  scrapy crawl tangshi -O data/tangshi_mysql.json -s FEED_EXPORT_FIELDS=name,author,content -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase4.log
  ```
- 入库前条数：0
- 入库后条数：10
- 本轮新增条数：10
- 本轮JSON路径和条数：`data/tangshi_mysql.json`，10 条，三个业务字段均非空
- 复跑验证：为确认“重复运行会重复入库”，在核对完成后又执行了一次同样的命令，得到入库前 10、入库后 20、本轮新增 10，表内累计 20 条（两轮内容相同）。Notebook 中当前保存的核对输出就是这次复跑（`入库前： 10 入库后： 20`），第一次运行的 `0 → 10` 见下方截图。
- 最后10条数据库记录与JSON是否逐字段一致：一致（两边都按 `(name, author, content)` 组成元组，排序后比较相等）
- 是否出现ERROR或弃用警告，分别怎样处理：`phase4.log` 中 `item_scraped_count: 10`，**没有 ERROR**；出现 3 条 `ScrapyDeprecationWarning: MySQLPipeline.open_spider()/process_item()/close_spider() requires a spider argument ...`，属于 Scrapy 2.19 对管道方法签名的弃用提示，不影响运行，本次未修改，只在报告中记录。
- 若误运行多次、站点变化或未达到10条，如实说明：本轮只运行了一次入库爬虫，没有重复运行；爬虫的请求去重只在一次运行内生效，MySQL 不会跨运行去重，`-O` 只覆盖 JSON 文件、不会清空数据库表。

**截图：** 前后计数与逐字段比较结果。

![本轮入库核对](images/13-db-check.png)

（`images/13-db-check.png`：Notebook 的入库核对单元先校验 JSON 10 条三字段非空，再查询 `COUNT(*)` 与最后 10 条；截图是**第一次运行**的输出：“入库前： 0 入库后： 10”“本轮新增： 10”“验证通过：本轮新增10条，数据库与JSON逐字段一致”，并打印数据库最后一条为 `('行宫', '元稹', '寥落古行宫，宫花寂寞红。白头宫女在，闲坐说玄宗。')`。之后又复跑一次，Notebook 现存的输出变为 `入库前： 10 入库后： 20`。）

## 四个代码理解题

1. 找到获取所有诗词节点和提取名称、作者的代码，解释 `response.xpath()` 与 `row.xpath()` 的区别。

   答：`rows = response.xpath("//div[@class='typecont']/span")[:10]` 是在整张列表页里定位，返回 10 个 `span` 选择器；循环里 `row` 是其中一首诗，`row.xpath("./a/text()")`、`row.xpath("./text()")` 只在 `row` 这个节点内部查找（`./` 表示当前节点）。区别在于查找范围：`response.xpath()` 从整页根节点开始，`row.xpath()` 从当前诗节点开始。正因为用了 `row.xpath()`，10 次循环才会得到 10 首不同的诗；若在循环里写 `response.xpath("./a/text()")`，每次都会取到第一首。

2. 找到详情Request和回调函数的代码，说明Item怎样从列表页传给详情页，以及完整Item在哪里输出。

   答：列表回调中先建好 `item` 并填入 `name`、`author`，然后
   ```python
   yield scrapy.Request(url, meta={"kk": item}, callback=self.parse_detail)
   ```
   Item 被放进这条请求的 `meta` 字典（键名 `kk`）；Scrapy 把请求发出去、收到详情响应后调用 `parse_detail`，方法开头 `item = response.meta["kk"]` 取回同一个 Item，补上 `content`。完整 Item 只在 `parse_detail()` 末尾 `yield item` 一次；列表回调里第二阶段的 `yield item` 已删除，否则会多出 10 条没有正文的记录。

3. 找到正文XPath和清洗代码，解释为什么使用 `string(...)`，怎样验证没有漏掉后半首诗。

   答：正文取自
   ```python
   content = response.xpath("string(//div[@class='contson'])").get()
   ```
   `string()` 会把节点及其后代的所有文本拼成一个字符串，因此 `<br>` 前后的“寥落古行宫，宫花寂寞红。”和“白头宫女在，闲坐说玄宗。”都会保留；只用 `/text()` 则只得到 `<br>` 前的一半。验证方法：在详情页源代码确认 `contson` 容器内确有 `<br>`（见 `images/07-detail-html.png`），再在 JSON 中按诗名找到该诗，检查正文同时包含首句和末句；本次抽查了行宫、相思、山中送别三首，`<br>` 前后诗句都在，且“山中送别”的异文注释也保留。

4. 找到INSERT和提交代码，说明三个字段怎样对应SQL占位符；解释为什么重复运行仍可能重复入库，以及 `-O` 是否会清空数据库。

   答：
   ```python
   values = (item["name"], item["author"], item["content"])
   sql = "INSERT INTO tangshi(name,author,content) VALUES(%s,%s,%s)"
   self.db_cur.execute(sql, values)
   self.db_conn.commit()
   ```
   元组第 1 个值对应第一个 `%s` 和 `name` 列，第 2 个对应 `author`，第 3 个对应 `content`，顺序不能错。重复运行会重复入库，是因为 Scrapy 的请求去重（`dupefilter`）只作用于**同一次运行**内的 URL，运行结束后去重记录清空；而 MySQL 表没有唯一约束，第二次运行会再 INSERT 10 条。`-O` 只是覆盖同名的 JSON 输出文件，不会连接数据库、更不会 DELETE 表数据，所以 JSON 仍是 10 条、数据库却变成 20 条。本次核对依赖“记录 `before_count` 后只运行一次”，没有清表凑数量。

## 问题处理与AI使用

| 实际问题或报错 | 定位证据 | 修改位置与原因 | 重新验证结果 |
|---|---|---|---|
| JupyterLab Terminal 里中文挤在一起、几乎看不清 | 第一阶段输出截图字形重叠 | 在 JupyterLab 终端设置中把字体改为 `Consolas`（14px、行高 1.2） | 重新打开终端后中文正常，第一阶段 10 组输出清晰可读 |
| 担心列表回调仍保留 `yield item` 会输出 20 条 | 对照第三阶段代码，`parse()` 里只有 `yield scrapy.Request` | 删除第二阶段列表回调的 `yield item`，完整 Item 只在 `parse_detail` 输出 | JSON 恰好 10 条，且每条都有正文 |
| `ScrapyDeprecationWarning: ... requires a spider argument` ×3 | `logs/phase4.log` 警告行，`item_scraped_count: 10`、无 ERROR | 未修改。属 Scrapy 2.19 对管道方法签名的弃用提示，课堂环境仍可运行 | 数据库新增 10 条，字段核对通过 |

- 是否使用AI；用于哪些位置：使用了 AI 辅助。用于：梳理四阶段代码结构、检查 XPath 写法、生成 Notebook 中的回读/核对代码和运行命令、整理本报告的文字。所有代码都在课程 Docker 中真实运行。
- 对AI建议怎样进行网页、代码或数据核对：XPath 部分对照浏览器“查看网页源代码”的真实节点核对（`images/03-list-html.png`、`images/07-detail-html.png`）；数据部分用 pandas 回读 CSV、用 `json.load` 回读 JSON、用 PyMySQL 查询数据库，核对记录数、缺失数、名称唯一数，以及数据库最后 10 条与 JSON 逐字段是否相等；不是只看“命令没报错”。

## 提交自查

- [x] 四阶段代码已补全，工程文件已保存。
- [x] CSV、两份JSON和必要日志完整。
- [x] Notebook保留真实统计与核对输出，未用手工数据冒充结果。
- [x] 截图与四阶段对应，解释了关键代码。
- [x] 保留已有数据库数据，没有清表凑数量。
- [x] 密码与认证信息已遮挡，未混入教师答案和无关文件。
- [ ] 上传到原GitHub作业仓库，并向学习通提交原仓库链接。

未完成项及原因：本机当前无法直接连接 github.com（`git ls-remote` 超时），尚未执行 `git push`；需要把 `lab04/` 复制到仓库目录后在能访问 GitHub 的环境推送，再向学习通提交仓库链接。其余文件、截图与核对输出均已就绪。
