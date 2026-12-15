# 口播脚本信息密度检测器

`wnb-script-density-detector` 是一个中文 Agent Skill。输入口播稿，它会标出哪些句子在提供新信息、哪里铺垫过长，以及前 2 秒有没有把问题说出来，最后给出逐句建议和一版带修改痕迹的口播稿。

| 输出 | 内容 |
| --- | --- |
| 五维评分卡 | 信息点密度、冗余率、节奏分布、数据和事实支撑、首句冲击力 |
| 逐句诊断 | 原句、字数、估算时长、信息值和修改建议 |
| 标记式改稿 | 删除线、增补标记、改动清单和改稿前后信息句占比 |

前 2 秒评分用于拍摄前检查文案。实际 2 秒跳出率以发布后的平台统计为准。

## 在 Codex 中使用

1. 从 GitHub 下载或克隆本仓库。用 ZIP 下载时，解压后将目录命名为 `wnb-script-density-detector`。
2. 把整个目录复制到项目里的 `.agents/skills/` 下，或放进个人的 `~/.agents/skills/`。确认安装目录里直接包含 `SKILL.md`。
3. 在 Codex 里输入 `$wnb-script-density-detector`，并附上你的口播稿。如果技能列表还没显示，重启 Codex 后再选。

```text
用 $wnb-script-density-detector 检查这段口播稿。
我的观众是第一次自己做收纳的人。重点看看前 2 秒和冗余句。

大家好，今天我们来聊聊桌面怎么收纳。
……
```

支持纯文本、带时间戳的段落和带镜头备注的稿件。默认产出 Markdown 报告。Skill 本身没有额外运行依赖或 API 密钥。[Codex Skills 文档](https://learn.chatgpt.com/docs/build-skills)

## 示例与方法

- [原创示例口播稿](examples/sample-script.md)
- [该口播稿的完整示例报告](examples/sample-report.md)
- [评分方法与来源](references/method-and-sources.md)
- [Skill 完整指令](SKILL.md)

## 开源许可

本仓库的原创内容采用 [MIT 许可证](LICENSE)。外部论文保留其原有权利。
