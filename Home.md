# FinHack 文档

> **适用读者**：所有读者 ｜ **前置**：无

从装到用，按顺序读这三篇就能把全流程跑通：

| # | 文档 | 你会得到 |
|---|---|---|
| 1 | [安装.md](https://github.com/FinHackCN/finhack/wiki/%E5%AE%89%E8%A3%85) | 环境要求、从源码安装、MySQL / Redis、验证装对了没有、各平台的报错怎么办、升级与回滚 |
| 2 | [快速开始.md](https://github.com/FinHackCN/finhack/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B) | 十分钟：新建项目 → 采行情 → 因子 → 训练 → 回测 → 模拟盘 → Web 界面，每条命令的真实输出 |
| 3 | [命令行参考.md](https://github.com/FinHackCN/finhack/wiki/%E5%91%BD%E4%BB%A4%E8%A1%8C%E5%8F%82%E8%80%83) | `finhack` 全部模块与动作：参数、必填项、示例、退出码、写错了会看到什么、环境变量开关 |

之后按主题查：

| 主题 | 文档 |
|---|---|
| Web 界面 | [Web界面.md](https://github.com/FinHackCN/finhack/wiki/Web%E7%95%8C%E9%9D%A2)——15 个页面逐一说明与截图 |
| 数据 | [数据采集.md](https://github.com/FinHackCN/finhack/wiki/%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86)（三条路、采集器用法、数据管理页）、[数据源接入规范.md](https://github.com/FinHackCN/finhack/wiki/%E6%95%B0%E6%8D%AE%E6%BA%90%E6%8E%A5%E5%85%A5%E8%A7%84%E8%8C%83)（文件契约、单位、时区、校验器）、[数据格式.md](https://github.com/FinHackCN/finhack/wiki/%E6%95%B0%E6%8D%AE%E6%A0%BC%E5%BC%8F)（项目 `data/` 下各类文件；行情文件读不出来时怎么办）、[数据库与存储.md](https://github.com/FinHackCN/finhack/wiki/%E6%95%B0%E6%8D%AE%E5%BA%93%E4%B8%8E%E5%AD%98%E5%82%A8)（SQLite / MySQL / DuckDB、换后端、整表替换、性能） |
| 因子 | [因子.md](https://github.com/FinHackCN/finhack/wiki/%E5%9B%A0%E5%AD%90)——init / run、公式语法与算子、指标库、分析、挖掘 |
| 模型 | [模型训练.md](https://github.com/FinHackCN/finhack/wiki/%E6%A8%A1%E5%9E%8B%E8%AE%AD%E7%BB%83)——特征 / 标签 / 三个日期、产物、滚动训练、模型管理 |
| 回测 | [回测与策略.md](https://github.com/FinHackCN/finhack/wiki/%E5%9B%9E%E6%B5%8B%E4%B8%8E%E7%AD%96%E7%95%A5)——策略 API、规则参数、撮合时点、两个策略目录、结果与报告、多引擎对账 |
| 模拟盘 / 实盘 | [模拟盘与实盘.md](https://github.com/FinHackCN/finhack/wiki/%E6%A8%A1%E6%8B%9F%E7%9B%98%E4%B8%8E%E5%AE%9E%E7%9B%98)、[模拟盘三张表schema.md](https://github.com/FinHackCN/finhack/wiki/%E6%A8%A1%E6%8B%9F%E7%9B%98%E4%B8%89%E5%BC%A0%E8%A1%A8schema)、[模拟盘上线检查单.md](https://github.com/FinHackCN/finhack/wiki/%E6%A8%A1%E6%8B%9F%E7%9B%98%E4%B8%8A%E7%BA%BF%E6%A3%80%E6%9F%A5%E5%8D%95) |
| 框架本身 | [架构与扩展.md](https://github.com/FinHackCN/finhack/wiki/%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%89%A9%E5%B1%95)——一条命令怎么走、怎么加模块 / 数据源 / 引擎 |
| 配置 | [配置参考.md](https://github.com/FinHackCN/finhack/wiki/%E9%85%8D%E7%BD%AE%E5%8F%82%E8%80%83)——每个配置文件的键、类型、模板默认值、说明（从模板自动生成） |
| 疑难 | [常见问题.md](https://github.com/FinHackCN/finhack/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)、[术语表.md](https://github.com/FinHackCN/finhack/wiki/%E6%9C%AF%E8%AF%AD%E8%A1%A8) |
| 贡献者 | [开发与测试.md](https://github.com/FinHackCN/finhack/wiki/%E5%BC%80%E5%8F%91%E4%B8%8E%E6%B5%8B%E8%AF%95)、[文档规范.md](https://github.com/FinHackCN/finhack/wiki/%E6%96%87%E6%A1%A3%E8%A7%84%E8%8C%83) |

其它：[CHANGELOG.md](https://github.com/FinHackCN/finhack/blob/main/CHANGELOG.md)（每次行为性改动与回滚方法）、[PRELOAD_CONFIG_GUIDE.md](https://github.com/FinHackCN/finhack/blob/main/PRELOAD_CONFIG_GUIDE.md)（回测取数与提速：universe / parquet 缓存 / 内存）。

本页里的截图与命令行输出来自一份按「快速开始」搭起来的演示项目（100 只 A 股、2019～2025 日线）；数据不同，图里的数字自然不同，演示数据的来源见快速开始一文；素材在 `assets/`。
