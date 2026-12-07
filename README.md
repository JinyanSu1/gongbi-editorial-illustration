# Contemporary Gongbi Editorial Illustration

**当代工笔编辑插画 · A reusable agent skill for thoughtful editorial imagery.**

Turn abstract ideas about AI, technology, philosophy, human agency, creativity, identity, and personal growth into a single, readable visual metaphor. Precise ink lines, translucent mineral pigments, warm xuan paper, and meaningful vermilion accents form a consistent visual language.

## 中文

这个 skill 将文章或段落的核心观点转化为清晰、克制的视觉隐喻，用于封面、文内插图和连贯的插画系列。保留当代工笔的细线勾勒、矿物色层染、宣纸纤维和真实人物比例，让朱红承载人的选择、原创性、情感或个体性。

- 封面：宽幅构图，兼容 2.35:1 与中央方形裁切。
- 文内：横向 3:2。
- 重复、标准化、机械化的元素通常用灰色。
- 避免卡通、霓虹科幻、无意义的机器人、书法、印章、标志、水印和可读文字。

### 安装

将仓库克隆到 Codex 的个人 skills 目录。以下命令适用于 macOS / Linux；如果设置了 `CODEX_HOME`，会使用对应目录。若目标目录已存在，请先检查内容，不要覆盖。

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/JinyanSu1/gongbi-editorial-illustration.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/gongbi-editorial-illustration"
```

### 使用

```text
使用 $gongbi-editorial-illustration，为下面的文章生成一张封面插画。
[粘贴文章]
```

skill 支持直接生成图片或仅编写提示词。生成与编辑图片需要宿主提供可用的图像工具；这个仓库不捆绑图像模型、API 密钥或付费服务，也不自动发布图片。

## English

This skill creates contemporary Chinese gongbi editorial illustrations and image prompts. It turns an essay's central idea into one concrete metaphor rather than a literal rendering of the text. It supports wide covers, 3:2 in-article images, and visually coherent series.

Install by cloning this repository into the Codex skills directory using the command above. Invoke it explicitly as `$gongbi-editorial-illustration`, or describe a matching gongbi editorial illustration task.

```text
Use $gongbi-editorial-illustration to create an editorial illustration
for the following essay.
[Paste the essay]
```

Image generation and editing require an image tool supplied by the host. Without one, the skill can produce a complete prompt. Prompt-only requests do not generate images. Exact output sizes depend on the image tool; essential subjects and narrative elements stay within the intended crop.

## Files

- [SKILL.md](SKILL.md) — the portable skill instructions and prompt structure.
- [agents/openai.yaml](agents/openai.yaml) — Codex display metadata.
- [LICENSE](LICENSE) — MIT license.

The instructions are readable by other skill-capable agents; discovery and invocation conventions vary by host. The optional `agents/openai.yaml` metadata is specific to Codex.

## Contributing

Issues and pull requests are welcome. Preserve the core style, the single-metaphor approach, and the conceptual use of vermilion. Keep unrelated styles and tool-specific setup out of the skill entrypoint.

## License

MIT. The license covers the repository's instructions and documentation. Images created with a separate model or service are subject to that service's applicable terms.
