# de-AI：学术写作去 AI 味 skill

根据自己修改 AI 生成论文的经验整理的写作规范，用于消除大语言模型常见的套话、播音腔、媒体比喻与模板结构，使中文学术论文行文平实、准确、克制。

## 内容

```
de-ai-academic/
├── SKILL.md              # 中文去 AI 味：八条红线、替换速查表、执行流程、交付前自检
└── references/
    └── zh-to-en.md       # 中译英防“AI 回弹”规则（仅翻译时读取）
de-ai-academic.zip        # 打包好的 skill，可直接上传到 Gemini 网页端
```

## 触发方式

提到“去AI味”“降AI痕迹”，或直接调用 `de-ai-academic` skill。触发后回复第一行会显示“调用了 de-ai-academic skill”。

## 使用

- **Gemini 网页端**：Customize（或 Settings）→ Skills → Create → Upload，上传 `de-ai-academic.zip`。
- **Antigravity / Gemini CLI**：将 `de-ai-academic/` 文件夹复制到 `~/.gemini/config/skills/` 下。
- **其他支持 SKILL.md 的工具**：将 `de-ai-academic/` 文件夹放入对应的 skills 目录。
