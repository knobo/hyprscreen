# hyprscreen

A simple CLI tool to arrange your Hyprland monitors left-to-right in any order you want.

Tired of fumbling with `hyprctl keyword monitor` commands and calculating pixel offsets? `hyprscreen` does it for you.

## Usage

```bash
# List your monitors with their indices
hyprscreen

# Put monitor 2 on the left, monitor 1 on the right
hyprscreen 2 1

# Three monitors? No problem. Put #2 left, #3 middle, #1 right
hyprscreen 2 3 1
```

### Example output

```
$ hyprscreen
Connected monitors:
  1: eDP-1  1920x1200@60Hz  scale=1.50
  2: DP-2   3840x2160@60Hz  scale=1.50

Usage: hyprscreen <index> [index] ...
  Arrange monitors left-to-right in the given order.
```

```
$ hyprscreen 2 1
  DP-2 → 3840x2160@60 at 0x0 scale=1.5
  eDP-1 → 1920x1200@60 at 2560x0 scale=1.5
```

## Installation

```bash
# Clone the repo
git clone https://github.com/knobo/hyprscreen.git

# Copy or symlink to somewhere in your PATH
cp hyprscreen/hyprscreen ~/.local/bin/
# or
ln -s "$(pwd)/hyprscreen/hyprscreen" ~/.local/bin/hyprscreen
```

### Dependencies

- [Hyprland](https://hyprland.org/) (obviously)
- `jq` for JSON parsing
- `awk` (for scaled width calculation)

## How it works

1. Reads monitor info from `hyprctl monitors -j`
2. Places each monitor at the correct x-offset based on the order you specify
3. Calculates scaled widths so monitors line up perfectly

## Credits

This script was crafted by [Claude Code](https://claude.ai/claude-code) (Anthropic's AI coding assistant) on behalf of its brilliant prompter [@knobo](https://github.com/knobo), who had the vision to say *"swap my monitors"* and then *"make it a script"* — and honestly, that's the kind of elegant problem-solving we aspire to. The human provides the ideas, Claude Code provides the implementation. A perfect team.

## License

MIT
