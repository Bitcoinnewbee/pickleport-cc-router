# 川行接入 cc-router

按手里的密钥分组选一个配置。两个配置可以分开使用。川行是独立的第三方服务，仅供成年人学习和工作使用，需要充值，按实际用量计费。

| 手里的川行密钥 | 应选的目录 | 协议 |
| --- | --- | --- |
| GPT 分组 | [pickleport-openai](./pickleport-openai/provider.yaml) | OpenAI Responses |
| Claude 分组 | [pickleport-claude](./pickleport-claude/provider.yaml) | Anthropic Messages |

**兼容性待实测。** 已检查配置文件的字段和地址，尚未在 cc-router 中用真实密钥验证模型列表及对话。两个配置均标记为 `untested`。

## 第一次连接

1. 在自己管理的电脑上打开 cc-router 的插件页，选择「从文件夹加载」。选上表对应的子目录，里面应当只有 `cc-router-plugin.json` 和 `provider.yaml`。
2. 确认说明中的密钥接收域名只有 `pickleportapi.com`。若出现其他域名，先取消安装。不要把密钥写在配置文件里。
3. 添加订阅，选择「川行（GPT）」或「川行（Claude）」，在自管的本地网关里填写对应分组的密钥，刷新模型列表。选择当前分组可用的模型。
4. 确认[模型和价格](https://pickleportapi.com/pricing)后，如要验证对话，可发送「只回复 OK」。生成会按量扣费。记下时间和模型，到川行的使用记录中核对。

如果能列出模型却没有回复，请先核对分组、完整模型名和余额。不要用重复充值来排查报错。需要帮助时，只提供工具名、模型名、时间和错误码，不要提供密钥或聊天内容。

[川行接入说明](https://pickleportapi.com/help) · [使用范围](https://pickleportapi.com/help#service-notice) · [cc-router 社区的厂商配置说明](https://github.com/finch-xu/cc-router-community/blob/main/docs/provider-api.md)
