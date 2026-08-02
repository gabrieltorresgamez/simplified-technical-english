# simplified-technical-english

An agent skill for writing ASD-STE100 Simplified Technical English — short sentences, active
voice, simple tenses, one word per meaning. Written for coding agents that need to produce
maintenance-manual-style docs, procedures, or user-facing text.

## Install

**Claude Code plugin** — managed, updates automatically:

```
/plugin marketplace add gabrieltorresgamez/simplified-technical-english
/plugin install simplified-technical-english@simplified-technical-english
```

Send these as two separate prompts — the install does not work in one prompt.

**skills.sh** — copies editable files into your project:

```bash
npx skills add gabrieltorresgamez/simplified-technical-english
```

See [skills.sh](https://skills.sh) for other install options (specific agents, global install).
