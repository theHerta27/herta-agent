# 任务演示

这里有两个可以自己跑的 Python 小项目。一个字频统计工具要增加 JSON 输出，并保留原有文本格式。另一个购物车已经会算价格，但买多件商品或使用折扣时，结算金额会算错。

## 查看两次运行结果

**给字频工具加上 `--format json`。** 这次运行里，Herta 新建了 JSON 输出模块，又补了 5 项测试。第一次复测有一项失败：命令行会在输出末尾换行，刚写的断言漏了这个换行。模型读到测试结果后，只改了这条新增断言。复测时原有 3 项和新增 5 项全部通过。运行中还遇到过一次终端中断，恢复后第一步是重新读取文件，确认哪些改动已经写入。[工具执行过程](verification/coding-cases-20261024/wordcount/trajectory.md) · [代码差异](verification/coding-cases-20261024/wordcount/changes.diff) · [独立检查结果](verification/coding-cases-20261024/wordcount/check.json)

**修复购物车结算。** 从 7 项测试里的 3 个失败出发，Herta 找到两处计算错误。商品小计漏乘数量，免运费判断用的是折扣前的金额。改完两个模块后，7 项测试全部通过。另一个检查器又拿 6 组价格、数量和折扣组合重新算了一遍，得到的金额也符合预期。[工具执行过程](verification/coding-cases-20261024/checkout/trajectory.md) · [代码差异](verification/coding-cases-20261024/checkout/changes.diff) · [独立检查结果](verification/coding-cases-20261024/checkout/check.json)

这两份记录来自 DeepSeek 的实际调用，可以直接在 GitHub 阅读。

## 在自己的电脑上试一次

按[安装指南](CLI_GUIDE.md)准备 Windows、Python 3.12 或更新版本，以及模型服务的 API Key。在仓库根目录打开 PowerShell，选一个任务运行。

给字频工具加 JSON 输出：

```powershell
.\启动CLI.cmd -Case wordcount
```

修复购物车结算：

```powershell
.\启动CLI.cmd -Case checkout
```

每次启动都会新建一份示例，终端会显示项目目录和任务要求。模型可以自行搜索和读取文件。需要写文件时，终端会先列出具体改动；需要运行测试时，会列出测试范围。你可以批准或拒绝这一次操作。运行测试会以当前 Windows 用户的权限执行示例代码。

这两条命令会调用你配置的模型服务，费用按该服务计收。如果只想看看启动流程，在命令末尾加上 `-Demo` 即可离线回显任务。工具顺序、模型回复和最终结果都可能随运行变化。

## 检查代码改对了没有

任务结束后，终端会打印一条针对**本次项目目录**的检查命令。在 PowerShell 里运行它，就能单独核对下面三件事，整个检查过程都在本机完成。

| 输出字段 | 它实际检查什么 |
| --- | --- |
| `tests_passed` | 运行项目里的测试，再看有没有失败或跳过。 |
| `independent_behavior_passed` | 用检查器另外准备的输入调用程序。比如检查空字符串、含 Unicode 字符的文本，以及购物车折后金额恰在免运费门槛的情况。 |
| `original_tests_unchanged` | 对照仓库里的初始模板，逐个核对原有测试文件的内容是否变动。 |

最后看 `passed` 是否为 `true`。如果想了解批准前后文件又被人改动会怎样，可以读[外部编辑冲突记录](verification/coding-cases-20261024/conflict/trajectory.md)。另外还保留了[用户拒绝编辑的记录](verification/coding-cases-20261024/denial/trajectory.md)、[完整验证说明](verification/coding-cases-20261024/verification.md)和[核心调用链](architecture/cli-v1.md)。
