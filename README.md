# 卫华短视频流水线 · 技能工作台

我把短视频制作拆成创意分析、剧本、美术提示词、美术资产、分镜、逐镜视频提示词和视频任务包七个阶段。每个阶段读取绑定的技能文件，便于我在同一条流程里替换方法、重做局部并整理交付。

**[查看预置工程演示](https://ygtemple.github.io/weihua-skill-pipeline/)**

## 从这里开始

| 文件或目录 | 内容 |
| --- | --- |
| [启动流水线.bat](%E5%90%AF%E5%8A%A8%E6%B5%81%E6%B0%B4%E7%BA%BF.bat) | Windows 启动入口 |
| [package.json](package.json) | 运行与检查命令 |
| [src/](src/) | 本地服务与网页源码 |
| [skills/](skills/) | 可替换的阶段技能 |
| [config.example.json](config.example.json) | 模型配置示例 |
| [OPEN_SOURCE_BENCHMARK.md](OPEN_SOURCE_BENCHMARK.md) | 参考方案与差异说明 |
| [GUIDE.md](GUIDE.md) | 详细使用指南与资源清单 |

## 使用方法

安装 Node.js 22+ 后双击启动流水线.bat，或运行 npm start，访问 http://127.0.0.1:8177/。未配置密钥时使用内置模板；需要实时生成时，在页面分别配置文字与图像通道。详细配置和开发说明见 [GUIDE.md](GUIDE.md)。

## 当前状态

Pages 版本只浏览预置工程，实际运行和保存需要本机服务。视频阶段默认产出逐镜提示词与任务包；预置成片属于已准备的示例，不代表任意项目都能自动生成并合片。

## 参考与许可

工作台相关参考、借鉴范围与实现差异见 [OPEN_SOURCE_BENCHMARK.md](OPEN_SOURCE_BENCHMARK.md)。
