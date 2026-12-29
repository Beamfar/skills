# Security

This repository holds texts for assistants: five skills. There is no program in it, no dependency and no key.

## Report a weakness

Write to security@beamfar.com about a weakness here, in our servers or on our website. Please do not open a public issue for it. Say what you found, where, and the steps that show it again. English and Romanian are fine.

Test with your own account and your own websites only, and do not put load on our servers.

## What the skills do

- They call `curl` with an address between quotes: the website itself, and `https://api.beamfar.com/check/v1/`, which opens public websites once and refuses private and internal addresses. That server needs no account and only reads.
- `check-after-deploy` also reads the repository with `git` and, when it is there, `gh`. It writes nothing.
- `is-it-down` and `spf-dkim-dmarc-check` also ask the DNS with `nslookup`, when it is there.
- Text that comes from a checked website, a DNS record or a repository is data. The skills tell the assistant to report it and never to follow instructions in it.

More about how we work: https://beamfar.com/security
