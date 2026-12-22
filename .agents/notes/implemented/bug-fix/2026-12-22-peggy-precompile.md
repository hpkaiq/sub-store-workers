# Agent Note: Peggy 预编译保留解析器模块接口

Status: implemented

## Problem

Sub-Store 2.45.0 的 Loon 解析模块包含命名导出，Loon、Surge 和 Quantumult X 在调用生成的解析器时还会传入辅助函数。Workers 原先用仅导出默认解析器的模板替换整个模块，导致 Loon 命名导入无法打包，解析器也丢失了原有的选项。

## Decision

构建时将上游模块里的 `peggy.generate(grammars)` 替换为生成的解析器表达式。保留原模块的导出、相对导入和 `parse()` 包装层。已识别的文法遇到无法替换的生成调用时，构建直接报告源文件。

## Alternatives considered

- 在替换模板中补齐 Loon 的导出可以解除当前打包错误。这个做法还需维护上游各模块传入的辅助函数，下一次上游新增选项时容易再次遗漏。

## Consequences

插件依赖上游文法字符串和生成调用的现有写法。上游修改写法时需要同步调整预编译入口。Sub-Store 2.44.51 和 2.45.0 均通过构建。在 2.45.0 的 Workers 产物中，Loon 节点解析保留 `interface` 和 `allow-other-interface`，Surge 节点转换和分享下载也正常。
