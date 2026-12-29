# Website checks for any AI assistant

Five skills for Claude Code, Cursor, Codex, GitHub Copilot, Gemini CLI, OpenClaw and other assistants that read `SKILL.md` files. Each one teaches your assistant a single job: open a website from outside, say what is wrong, and name the next step.

No account, no API key, no server to add. They need `curl`, which comes with macOS, Windows 10 and 11, and many Linux systems.

| You ask | Skill | What it does |
| --- | --- | --- |
| "Is example.com down, or is it just me?" | [is-it-down](skills/is-it-down/SKILL.md) | Opens the site from your computer and from a server in Germany, and says which side has the trouble |
| "When do the certificates of my clients' sites expire?" | [ssl-domain-expiry](skills/ssl-domain-expiry/SKILL.md) | Reads when the SSL certificate and the domain end, for one site or a list, the nearest date first |
| "Why is this page not on Google?" | [page-not-on-google](skills/page-not-on-google/SKILL.md) | Looks for noindex, robots.txt, redirects, a canonical address that points elsewhere and error answers |
| "Why do our emails land in spam?" | [spf-dkim-dmarc-check](skills/spf-dkim-dmarc-check/SKILL.md) | Checks SPF, DKIM and DMARC and writes the record that is missing |
| "Did my last deploy break the site?" | [check-after-deploy](skills/check-after-deploy/SKILL.md) | Checks the live site and looks for the change that fits what it sees |

## Install

With [GitHub CLI](https://cli.github.com) (`gh skill`, a preview in its current versions):

```bash
gh skill install Beamfar/skills is-it-down --agent claude-code --scope user
```

Write the name of another skill in place of `is-it-down`, and your own assistant in place of `claude-code`: `cursor`, `codex`, `github-copilot`, `gemini-cli`, `openclaw`. `gh skill install --help` lists them all.

Without it, copy the skill's folder to where your assistant keeps its skills. For Claude Code that is `~/.claude/skills/`.

Then ask as you would ask a person. This was an answer to "Is no-such-site.beamfar.com down, or is it just me?" in a trial on 29 December 2026:

> no-such-site.beamfar.com is down for everyone. It didn't resolve here and got no website from Falkenstein, Germany, at 02:46 UTC: the name leads to no server. Check the spelling; if it's right, look at the domain's DNS records.

## Good to know

- **What leaves your computer**: the address that you ask about. It goes to `api.beamfar.com` for one look and is not stored. The skills tell the assistant to leave out passwords and everything after a question mark, and to ask you before it sends a site that is not public yet.
- **What it is not**: one look from one server is no history, and it is not what visitors in every country see.
- **Limits**: 15 looks a minute and 60 an hour for one network. Private and internal addresses are refused.
- **They only look.** No skill changes a website, a DNS record or a repository. They propose, and you decide.
- Each skill is one text file. Read it before you install it, as you should with every skill.

## Who makes this

[Beamfar](https://beamfar.com), a service that watches websites. The check behind these skills is free, and its [documentation](https://beamfar.com/docs/api#without-a-key) is open. If your assistant works better with a server than with text files, there is one [that needs no account either](https://beamfar.com/mcp-server).

Something wrong or missing? Open an issue here, or write to contact@beamfar.com.
