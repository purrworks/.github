![purrworks — small building blocks for agents with claws](https://raw.githubusercontent.com/purrworks/.github/main/assets/banner.svg)

## A little kit, not a platform.

We make small, composable pieces for applications that build their own agents.
No control plane to adopt, no conversation to hand over, and no daemon required.

Our first project is **[purr](https://github.com/purrworks/purr)**, a Rust kit for
messages, models, tools, sandboxed execution, and skills.

### The pieces

| Piece | What it gives your application |
| --- | --- |
| **Messages** | Structured conversations, from text and media to tool calls and results. |
| **Models** | Model identity, capabilities, native call shapes, streaming, and accounting. |
| **Tools** | A registry for your own tools, plus a built-in `exec` for running commands. |
| **Sandbox** | Explicit boundaries for files, network, environment, and execution resources. |
| **Skills** | Small, discoverable instructions with a name, a summary, and a body to read. |

### How we think

- **Your application owns the conversation.** There is no second copy to keep in
  sync.
- **Capabilities are explicit.** A tool gets what it declared, not everything the
  host happened to assemble around it.
- **Boundaries have one door.** Files and skill bodies follow the same file
  restrictions.
- **Start with a useful library.** A runtime or a service should exist only when
  a real problem asks for one.

<p>
  <a href="https://github.com/purrworks/purr"><strong>Explore purr →</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/purrworks/purr/issues">Tell us what you are building</a>
</p>

<p><sub>Early development. Small pieces. Real claws.</sub></p>
