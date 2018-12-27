## 构建

> ./setup.py build

## 更新 pot/po

`./setup.py build_i18n` 会从所有 dist_data 文件（包括 .desktop.in、.ui、源码文件等）更新需要翻译的字段到 `po/onboard.pot` 文件中。

`./setup.py build_i18n --merge-po` 会从 pot 文件更新所有的 po 文件。

其他相关命令详细见 [[python-distutils-extra|python-distutils-extra]]。

