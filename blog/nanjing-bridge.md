[← 工程笔记](./README.md)　 /　 Open Nanjing 3D

# 给南京加一座桥，代码应该写在哪？

打开[南京 3D 沙盘](https://yuhangwu97.github.io/open-nanjing-3d/)，把视角沿长江移动。南京长江大桥和五桥都要画桥面、桥墩和引桥，但如果把它们写进同一个越来越长的场景初始化函数，改动一座桥时就得先读懂另一座。

在 [Open Nanjing 3D](https://github.com/yuhangwu97/open-nanjing-3d) 里，可以沿着三个文件读懂一座桥如何进入沙盘。

## 先看地图里有什么

[地标注册表](https://github.com/yuhangwu97/open-nanjing-3d/blob/main/src/landmarks/index.js) 把长江大桥和五桥分别导入为 `bridge` 和 `fifthbridge`，再把它们放进同一个数组。这里能读到地标清单，桥墩尺寸和材料参数则留在各自的模块里。

新增地标时，模块需要提供一个标识、一个名字和一个构建函数。下面是接口示意，省略了实际建模。

```js
export default {
  id: 'example-bridge',
  name: '示例桥',
  build(scene, ctx) {
    // 在这里创建桥体并加入场景
  }
}
```

## 再看桥本身

打开[长江大桥模块](https://github.com/yuhangwu97/open-nanjing-3d/blob/main/src/landmarks/bridge.js)，能看到一个很具体的分工。桥要用到引桥坡道，也要用到树木和栏杆。模块从[几何工具库](https://github.com/yuhangwu97/open-nanjing-3d/blob/main/src/core/geo-builder.js) 引入这些构件，再决定它们在这座桥上的位置。

试着做两个小改动，就容易理解这个边界了。

- 想把某一段栏杆往江边挪半米，先看这座桥在哪里放置栏杆。
- 想改变所有同款栏杆的立柱形状，去看共享构件，同时检查其他引用它的地标。

最后回到沙盘，从远处检查桥和江岸的相对位置，再靠近看引桥与道路有没有断开。一座桥单独看比例正确，放回城市里才看得出它能不能接上路。

[上一篇，AI 编程的停止条件](./loop-checks.md) · [下一篇，大桥骑行](./bridge-ride.md) · [返回主页](https://github.com/yuhangwu97)
