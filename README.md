# Owen's DSH Plugins

[English](./README.en.md) | 简体中文

我为 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 写的插件合集。每个插件一个独立仓库，MIT 许可。

**在线总览 → [owenzhao.github.io/dsh-plugins](https://owenzhao.github.io/dsh-plugins/)** · 右上角可切换中文 / English。插件界面跟随 DSH 的「设置 → 语言」。

| 插件 | 做什么 |
| --- | --- |
| [**@owenzhao_is_here/dsh-composer-enter**](https://github.com/owenzhao/dsh-plugin-composer-enter) | 回车只换行，⌘/Ctrl+Enter 发送；也挡住输入法转录触发的误提交，语音听写的多段内容整段保留。 |
| [**@owenzhao_is_here/dsh-desktop-notify**](https://github.com/owenzhao/dsh-plugin-desktop-notify) | 一轮跑完、被提问、等我审批、macOS 弹出屏幕录制授权时发桌面通知，点通知直接跳到那一轮回复，落定后自动撤掉。 |
| [**@owenzhao_is_here/dsh-minimax-usage**](https://github.com/owenzhao/dsh-plugin-minimax-usage) | 在输入框的模型名旁显示 MiniMax 的 5 小时限额与周限额，点开看明细；读取失败会自行重试。 |
| [**@owenzhao_is_here/dsh-model-quick-select**](https://github.com/owenzhao/dsh-plugin-model-quick-select) | 把模型菜单换成「置顶」和「常用」，思考强度按模型分别记住；官方后来新增的智能体团队协作和模型角标也一并接上；DeepSeek 官方模型按价格时段着色。 |
| [**@owenzhao_is_here/dsh-reply-language**](https://github.com/owenzhao/dsh-plugin-reply-language) | 让「设置 → 语言」也决定模型的回复语言；这段规则排在系统提示的最后，同时约束工具调用之间的进度说明、最终答复和显示在「思考」里的推理。 |
| [**@owenzhao_is_here/dsh-session-tags**](https://github.com/owenzhao/dsh-plugin-session-tags) | 给会话打彩色标签：名字和颜色一套定义，跨窗口和设备同步；锁定的标签跳过自动判定。 |

## 安装

在 DSH 的 **插件** 页面点安装，填包名 `@owenzhao_is_here/dsh-composer-enter`；或者用命令行（把 `<profile>` 换成你在用的 profile）：

```sh
dsh plugin --profile <profile> add @owenzhao_is_here/dsh-composer-enter
```

每个插件的 README 都有自己更详细的安装说明。

### 通过插件索引安装

这个仓库也发布了 DSH 的插件索引（format 1）：

```text
https://owenzhao.github.io/dsh-plugins/index.json
```

在 **插件** 页打开实验性的 **自定义插件索引**，然后到 **发现 → 添加索引源** 填上这个地址，就能一次看到这 6 个插件。索引里的版本直接来自 npm。

## 许可

MIT，见 [LICENSE](./LICENSE)。
