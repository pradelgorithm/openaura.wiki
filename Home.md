# OpenAURA

OpenAURA writes an evidence-based weekly project brief from your delivery signals (merged PRs, closed issues, commits, blockers, releases, pipelines, sprints) and commits it to your repository as markdown. Every claim links to the signal it came from; missing data is reported as missing, never invented.

| | Python | TypeScript |
|---|---|---|
| Package | [open-aura on PyPI](https://pypi.org/project/open-aura/) | [openaura on npm](https://www.npmjs.com/package/openaura) |
| Install | `pip install open-aura` | `npm install -g openaura` or `npx openaura` |
| Runtime | Python 3.12+ | Node.js 22.12+ |

```bash
aura validate        # check config and env vars, no API calls
aura run             # gather → score → summarize, write the brief
aura run --dry-run   # print the brief JSON instead
aura manifesto       # print the AURA Protocol manifesto
```

The full documentation (architecture, configuration, CI, development, releasing, security, repository rules) is generated from [`docs/wiki/`](https://github.com/pradelgorithm/openaura/tree/main/docs/wiki) in the repository and replaces this page automatically.
