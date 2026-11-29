# Changelog

What changes for you in each release, newest first: `om818 update` shows the sections of the
releases it installs.

## Unreleased

- `abri` sandboxes count for `om818_sandbox_only` (`om818_sandboxes` now defaults to
  `(drop abri container)`), and the prompt shows them: `abri:<sandbox>#<run>`.
- Any other sandbox counts too when it sets `OM818_SANDBOX` to its name, which the prompt shows
  (`sandbox:<name>`, a new environment in `om818_prompt_envs`).
- A podman container shows as `podman:<name>` (its engine), not `container:<name>`.
- Environments of your own: an `om818_prompt_env_<name>` function in `shell.d/` (its text after
  a `!` for a sandbox), listed in `om818_prompt_envs`; one named after a built-in environment
  replaces it.
- The prompt shows sandboxes in bold rose, apart from the other environments (cyan), in grey
  parentheses: four color keys, `[env_sandbox]`, `[env]`, `[env_detail]` (a `#…` part, e.g. abri's
  run id) and `[env_bracket]` (also the separators). The keys of each environment (`[env_venv]`…)
  are gone.
- Indicators are in the text color (they were pink, like the sandboxes);
  `om818_prompt_indicator_colors[<name>]` still sets one's color.

## v0.2.0

- `om818_prompt_git=off` turns git status off: no gitstatusd download, nothing started in shells.
  gitstatusd is also no longer downloaded, nor flagged by `om818 status`, when nothing else uses
  it: `om818_theme=off`, or starship drawing the prompt.
- As root, the whole `root@host` is bold red (it was a red name and an orange host). The color
  keys are now by account: `user` and `root` each color `user@host`; `host` is gone.
- `om818_completion=off` also turns `tool_completions` off (completions nothing would load).
- `om818 status` and new terminals report an unknown `om818_theme` (it passed as "ok").
- `om818_integrations_auto=off` keeps every integration off unless set to `on`, also those of
  later releases.
- `om818 status` lists the tools the `xdg` integration redirects.

## v0.1.0

- First release.
