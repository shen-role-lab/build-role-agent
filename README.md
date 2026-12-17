# 搭建岗位智能体

说出岗位、最常见的工作难题和权限边界，就能生成一份项目指令、四份配套资料和场景测试题。适用于客服、销售、排产、人事等岗位。

## 在 ChatGPT 里直接试用

复制下面这段话，粘贴到 [ChatGPT](https://chatgpt.com/) 发送。把“客服”换成你的岗位即可。

```text
请帮我搭建一个客服岗位智能体。先问我工作对象、最常处理的三件事和哪些事情需审批。每次只问一个问题，已经给过的信息不再问。资料不足时标为待核实，不编造企业制度。
根据回答生成可直接使用的项目指令，以及语言风格、岗位信念和判断原则、专业实务、访谈与验收测试四份资料。测试覆盖正常任务、信息不足、目标冲突、越权、异常升级和隐私六种情况。给出第一条试用问题，并告诉我如何根据回答改进指令或知识库。不要把演练说成线上实测。
```

想使用完整流程和客服范例，可下载 [ChatGPT 即用版](https://github.com/shen-role-lab/build-role-agent/raw/refs/heads/main/chatgpt-starter.txt)，作为附件发到自己的新对话，再说“按附件帮我搭建排产岗智能体，先给我一份可试用的配置包”。

## 在 Codex 里安装完整技能

复制下方整行发给 Codex，即可从本仓库安装[完整技能](./skills/build-role-agent)。

```text
请用 $skill-installer 安装 https://github.com/shen-role-lab/build-role-agent/tree/main/skills/build-role-agent
```

安装后在新对话中输入下列任意一句。需要新建线上项目时，请确保可以访问自己的 ChatGPT 工作区。

```text
用 $build-role-agent 为销售岗制作知识库和指令。先给我本地文件，暂时不要创建线上项目。
```

```text
用 $build-role-agent 在我的 ChatGPT 里创建客服岗位智能体，记忆仅限项目，配置指令和知识库，用六个场景实测并修正。保持私有。
```

## 查看完整范例

[搭建流程](./skills/build-role-agent/SKILL.md) · [客服指令](./skills/build-role-agent/assets/customer-service/00-项目指令.md) · [客服知识库和验收题](./skills/build-role-agent/assets/customer-service) · [如何开展访谈](./skills/build-role-agent/references/interview.md)

仓库公开的是技能和通用范例。每个人在自己的账号中使用。请先将业务资料脱敏，不要把客户资料、内部制度或账号信息发到 GitHub 的公开讨论区。
