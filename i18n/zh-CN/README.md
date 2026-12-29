# OXP：Ounce eXtended Package

[English](../../README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Italiano](../it/README.md) · [Deutsch](../de/README.md) · [Português (Brasil)](../pt-BR/README.md) · **简体中文** · [Русский](../ru/README.md)

> 本文译自[英文原文](../../README.md)。如有出入，以英文版为准。

OXP 是一种文件格式，可将 Switch 或 Switch 2 游戏的完整转储保存在**单个 `.oxp` 文件**中：游戏本体、DLC、语言、徽标、说明书和签名。数据经过压缩，每个部分都可以校验。

它用于取代 NUP。早期草案名为 NEP。

> **状态：0.6 草案。** 格式仍可能发生不兼容的变更。

## 为什么需要它

NUP 把游戏描述为 `exefs` 和 `romfs` 两个文件夹，但主机使用的内容不止这些。OXP 按照主机的方式来描述游戏：

| | NUP | OXP |
| :--- | :--- | :--- |
| 启动徽标 | 没有规定的位置 | 有专门的节 |
| 说明书和法律信息 | 没有规定的位置 | 各有专门的节 |
| 代码签名 | 不保存 | 与 `main.npdm` 一起保存，并声明其状态 |
| Switch 2 Edition | 每个文件只有一个游戏本体 | 包含 A 和 B 两个程序 |
| 损坏检测 | 按文件 | 按块，可准确知道哪些内容受影响 |
| 压缩 | 按文件，可选；KaiDump 不使用 | zstd，分块压缩，可独立读取 |
| 重复数据 | 按文件定位 | 相同的块可以只保存一次 |
| 索引损坏 | 没有第二份副本 | 文件末尾有一份副本 |
| 同一游戏、不同工具 | 文件顺序由各工具决定 | 顺序固定，并有基于内容的标识 |

NUP 在一个重要方面仍然领先：已经有工具可以加载它。完整的比较（包括 NUP 更好的地方）见[为什么选择 OXP](why-oxp.md)。

## `.oxp` 里有什么

```text
文件头
程序表        游戏本体、更新、DLC，或一对 A/B 程序
语言表
节索引        Code、Data、Control、Logo、Manual、Legal、签名、语言
块表          每个块的位置、大小和 SHA-256
数据          独立的 zstd 块
索引副本      第一份损坏时用于恢复
```

## 校验文件

校验工具有自己的仓库 [oxp-verify](https://github.com/OunceGang/oxp-verify)，并链接在本仓库的 `tools/` 下。需要 Node 22.15 或更高版本，没有其他依赖。

```bash
git clone --recurse-submodules https://github.com/OunceGang/OXP.git
cd OXP
node tools/oxp-verify/oxp-verify.mjs game.oxp
```

如果你已经克隆了本仓库，而 `tools/oxp-verify` 是空的，请运行 `git submodule update --init`。

最后会显示 `VALID`（有效）或 `INVALID`（无效）；如有损坏，还会列出受影响的文件。

## 文档

| 文档 | 用途 |
| :--- | :--- |
| [为什么选择 OXP](why-oxp.md) | 缘由、与 NUP 的比较、设计决策和局限 |
| [OXP 文件的内部结构](structure.md) | 格式概览，无需通读整个规范 |
| [实现 OXP](implementing.md) | 编写或读取 `.oxp` 文件的指南 |
| [规范](../../SPEC.md)（英文） | 逐字节的规范性参考 |
| [更新日志](../../CHANGELOG.md)（英文） | 版本历史 |
| [参与贡献](../../CONTRIBUTING.md)（英文） | 提交变更建议、测试和转储信息 |
| [oxp-verify](https://github.com/OunceGang/oxp-verify)（英文） | 校验工具：用法、结果以及它不检查的内容 |

## 工具支持

| 工具 | 写入 OXP | 读取 OXP |
| :--- | :--- | :--- |
| KaiDump（开发版） | 是 | 否 |
| [oxp-verify](https://github.com/OunceGang/oxp-verify) | 否 | 是，仅用于校验 |

一个真实的 Switch 2 游戏转储（75,238 个数据文件）占用 7.83 GiB，未压缩时约为 8.56 GiB，并通过了所有检查。它是在格式更名之前制作的，之后转换为 OXP，转换只改动了文件头。

## OXP 不做什么

- 它不是安装格式：主机无法直接打开 `.oxp`。
- 它不保存 ticket、卡带证书或主机密钥。

本仓库只包含文档和指向校验工具的链接，不包含游戏、密钥或固件，也不接受此类内容。

## 许可证

OXP 是公开、自由的规范。本仓库中的所有内容，包括规范和指南，均采用 [MIT 许可证](../../LICENSE)：任何人都可以出于任何目的使用、实现、修改和分享。

请仅将 OXP 这一名称和 `.oxp` 扩展名用于遵循[规范](../../SPEC.md)的文件和工具。如果你以不兼容的方式修改了格式，请换用另一个名称和另一个魔数，以免两者混淆。这是一项请求，不是许可证的附加条件。
