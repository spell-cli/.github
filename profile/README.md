# spell-cli

Open source terminal tooling from the Spell project.

Spell turns plain-language goals into validated terminal commands using a
generated, offline SQLite spellbook. Search, completion, and the web UI are
deterministic and offline; only an explicit cast call contacts a model.

## Repositories

- [spell](https://github.com/spell-cli/spell): offline-first CLI with
  deterministic search and completion, an embedded web app, and a grounded cast
  agent.
- [spellweb](https://github.com/spell-cli/spellweb): hosted companion server
  and web app with a cast proxy, server-held provider keys, quotas, telemetry,
  and audit logging.

## Install

Linux and macOS:

```sh
curl -fsSL https://raw.githubusercontent.com/spell-cli/spell/master/scripts/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/spell-cli/spell/master/scripts/install.ps1 | iex
```

## Links

- Website: https://spell.nirbhay.me
- [spell issues](https://github.com/spell-cli/spell/issues) and [discussions](https://github.com/spell-cli/spell/discussions)
- [spellweb issues](https://github.com/spell-cli/spellweb/issues) and [discussions](https://github.com/spell-cli/spellweb/discussions)
- Security: report vulnerabilities privately through GitHub Security Advisories
  as described in each repository's `SECURITY.md`.

## License

MIT. See [LICENSE](LICENSE) and the license files in each repository.
