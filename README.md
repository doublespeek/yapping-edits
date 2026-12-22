# Yapping Edits

A HyperFrames skill for editing talking-head videos. It keeps the last complete take, cuts pauses without clipping consonants, and times captions to the final edit.

On a vertical 1080 × 1920 timeline, captions use white Inter Bold at 68 px. Each phrase fits on one line with up to 18 characters, including spaces and punctuation. Caption changes follow the speech and never reveal the next take early.

## Requirements

Use an environment with Inter Bold and these five HyperFrames skills available by name.

- `hyperframes`
- `general-video`
- `hyperframes-core`
- `media-use`
- `hyperframes-cli`

This repository contains the editing preferences. Install HyperFrames separately.

## Install in Claude Code

For a [personal skill in Claude Code](https://code.claude.com/docs/en/skills), run these commands in a terminal on macOS or Linux.

```sh
mkdir -p ~/.claude/skills
git clone https://github.com/doublespeek/yapping-edits.git ~/.claude/skills/yapping-edits
```

For another skill directory, copy [SKILL.md](SKILL.md) into a folder named `yapping-edits` there.

## Try it

In Claude Code, open a project containing your footage and replace the example filename with your own.

```text
/yapping-edits Review interview.mov. List the takes you would keep and show the first five caption phrases before editing.
```

For a full edit, ask for the cut and a preview. Instructions for the current video take priority over the defaults.
