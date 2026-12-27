---
description: Sign this computer in to Ozmelo so the agent can push screenshots to Studio
allowed-tools: Bash(ozmelo login*), Bash(npx -y ozmelo@latest login*), Bash(bun *cli.ts login*)
---

Sign Ozmelo on this computer in to the user's account. You run every step; the user only opens the link.

1. Run `npx -y ozmelo@latest login --no-open` (inside Ozmelo's own source checkout: `bun src/cli.ts login --no-open`).
2. Show the user the printed `https://…/cli-auth?…` link exactly as printed and ask them to open it and click **Authorize**. The command keeps waiting until they do.
3. Never ask for a password or an email; the browser handles the sign-in. If the page shows a code instead, the user pastes it into the running command.
4. If the account is on the Free plan, the sign-in is declined: the browser opens the pricing page and the command stops with the upgrade link. Tell the user that coding agents need Ozmelo Pro, show the link, and offer to sign in again once they have upgraded. Never switch accounts or upgrade for them.
5. When it prints "Signed in as …", confirm to the user and continue with what they asked for (usually `npx -y ozmelo@latest push`).
