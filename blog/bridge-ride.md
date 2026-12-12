[← 工程笔记](./README.md)　 /　 Open Nanjing 3D

# 骑行道为什么被判成了江面？

在[南京长江大桥上骑一段](https://yuhangwu97.github.io/open-nanjing-3d/?mode=ride)，按 A 或 D 就能自己转向。沿桥自动骑行时，程序知道车应该沿哪条线走。接手方向以后，每往前走一步，程序都得重新判断那块地方能不能走。

[![从桥南骑向南京长江大桥的桥头堡](../assets/bridge.jpg)](https://yuhangwu97.github.io/open-nanjing-3d/?mode=ride)

我做了个小实验。沿着地图里的北向骑行路线，从桥南起算，每米取一个点。在 Chrome 里，只靠地表颜色判断，4,758 个采样点中有 **330 个被判成了水域**。第一个出现在第 1,934 米。

## 一格像素比车道还宽

[街道模块](https://github.com/yuhangwu97/open-nanjing-3d/blob/0dc27e0fcfe1f3649202ab9cff5062d8279e7b65/src/core/streets.js)把水面、绿地和道路画到一张 4,096 × 4,096 的画布上，再读出每个像素的颜色。这样，判断脚下是哪种地表只要查一次数组。

补上江北后，画布横向要装下 29,022 米，平均每个像素对应 **7.09 米**。游戏里北向道路画了 14 米宽，自行车沿着中心线右侧 4.6 米的位置走，距离画出来的路沿只剩 2.4 米。桥边的一格像素里，既有柏油路，也可能有江水。

所以即便车把还在栏杆内，查询到的颜色也可能偏蓝。不同浏览器绘制边缘的方式有差异，误判的点数也可能不同。

## 遇到水，再量一次距离

我保留了那张画布。在大桥附近，如果查到水域，就再算一次车到北向道路折线的最近距离。

把一段路的两端记作 A、B，车的位置记作 P。先把 P 投影到直线 AB 上，再把投影限制在线段内。这样到了引桥弯道，已经走完的那段路就不会无限向前延伸。

```js
const dx = b.x - a.x, dz = b.z - a.z
const t = ((p.x - a.x) * dx + (p.z - a.z) * dz) / (dx * dx + dz * dz)
const k = Math.max(0, Math.min(1, t))
const distance = Math.hypot(p.x - (a.x + k * dx), p.z - (a.z + k * dz))
```

[路线模块](https://github.com/yuhangwu97/open-nanjing-3d/blob/0dc27e0fcfe1f3649202ab9cff5062d8279e7b65/src/data/bridge.js)拼接了 7 段北向道路，先去掉接缝处重复的点。只要有一段距离小于 6.55 米，就允许通过水域检查。这个数给半幅宽度 7 米留了 45 厘米余量，仅用于这座虚拟大桥。

## 怎么确认没把江面也放开？

[回归测试](https://github.com/yuhangwu97/open-nanjing-3d/blob/0dc27e0fcfe1f3649202ab9cff5062d8279e7b65/tests/city-life.test.js)沿路线每米检查一次。4,758 个点都必须落在桥面范围内，相邻点不能突然横跳。再到第 2,400 米，故意往右偏 40 米，这个点必须落在桥面之外。

我喜欢最后这个检查。它只加了一个采样点，却能挡住一个很诱人的修法——直接把桥附近整片水域设成可通行。

[上一篇，给南京加一座桥](./nanjing-bridge.md) · [去江北看看](https://yuhangwu97.github.io/open-nanjing-3d/?mode=jiangbei) · [返回主页](https://github.com/yuhangwu97)
