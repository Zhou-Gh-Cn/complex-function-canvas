# 复变函数画布 · Complex Function Canvas

> 当前版本：**v1.0.0**

一个单文件、零依赖的复数函数可视化工具：打开网页即可输入任意复变函数，查看色相图与三维曲面。

**在线使用：** https://zhou-gh-cn.github.io/complex-function-canvas/

## 功能

- **色相图（domain coloring）**：色相表示辐角（arg = 0 为正红），明暗表示模长；叠加相位等值线（每 π/8）与模长等值线（每倍频），线宽随梯度自动收细。
- **三维曲面**：可切换 `|f|`、`Re f`、`Im f` 三种高度，支持拖动旋转、滚轮缩放、自动旋转。
- **表达式解析**：递归下降解析器，支持隐式乘法（`2z`、`(z+1)(z-1)`）、右结合幂 `^`、一元负号，以及 `exp / log / sqrt / sin / cos / tan / sinh / cosh / tanh / abs / arg / conj / re / im` 与常量 `i`、`pi`、`e`。
- **交互**：拖动平移、滚轮以光标为中心缩放、双击复位，指针位置实时显示 `z` 与 `f(z)`。
- **分享与导出**：URL hash 记录函数、视图与投影参数；一键保存 PNG。

## 预设

`z^2`、`z^3 - 1`、`1/z`、`(z^2-1)/(z^2+1)`、`1/(z^5+1)`、`e^z`、`sin z`、`tan z`、`log z`、`sqrt z`、`exp(1/z)`

## 本地运行

直接用浏览器打开 `index.html` 即可，无需构建、无需依赖。

## 部署

推送到 `main` 分支后，GitHub Actions 自动发布到 GitHub Pages。

## 许可证

[MIT](LICENSE)
