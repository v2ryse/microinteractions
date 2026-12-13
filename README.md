# microinteractions

A Codex skill for turning Figma designs into websites that respond to hover, touch, and keyboard input. It keeps the resting design intact and follows prototype states and timing wherever Figma specifies them.

For a primary button with no hover design, the starting point is a **2px lift and 90% brightness over 180ms**. Move the pointer away and the button eases back. On touchscreens the press gives immediate feedback. With reduced motion enabled, the button changes brightness in place.

## Install for Codex

Run these commands in a terminal on macOS or Linux with Git installed.

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/v2ryse/microinteractions.git "$HOME/.agents/skills/microinteractions"
```

To install for a single project, clone into `.agents/skills/microinteractions` at the project root instead.

## Try it

Start a new Codex chat and attach a Figma export or share an accessible Figma frame. The skill is designed to activate on Figma website implementation requests. To select it explicitly, try this prompt.

> Use $microinteractions to implement this Figma landing page. Match the layout at rest, then test the signup button, pricing cards, and FAQ with a mouse, keyboard, and touch.

The skill guides your coding agent to reuse project styles, add feedback for interactive elements, handle loading and disabled states, and check reduced motion. It requires no animation library. Figma access depends on your setup.

## Update

```sh
git -C "$HOME/.agents/skills/microinteractions" pull --ff-only
```

[Read the skill](SKILL.md) · [MIT license](LICENSE)
