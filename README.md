# Duckov 贪吃的狗（Greedy Rat）

《逃离鸭科夫》(Escape from Duckov) 的特殊队友模组，Steam 创意工坊 [3607937752](https://steamcommunity.com/sharedfiles/filedetails/?id=3607937752) 的源码归档。

> 本模组原本是「野排 / 组排」模组的一个功能，后来单独拆分发布。

## 功能

- 开启后狗子每 15 秒搜索一次 30 米范围内的物资
- 512 格超大背包，不用担心装不下
- 拥有独立的特殊文本（「狗狗出击！」「贪吃的狗来也！」等）
- 鼠标中键叫它分享物资，但只有 25% 概率会同意
- 随机分配一只绿鸭或红鸭队友
- 独立跟随逻辑：不响应「立正」命令，保持更远的跟随距离

## 源码说明

`teammates.cs` 是原始实现源码，从作者的 MapLevel 模组中摘录，**未做拆分精简**——同一文件里也包含「野排 / 组排」等功能。相关实现标识：

- `GreedyRat` / `_enableGreedyRat` — 开关与状态
- `HandleRatItemDrop` — 物资上交 / 分享概率
- `SearchAroundItems` — 30 米搜索范围
- 名称替换 Harmony 补丁 — 把队友名显示为「贪吃的狗」

本仓库与 [duckov-squad-mode](https://github.com/Maj-05/duckov-squad-mode) 共用这份源码，因为二者本来就是同一个模组工程的不同功能。

## 构建

需要 .NET Standard 2.1 + 游戏程序集引用（Harmony、UnityEngine、TeamSoda.Duckov.Core）。参见 [duckov_modding](https://github.com/xvrsl/duckov_modding) 了解模组加载约定。

## 许可

MIT。游戏本体、Unity 及 TeamSoda 程序集版权归各自所有者；本仓库只包含作者编写的模组逻辑源码。
