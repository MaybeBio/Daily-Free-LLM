<h1 align="center">⛏️ 免费 LLM API</h1>

<p align="center">收集、探活、追踪免费 LLM API，聚合成一个本地 OpenAI 兼容端点。</p>

<p align="center"><a href="https://maybebio.github.io/Daily-Free-LLM/"><img alt="panel: live" src="https://img.shields.io/badge/panel-live-5eead4?style=flat-square"></a> <img alt="Python 3.10+" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white&style=flat-square"> <img alt="dependencies: 0" src="https://img.shields.io/badge/dependencies-0-34d399?style=flat-square"> <img alt="OpenAI compatible" src="https://img.shields.io/badge/API-OpenAI%20compatible-10a37f?logo=openai&logoColor=white&style=flat-square"></p>

<p align="center"><code>free-llm</code> · <code>openai-api</code> · <code>gateway</code> · <code>zero-dependency</code> · <code>self-hosted</code></p>

## 快速开始

```bash
python -m shovel update    # 抓取公开源并做差异追踪
python -m shovel probe     # 探活已配置 key + 免 key 渠道
python -m shovel serve     # 网关和面板都在 127.0.0.1:8756
```

- 网关：`http://127.0.0.1:8756/v1`（OpenAI 兼容）
- 面板：[在线](https://maybebio.github.io/Daily-Free-LLM/) / [本地](http://127.0.0.1:8756/)
- 密钥只从环境变量读取，参考 `.env.example`

没有 key 也能先用：Pollinations `https://text.pollinations.ai/openai`，AI Horde `https://oai.aihorde.net/v1`。

## 客户端

base URL 填 `http://127.0.0.1:8756/v1`，API key 任意填（设了 `SHOVEL_TOKEN` 就填它）。model 可用 `auto`、家族别名（如 `qwen`）、精确模型名，或 `provider/model`。

```bash
curl http://127.0.0.1:8756/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"auto","messages":[{"role":"user","content":"ping"}],"max_tokens":16}'
```

其他命令：`report` 重建 README/CSV/面板，`doctor` 检查配置，`bootstrap` 补种目录，`python -m unittest discover -s tests` 跑测试。

## 数据在哪

- [在线面板](https://maybebio.github.io/Daily-Free-LLM/)：搜索、筛选、实时状态
- [完整注册表](config/providers.json)：合并后的渠道与模型数据
- [每日归档](data/daily/)：每天一个目录，含 `summary.json` 和当日各源快照
- [最新快照](data/snapshots/)：每个源最近一次快照，供下一次 diff 使用
- [变更记录](data/changes.jsonl) / [历史统计](data/history.jsonl)
- `free_llm_api.csv`：扁平表，适合 Excel 或脚本处理
- [RSS](site/feed.xml)：新增/移除订阅

## 说明

- README 只做入口，不记录具体渠道数据；数据以面板和上面仓库内的文件为准。
- `verified_at` 按渠道记录，没有全表统一的核实日期。
- 灰色渠道只做风险记录，不进入网关。
- `config/providers.json` 是唯一事实源；README、CSV、面板、RSS 都由 `report` 重建。

<sub>由 `report` 自动生成。</sub>

## 其他优质信息源同样推荐参考

### 1. AI资讯源

- AIHOT
  - https://aihot.news/
  - https://github.com/KKKKhazix/AIHOT
  - https://aihot.news/free-tokens
- 白嫖大模型
  - https://haha1.cn/ai/
- 省省吧
  - https://sheng.ganfan.work/offers?section=ai   
- V2EX AI 版
  - https://www.v2ex.com/go/openai
  - https://www.v2ex.com/go/claude
- 今日热榜AI模块
  - https://tophub.today/c/ai
- 中文AI 三大顶会(+公众号)
  - 新智元: https://aiera.com.cn/
  - 机器之心: https://www.jiqizhixin.com/
  - 量子位: https://www.qbitai.com/
- readhub AI
  - https://readhub.cn/news/ai

### 2. 技术/极客资讯源

- Linux D站: AI 工具与提示词、羊毛福利、开源分享、技术问答
  - https://linux.do/
- Hacker News: 前沿科技、开源项目、硅谷创业、深度技术博客
  - https://news.ycombinator.com/
- V2EX: 创意工作者与程序员聚集地
  - https://www.v2ex.com/
- Lobsters: 计算机科学与软件工程的技术链接聚合与讨论社区
  - https://lobste.rs/
- Hugging Face: AI 模型、数据集、开源社区
  - https://huggingface.co/
- Slashdot: 简短的技术新闻摘要与链接，涵盖开源软件、编程、科学、安全与互联网文化等领域
  - https://slashdot.org/
- NodeSeek: VPS 测评、主机促销、网络线路（CN2/BGP）、域名交易
  - https://www.nodeseek.com/
- HostLoc: 全球主机交流论坛，偏重 VPS 与站长圈
  - https://www.hostloc.net/
- 机器之心
  - https://www.jiqizhixin.com/
- 量子位
  - https://www.qbitai.com/
- 新智元
  - https://aiera.com.cn/
- Reddit: AI、开源、编程、科技、创业等主题的社区
  - https://www.reddit.com/
  - Reddit AI板块, 各种论坛
- Stack Overflow: 编程问答社区，涵盖各种编程语言、框架和技术
  - https://stackoverflow.com/
- GitHub Trending: GitHub 上的热门开源项目和趋势
  - https://github.com/trending
- 数字居民论坛: 专注于跨境数字生活、海外金融工具与通信资源的中文小众交流社区
  - https://shuzijumin.com/
- Daily.dev: 基于个人技术栈的个性化开发者资讯
  - https://daily.dev/
