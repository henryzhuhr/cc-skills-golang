# 依赖图可视化

## go mod graph（内置）

```bash
go mod graph
```

输出：每一行包含两个以空格分隔的字段（模块及其依赖要求），格式为 `path@version`：

```
example.com/main github.com/pkg/errors@v0.9.1
example.com/main golang.org/x/text@v0.3.7
github.com/pkg/errors@v0.9.1 golang.org/x/sys@v0.0.0-20210615035016
```

## go mod why

```bash
go mod why -m github.com/some/module
```

它会显示从你的代码到该模块的最短导入路径 - 这对于理解为什么会出现某个意料之外的依赖很有用。

## 使用 modgraphviz 生成图像

使用标准库中的 `modgraphviz`。

```bash
go mod graph | modgraphviz | dot -Tpng -o deps.png
```

绿色节点代表被 MVS 选中的版本（最终构建列表中的版本）。灰色节点代表存在于需求图中、但没有被使用的版本。

## 使用 go-mod-graph 进行交互式可视化

`go-mod-graph`（samber/go-mod-graph）是一个基于 Web 的交互式依赖浏览器，支持缩放图形、模块权重指标、可搜索模块列表，以及 MVS 算法可视化。

## 补充分析

使用标准库中的 `digraph`。

```bash
# 针对 go mod graph 输出做通用图查询
go mod graph | digraph reverse example.com/some/module
```
