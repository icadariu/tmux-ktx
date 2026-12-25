---
name: verify
description: Check a tmux-ktx change by running the built binary and rendering it in a private tmux server. Use before committing a change to what the plugin prints or reads; not for docs-only or test-only changes.
---

# Verify a tmux-ktx change

`make test` checks the printed string. Only tmux shows whether each pane gets its own context, so this also renders it. Everything uses fake kubeconfigs in a temp dir and a private tmux socket: never the real `~/.kube` or the user's tmux server.

## 1. The binary alone

```bash
make build
bin=$PWD/tmux-ktx; box=$(mktemp -d)
printf 'apiVersion: v1\nkind: Config\ncurrent-context: ctx-a\ncontexts:\n- name: ctx-a\n  context: {namespace: ns-a}\n' >"$box/a"
sed 's/-a/-b/g' "$box/a" >"$box/b"; echo ': bad: yaml: [' >"$box/bad"
run() { env -i HOME="$box" "$bin" "$@"; echo " [exit $?]"; }

run -ctx-color green -ns-color red "$box/a"   # ctx-a:ns-a with tmux color codes
run "$box/b:$box/a"                           # ctx-b: the first current-context wins
run "$box/bad:$box/a"                         # ctx-a: a broken file is skipped
run "$box/none" 2>&1                          # prints nothing, exit 0
```

Silence on errors is the contract: any stray byte on stdout or stderr shows up in the status bar.

## 2. Inside tmux

Two panes with different kubeconfigs must show different contexts:

```bash
t() { env -u TMUX tmux -S "$box/sock" -f /dev/null "$@"; }
t new-session -d -x 100 -y 20 sh
t set -g status-interval 1
t split-window sh
t set-option -p -t :0.0 @ktx_kubeconfig "$box/a"
t set-option -p -t :0.1 @ktx_kubeconfig "$box/b"
t set -g pane-border-status top
t set -g pane-border-format "#P #($bin #{q:@ktx_kubeconfig})"
TERM=xterm-256color timeout 4 script -qec "env -u TMUX tmux -S $box/sock attach" "$box/out" </dev/null >/dev/null 2>&1
sed 's/\x1b\[[0-9;?]*[a-zA-Z]//g; s/\x1b(B//g' "$box/out" | grep -aoE '[01] ⎈ [^ ]*ctx-[ab]:ns-[ab]' | sort -u
t kill-server
```

Expect `0 ⎈ ctx-a:ns-a` and `1 ⎈ ctx-b:ns-b`. Borders are drawn only for an attached client, which is why `script` attaches one; `script` here is the util-linux version.

## 3. The part you changed

Exercise it both ways above, then try to break it: a context name with `#`, spaces or an escape sequence, a path with a space, an empty argument, a context without a namespace, a `current-context` that does not exist. The plugin runs on every status refresh, so also check that it is still quick: `time run "$box/a"`.

## 4. Report

Show the commands you ran and their real output, including what you tried in order to break it. If the build or a command failed, give the error.
