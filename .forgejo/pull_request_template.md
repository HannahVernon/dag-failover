## What does this PR do?

<!-- Describe the change and why it is needed.  Link to the related issue if one exists. -->

Fixes #

## How was this tested?

<!-- Describe how you verified the change works. -->

- [ ] PowerShell scripts parse cleanly (`[System.Management.Automation.Language.Parser]::ParseFile(...)` returns no errors)
- [ ] `.sql` changes validated with `sqlcmd` against a non-production Distributed AG
- [ ] Manually tested on ___

## Checklist

- [ ] I have read the [Contributing Guide](../CONTRIBUTING.md)
- [ ] Changes are focused - one logical change per PR
- [ ] No real server names, hostnames, IP addresses, or credentials are committed
- [ ] Documentation updated (README, parameter tables) if behavior changed
- [ ] No commented-out code or debug leftovers
