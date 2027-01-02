# UI, UX and design systems

## Skills, MCP servers and plugins

| Repository | Kind | Description | Stars | License | Score | Rank |
| --- | --- | --- | ---: | --- | ---: | --- |
| [GLips/Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP) | mcp-server | MCP server to provide Figma layout information to AI coding agents like Cursor | 16524 | MIT | 88 | A |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | skill | The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit,… | 135271 | Apache-2.0 | 79 | B |
| [heydamir/unslop](https://github.com/heydamir/unslop) | skill | A Claude skill that turns vibecoded, AI-looking UI into a designed interface | 36460 | CC-BY-4.0 | 79 | B |
| [southleft/figma-console-mcp](https://github.com/southleft/figma-console-mcp) | mcp-server | Your design system as an API. Connect AI to Figma for extraction, creation, and debugging. | 3784 | MIT | 78 | B |
| [21st-dev/magic-mcp](https://github.com/21st-dev/magic-mcp) | mcp-server | Give your agent taste. The 21st MCP server for your editor, formerly Magic MCP: find real UI with its code,… | 7367 | ISC | 77 | B |
| [grab/cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp) | mcp-server | TalkToFigma: MCP integration between AI Agent (Cursor, Claude Code, Codex) and Figma, allowing Agentic AI to… | 7191 | MIT | 77 | B |
| [uxKero/anydesign](https://github.com/uxKero/anydesign) | skill | Claude skill that analyzes images, websites, and Figma files and generates a structured design.md with token… | 272 | MIT | 73 | B |
| [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) | skill | Huashu Design 3.4 · 在 agent 里打一句话,拿回能交付的设计:网页 / App 原型 / App Store 宣传图 / 小红书图文 / 可编辑 PPTX / 动画 / 信息图 ·… | 33156 | MIT | 71 | B |

<details>
<summary>GLips/Figma-Context-MCP · A</summary>

MCP server to provide Figma layout information to AI coding agents like Cursor

- Useful for: Give an agent precise layout data from Figma
- Example: Paste a frame link and ask for the page
- Technology: TypeScript, typescript, figma, mcp server, node
- Hardware: unknown
- Costs: API key mentioned
- License: MIT (allowed)
- Claude Code: native, Codex: via-mcp
- Limitations: Needs a Figma access token. Limit its rights. Not all executable files were read.. Partial repository coverage.
- Review: static review only — not executed at 7591d31afb610c013b070a799fc82eb777bdf9bb

</details>

<details>
<summary>pbakaus/impeccable · B</summary>

The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.

- Useful for: Critique, polish and check interfaces made with an agent
- Example: Run a critique before delivering a page
- Technology: Rust, agent skills, node, python
- Hardware: unknown
- Costs: API key mentioned
- License: Apache-2.0 (allowed)
- Claude Code: native, Codex: native
- Limitations: Review changes before accepting them. Limited coverage: fewer than 25% of relevant files inspected.. File analysis limit reached. Some content was not inspected.. Executable code in excluded directories was not fully inspected.. Some files or tree entries were unavailable or truncated.. Not all executable files were read.. Partial repository coverage.
- Review: static review only — not executed at a4c486206b5f17c7aab885bc314046352c62877a

</details>

<details>
<summary>heydamir/unslop · B</summary>

A Claude skill that turns vibecoded, AI-looking UI into a designed interface

- Useful for: Find and fix generic, AI-looking interface choices
- Example: Run it on a landing page draft
- Technology: JavaScript, claude skill
- Hardware: unknown
- Costs: unknown
- License: CC-BY-4.0 (allowed)
- Claude Code: native, Codex: native
- Limitations: Opinionated design rules
- Review: static review only — not executed at 86c7e48a902b3ebab404a79489efdf16ae068773

</details>

<details>
<summary>southleft/figma-console-mcp · B</summary>

Your design system as an API. Connect AI to Figma for extraction, creation, and debugging.

- Useful for: Read and update a Figma design system from an agent
- Example: Compare components with their code
- Technology: TypeScript, design system, figma, node
- Hardware: unknown
- Costs: unknown
- License: MIT (allowed)
- Claude Code: native, Codex: native
- Limitations: Can write to Figma. Work on a copy first. Limited coverage: fewer than 25% of relevant files inspected.. File analysis limit reached. Some content was not inspected.. Some files or tree entries were unavailable or truncated.. Not all executable files were read.. Partial repository coverage.
- Review: static review only — not executed at 5a5d1d389a76117b9ff95e3e68b671a595897a96

</details>

<details>
<summary>21st-dev/magic-mcp · B</summary>

Give your agent taste. The 21st MCP server for your editor, formerly Magic MCP: find real UI with its code, show options, check the UI your agent wrote

- Useful for: Find interface examples and components from inside an agent
- Example: Ask for three pricing section options
- Technology: TypeScript, codex, mcp server, model context protocol, react, shadcn, ui components, node
- Hardware: unknown
- Costs: Outside service with its own plans
- License: ISC (allowed)
- Claude Code: native, Codex: native
- Limitations: Uses an outside service and an API key
- Review: static review only — not executed at 94ae77ce43bb51281e50cb892b65c868c59bff77

</details>

<details>
<summary>grab/cursor-talk-to-figma-mcp · B</summary>

TalkToFigma: MCP integration between AI Agent (Cursor, Claude Code, Codex) and Figma, allowing Agentic AI to communicate with Figma for reading designs and modifying them programmatically.

- Useful for: Read and edit Figma files from an AI assistant
- Example: Replace text across several frames
- Technology: JavaScript, claude code, codex, model context protocol, figma, node
- Hardware: unknown
- Costs: unknown
- License: MIT (allowed)
- Claude Code: native, Codex: native
- Limitations: Can write to Figma. Work on a copy first. Executable code in excluded directories was not fully inspected.. Not all executable files were read.. Partial repository coverage.
- Review: static review only — not executed at ddd90f3a6d454ea0b2fc29f1b084f50fd062b880

</details>

<details>
<summary>uxKero/anydesign · B</summary>

Claude skill that analyzes images, websites, and Figma files and generates a structured design.md with token system, component inventory, and reconstruction notes.

- Useful for: Turn a visual reference into a structured design specification
- Example: Analyse a screenshot before a redesign
- Technology: Python, design system, figma, design tokens, claude code, claude skill, python
- Hardware: unknown
- Costs: unknown
- License: MIT (allowed)
- Claude Code: native, Codex: native
- Limitations: Use references as inspiration, not for copying
- Review: static review only — not executed at d81bd8957a21c2d7fba8d2a8f4f60050d09368b5

</details>

<details>
<summary>alchaincyf/huashu-design · B</summary>

Huashu Design 3.4 · 在 agent 里打一句话,拿回能交付的设计:网页 / App 原型 / App Store 宣传图 / 小红书图文 / 可编辑 PPTX / 动画 / 信息图 · 六个候选挑三个方向 · 92 种带样张的风格库 · 该是图的地方放真图 · HTML-native design skill for Claude Code, Codex, Cursor any

- Useful for: Prototypes, slides and interface drafts from a short request
- Example: Ask for a clickable app prototype
- Technology: HTML, claude code, agent skills, codex, animation, node, python, afterEffects
- Hardware: unknown
- Costs: API key mentioned
- License: MIT (allowed)
- Claude Code: native, Codex: native
- Limitations: Main documentation is in Chinese. Executable code in excluded directories was not fully inspected.. Not all executable files were read.. Partial repository coverage.
- Review: static review only — not executed at 186aea4961e30b8104580717fddaa034828336b8

</details>

## Libraries, software and other resources

| Repository | Kind | Description | Stars | License | Score | Rank |
| --- | --- | --- | ---: | --- | ---: | --- |
| [dembrandt/dembrandt](https://github.com/dembrandt/dembrandt) | application | Extract the design system from any website in one command: DESIGN.md, design tokens, shadcn/ui and Tailwind… | 4410 | MIT | 83 | A |
| [motiondivision/motion-vue](https://github.com/motiondivision/motion-vue) | library | Motion for Vue | 2243 | MIT | 79 | B |
| [danielpetho/fancy](https://github.com/danielpetho/fancy) | library | unknown | 3407 | MIT | 72 | B |

<details>
<summary>dembrandt/dembrandt · A</summary>

Extract the design system from any website in one command: DESIGN.md, design tokens, shadcn/ui and Tailwind themes. CLI and MCP server.

- Useful for: Extract the visible design system of a website
- Example: Compare a client site with its brand guide
- Technology: TypeScript, claude code, agent skills, mcp server, tailwind, shadcn, design system, design tokens, node
- Hardware: unknown
- Costs: API key mentioned
- License: MIT (allowed)
- Claude Code: native, Codex: via-mcp
- Limitations: Do not copy a protected identity. Not all executable files were read.. Partial repository coverage.
- Review: static review only — not executed at 52330a8cbcb3d248e664841e7822885649f18977

</details>

<details>
<summary>motiondivision/motion-vue · B</summary>

Motion for Vue

- Useful for: Motion animations for Vue projects
- Example: Animate a page transition in Nuxt
- Technology: TypeScript, framer motion, animation, node
- Hardware: unknown
- Costs: unknown
- License: MIT (allowed)
- Claude Code: native, Codex: as-tool
- Limitations: Limited coverage: fewer than 25% of relevant files inspected.. Not all executable files were read.. Partial repository coverage.
- Review: static review only — not executed at 232a7f166bd36243ad08534c7bd9ca3bbd816ad8

</details>

<details>
<summary>danielpetho/fancy · B</summary>

unknown

- Useful for: Playful animated React components
- Example: Add a text effect to a creative portfolio
- Technology: TypeScript, ui components, framer motion, animation, node
- Hardware: unknown
- Costs: unknown
- License: MIT (allowed)
- Claude Code: as-tool, Codex: as-tool
- Limitations: Test accessibility and reduced motion. File analysis limit reached. Some content was not inspected.. Not all executable files were read.. Partial repository coverage.
- Review: static review only — not executed at adde0decb77b0e7e12886f9bbdab9eee1660fae5

</details>
