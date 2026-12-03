# Contributing

Keep `pi-extensions` focused on small executable Pi extensions. Static agent instructions and prompt templates belong in the dotfiles repository.

- Keep each extension isolated under `extensions/<name>/`.
- Put runtime packages in `dependencies` and Pi-provided packages in `peerDependencies`.
- Add focused tests under `test/<name>/`.
- Run `npm test`, `npm run typecheck`, and `npm pack --dry-run` before release.
