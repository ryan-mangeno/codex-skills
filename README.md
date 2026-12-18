# Codex skills

This setup prioritizes [pstack](https://github.com/cursor/plugins/tree/6ddd43568b1b1629fa4a51a7e834324e8fae88eb/pstack). Start with `$poteto-mode` for a full workflow or `$poteto-help` to find a specific skill. Some pstack workflows use Cursor-specific features.

The [Matt Pocock bundle](https://github.com/mattpocock/skills/tree/349eb107553f051004ac8fb48323ba4e0e804193) contains the complementary skills from my Codex setup. Use `$setup-matt-pocock-skills` in a project to configure its issue tracker and domain documentation. The bundle omits `triage` and uses pstack for `tdd` and `teach`.

## Install in Codex

From this checkout, run the following in Bash or Zsh. Existing skill folders are skipped.

```sh
(
  set -e
  target="${CODEX_HOME:-$HOME/.codex}/skills"
  mkdir -p "$target"
  for source in pstack matt-pocock/*/ design-sampler review-cpp; do
    source=${source%/}
    name=${source##*/}
    if [ -e "$target/$name" ] || [ -L "$target/$name" ]; then
      printf 'Already installed: %s\n' "$name"
    else
      cp -R "$source" "$target/$name"
    fi
  done
)
```

## Replacements

| Previous skill | Use |
| --- | --- |
| `read-the-codebase`, `explain-code` | `$how` to trace code, `$teach` for a guided explanation |
| `learn-with-me` | `$teach` |
| `design-tradeoffs` | `$architect` |
| `refine-prompt` | `$sharpen` |
| `debug-systematically` | `$diagnosing-bugs` |
| `performance-investigation` | `$poteto-mode` for the investigation, `$benchmark-checklist` to vet measurements |

`design-sampler` and `review-cpp` remain available for visual shortlists and C/C++-specific review.
