# 移动车间的污染传感阵列与巡检路线切换

格子为合成区域。orientation 确认不同 intake；planMove 是请求，到位以 mounted 为准。无授权的跨转位汇总不可按比例拆。 settle 从 mounted 的时刻算起。未到位以及到位后未安定的窗口不能算确证，半开区间在 9 结束可用。

资料目录 inputs 包含 coverage.json。资料入口只检查文件和 JSON 外层格式。

## 本地运行

使用 Node.js 22 和 npm 安装锁定环境、检查资料并运行测试。

```sh
npm ci --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

可向检查入口传入另一个资料目录。输出包含相对文件名及字节数，错误会附上文件名。
