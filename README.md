# HTML 转 Markdown 与 PDF

这是一个基于 Pandoc 的本地命令行工具。它可以转换单个 HTML 文件，也可以批量扫描目录中的 `.html` 和 `.htm` 文件。工具提取 HTML 的文档内容，不运行页面 JavaScript，也不保证保留浏览器中的 CSS 布局。

## 用仓库样例开始

先确认本机能运行 `pandoc --version`。在仓库根目录执行：

```bash
./convert.sh --single tests/test_conversion.html --format markdown
```

命令读取仓库自带的 [HTML 样例](tests/test_conversion.html)，将结果写入默认的 `output/test_conversion.md`。无需先创建 `input/`。

要生成 PDF，把 `--format markdown` 改为 `--format pdf`。PDF 还需要配置指定的 LaTeX 引擎及其包和字体。默认使用 XeLaTeX，且脚本为它指定了苹方简体中文字体 `PingFang SC`。缺少该字体或 LaTeX 包时，Markdown 仍可独立转换，不能据此判定 PDF 环境可用。

[安装脚本](install.sh)仅支持 macOS。它可能下载并安装 Homebrew、Pandoc 和 BasicTeX，向 shell 启动文件追加 PATH 配置，并尝试用 `sudo tlmgr` 安装 LaTeX 包。仅转换 Markdown 时，可以使用已安装的 Pandoc，不必运行整个安装脚本。用配置命令更新配置需要 jq。

## 批量转换

```bash
mkdir -p input
# 将要转换的 HTML 文件放入 input/
./convert.sh --input input --output output --format markdown --recursive --dry-run
./convert.sh --input input --output output --format markdown --recursive
```

- 不加 `--recursive` 时仅扫描输入目录的第一层。递归模式会把子目录结构保留在输出中。
- 默认跳过已存在的同名输出文件。`--overwrite` 或配置里的 `conversion.overwrite_existing` 可以改为覆盖。
- `--dry-run` 不写出转换后的文档，但仍会检查 Pandoc，并可能创建输出目录和日志。
- 用 `--verbose` 查看详细输出。日志位于 `logs/conversion.log`，可能包含本地文件名或路径，分享前请检查。
- 转换单个文件用 `--single`。相对输入路径和输出路径都以脚本所在目录为基准，不是以调用时的工作目录为基准。

运行 `./convert.sh --help` 查看完整参数。

## 配置与验证

- [convert.sh](convert.sh) 解析命令行参数，找到输入文件并调用 Pandoc。
- [config.sh](config.sh) 读取或更新 [默认配置](config/config.json)。先用 `./config.sh --show` 查看当前设置，或用 `./config.sh --get pdf.engine` 查看 PDF 引擎。更新和重置会修改配置文件。
- [utils.sh](utils.sh) 提供日志、参数验证和配置读取等共用函数。
- [tests/test_cli.py](tests/test_cli.py) 在临时目录用 Pandoc 替身检查批量、递归、跳过、试运行和失败处理。这组测试不验证真实 PDF 排版或 Markdown 渲染。

```bash
python3 -m unittest discover -s tests -v
```

问题报告欢迎附上不含私密数据的最小样例、实际使用的命令和 Pandoc 版本。

## 许可证

原 README 标注为 MIT License。当前仓库未包含独立的 `LICENSE` 文件。
