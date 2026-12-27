# Ozmelo

App Store and Google Play screenshots, made by your coding agent. Ask in plain
English from your app's repo; the agent captures or imports your screens, writes the
headlines, frames them, and opens the project in Ozmelo Studio.

## Install

Any agent that reads skills (Claude Code, Codex, Cursor, Copilot and others):

```
npx skills add qasimkhan-a/ozmelo-skill
```

Or as a Claude Code plugin, from inside a session:

```
/plugin marketplace add qasimkhan-a/ozmelo-skill
/plugin install ozmelo@ozmelo
```

## Use

Ask your agent:

```
create app store screenshots for my app
```

The first time, it shows a link to sign in to your Ozmelo account in the browser.
Follow-ups such as `use a dark background` edit the same project.

## Requirements

- An [Ozmelo Pro](https://ozmelo.com) account
- Node.js 20.12 or newer
- To capture your app: an iOS simulator, an Android emulator, or an Android phone.
  Screenshots you already have need none of these.

## License

Ozmelo is proprietary; see `LICENSE`. Third-party material is listed in
`THIRD_PARTY_NOTICES.md`. Terms and support: [ozmelo.com](https://ozmelo.com).
