# StarPresence agent skill

A skill that teaches an AI agent to work with StarPresence through its command line: read what came in, draft replies in the owner's voice, and submit them under the owner's approval policy.

## Install

```bash
npx skills add starpresenceai/starpresence-agent
```

The skill uses the StarPresence command line and an agent key:

```bash
npm install --global @starpresenceai/cli
export STARPRESENCE_API_KEY=sragt_...
```

The business owner creates the agent key on the Developers page of their StarPresence account, and can revoke it there at any time.

## What the agent can and cannot do

The agent reads, drafts and submits. What is published is decided by the owner's approval policy. Publishing, editing published content, erasing, hiding and muting are refused to an agent key unless the owner has allowed them.

## Licence

MIT. See [LICENSE](LICENSE).
