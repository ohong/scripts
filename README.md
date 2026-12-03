# scripts
Some scripts I run to automate common computer tasks. Feel free to copy &amp; use!

## Codex token audit

`bin/codex-token-audit` ranks recent Codex sessions by processed tokens and shows
fresh input, cached input, output, turns, and tool-call counts. Use it to find
workflows with excessive context replay or tool round trips without confusing
cached tokens with newly processed context.

```sh
bin/codex-token-audit 20
```

## Chrome shortcuts

The Hammerspoon configuration in [ohong/dotfiles](https://github.com/ohong/dotfiles#conventions) owns the Chrome URL-copy and sidebar shortcuts. From that checkout, run `./install.sh hammerspoon` and reload Hammerspoon.
