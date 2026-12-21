# MySQL SNF

本仓库维护 MySQL 的 SNF（Syntax Normal Form）语法定义。`.snf` 源文件按 SQL 语句组织，可供阅读，也可编译后用于语法编辑器和 SQL 生成器。

## 版本基线与覆盖范围

以 [MySQL 9.7 LTS SQL Statements](https://dev.mysql.com/doc/refman/9.7/en/sql-statements.html) 为基线。每个 `.snf` 文件首行链接到对应的官方语法页。使用 MySQL 8.4 LTS 时，应按连接版本选择适用的 `CASE` 和子句；部分功能还取决于产品版本、插件或存储引擎。

模板覆盖的语句族见下方目录，也包含 JSON 二元性视图、掩码策略和复制管理等特有语法。存在模板不代表覆盖该语句的所有变体，也不代表 [Winds Studio](https://cnb.cool/winds/studio) 已开放对应操作。

## 目录

- `create/`、`alter/`、`drop/`：数据库对象的创建、修改与删除。
- `query/`：查询与 DML。
- `transaction/`：事务与锁定。
- `auth/`：账户、角色与授权。
- `compound/`：存储程序复合语句。
- `replication/`：复制与二进制日志控制。
- `other/`：预处理、维护、管理及实用语句。
- `scripts/`：结构检查与回归工具。

## 使用

使用 [snf-parser](https://github.com/SyntaxNF/parser) 读取 `.snf` 文件，选择顶层入口，再由消费方提供标识符、表达式、类型和语句体等输入。SNF 记号、定义指令与 AST 接口统一见 [parser 使用说明](https://github.com/SyntaxNF/parser#使用)和 [SNF 参考](https://github.com/SyntaxNF/parser/blob/main/docs/snf-reference.md)。

同一语句的变体使用 `CASE`。版本判断、操作映射、分支限制、输入处理、权限与执行均由消费方负责。Studio 通过 Git 子模块引用本仓库，在集成工作区编译和发布 `.snf.json`。

生成器应遵循 [parser 的生成约定](https://github.com/SyntaxNF/parser/blob/main/docs/snf-reference.md#生成时的分组间隔)，并清理模板结构产生的 SQL 圆括号内尾逗号，保留调用方提供的输入文本。

## 方言输入约定

- MySQL 专属输入保留 `account`、`auth_plugin`、`charset`、`engine` 等领域名称。
- 表达式、存储程序正文与嵌套查询按所在 SQL 上下文提供完整内容；列表成员数量按具体语句要求填写。
- `STATEMENT` 类别使用大写语句或对象名称，如 `SELECT`、`TABLE`；通用语句与复合语句类别为 `SQL`、`COMPOUND`。

## 维护与检查

维护时先阅读 [AGENTS.md](AGENTS.md)。定义文件放入对应语句目录，文件名使用小写和连字符；首行保留官方来源，不手工修改或提交生成的 `*.snf.json`。

以下检查按需运行，验证 SNF 结构和生成行为，不执行数据库 SQL。

使用 Node.js 22，先安装并构建 parser，再显式指定本地构建。本仓库无需安装依赖：

```sh
(cd /absolute/path/to/parser && pnpm install --frozen-lockfile && pnpm build)
export SNF_PARSER_WORKTREE_MODULE=/absolute/path/to/parser/dist/esm/index.mjs
npm run validate
npm test
```

`npm run validate` 执行结构检查，`npm test` 执行回归检查；`validate:snf` 和 `test:regression` 是对应入口。脚本必须通过 `SNF_PARSER_WORKTREE_MODULE` 加载 parser，修改 parser 后需重新构建。

调整共享检查约定时，同步使用同一套检查脚本的方言仓库。

## 许可证

[MIT](LICENSE)，Copyright (C) 2020-present, baskwind。
