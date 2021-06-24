# VT Sequence Extensions

* [Clickable Links](#clickable-links)
* [Vertical Line Markers](#vertical-line-markers)
* [Synchronized Output](#synchronized-output)
* [Buffer Capture](#buffer-capture)

<a name="clickable-links"/>

## Clickable Links

This is also known as the `OSC 8` feature, as it is implemented by quite some other terminal emulators and client applications already.

### Syntax

`OSC 8 ;; URL ST TEXT OSC 8 ;; ST`

`OSC 8 ; id=ID ; URL ST TEXT OSC 8 ;; ST`

### Client Tooling

- `ls` on Linux supports parameter `--hyperlinks=auto`.
- GCC 10+ supports hyperlinks for diagnostic output, see `-fdiagnostics-hyperlink=auto`

<a name="vertical-line-markers"/>

## Vertical Line Markers

Suppose you type a lot in the terminal, and I bet you do. Some commands may have inconveniently long
output and you need a way to conveniently scroll the terminal viewport up to the top of that
command. This is what this feature is there for. You can easily walk up/down your markers
like you'd walk up code folds or markers in VIM or other editors.

Set a mark:

```sh
echo -ne "\033[>M"
```

Example key bindings:

```yaml
input_mapping:
    - { mods: [Alt, Shift], key: 'k', action: ScrollMarkUp }
    - { mods: [Alt, Shift], key: 'j', action: ScrollMarkDown }
```

It is recommended to integrate the marker into your command prompt, such as `$PS1` in bash or sh to
have automatic markers set.

### Integration into ZSH:
zsh is way to configurable to give a fully generic answer here, but to show how you can integrate vertical line markers when using the [powerlevel9k](https://github.com/Powerlevel9k/powerlevel9k), this is what your `~/.zshrc` config could contain:

```sh
prompt_setmark() {
    echo -ne "%{\033[>M%}"
}
POWERLEVEL9K_LEFT_PROMPT_ELEMENTS=(setmark user dir vcs)
```

### Integration into Bash

Bash is usually highly customized to your needs, but the bottom line would be as suggested below. You can create your custom `prompt_setmark` function that contains `\\[` and `\\]` as enclosing markers for the escape sequence to tell your shell that they do not change the current cursor position, and then use this function in our `PS1` environment variable or invoked inside your function assigned to `PROMPT_COMMAND`.

```sh
prompt_setmark() {
    echo -ne "\\[\033[>M\\]"
}

# extending existing PS1
export PS1="`prompt_setmark`${PS1}"
```

<a name="synchronized-output"/>

## Synchronized Output

Synchronized output is merely implementing the feature as inspired by iTerm2 synchronized output, except that it's not using the rare DCS but rather the well known `DECSM` and `DECRM`.

### Feature detection

Use `CSI ? 2026 $ p` to query the state of the (DEC) mode `2026`. This works for any private mode number. If you get nothing back (DECRQM not implemented at all) or you get back a `CSI ? 2026 ; 0 $ y` then synchronized output is not supported.
See [DECRQM](https://vt100.net/docs/vt510-rm/DECRQM.html) (request) and [DECRPM](https://vt100.net/docs/vt510-rm/DECRPM.html) (response) for more details.

### Using the feature

Use `CSI ? 2026 h` to enable batching output commands into a command queue.

Use `CSI ? 2026 l` do when done with your current frame rendering, implicitly causing to flush the command queue.

While I am personally strongly against using `DCS` (due to its rare use, buggy terminals and clients), the [terminal-wg](https://gitlab.freedesktop.org/terminal-wg/specifications/-/merge_requests/2) group hasn't come up to a conclusion yet on what to use. 

### Adoption State

| Support | Terminal/Tookit/App   | Notes  |
|---------|------------|--------|
| n/a     | xterm.js   | see tracker [xterm.js#3375](https://github.com/xtermjs/xterm.js/issues/3375) |
| n/a     | Windows Terminal | Proof-of-concept implementation by @j4james exists; tracker: [wt#8331](https://github.com/microsoft/terminal/issues/8331)  |
| ✅      | Contour    | |
| ✅      | mintty     | |
| unknown | iTerm2     | Considers using CSI mode ?2026 (not implemented yet?) | 
| n/a     | Kitty      | |
| not yet | Wezterm    | see tracker: [wezterm#882](https://github.com/wez/wezterm/issues/882) |
| unknown | Alacritty  | |
| not yet | VTE / gnome-terminal | see tracker: [gitlab/vte#15](https://gitlab.gnome.org/GNOME/vte/-/issues/15) |
| ✅      | Jexer      | |
| ✅      | notcurses  | see tracker: [notcurses#1582](https://github.com/dankamongmen/notcurses/issues/1582) |
| ✅      | foot |  terminal emulator https://codeberg.org/dnkl/foot


<a name="buffer-capture"/>

## Buffer Capture

The screen buffer can be captured via VT sequence suitable for shell integration, such as `fzf`.

TODO: Add CSI sequence descriptions here.