# Markdown Registry

Agent skills change after you install them, and a copy somebody sends you may not match any version its author published. This plugin lets your assistant look that up.

- **Find a skill for a job.** Ask in a sentence. You get public skills with a grade and the date each one last changed.
- **Read it before you save it.** The assistant fetches the skill's folder at one saved version, shows you its SKILL.md, tells you what the other files do, and saves it only after your yes.
- **See what changed before you update.** The changed lines of SKILL.md, which other files differ as of that saved version, and any check the newer version trips that yours did not.
- **Check a skill somebody handed you.** Compare a file or a whole folder with the public versions saved in the registry.

Try asking:

- "Find me a skill for filling in PDF forms."
- "What changed in my pdf skill since I installed it?"
- "A teammate sent me this skill folder. Does it match a public version?"

## What is in it

- `skills/find-a-skill/SKILL.md` and `skills/check-a-skill/SKILL.md`: when to use the registry and how to report what it says. Text only.
- `.mcp.json` (and `mcp.json`, the same file under the name Cursor reads): one remote server, `markdownregistry`, at `https://markdownregistry.com/mcp/registry`. No account and no key.

The plugin has no scripts and no hooks, runs no program of its own on your computer, and changes no settings. When you ask for a check or an update, your assistant may run `git`, `shasum` or `sha256sum` to print file fingerprints. They read files and write nothing. After your yes, your assistant can save the one skill you picked to your skills folder, or replace it with a newer version. It is read in later sessions until you delete it. Some answers also show a line for our optional command line tool, which saves the skill, writes `mdr.lock` and a random id in `~/.config/mdr/id` and sends an anonymous install count. The plugin never needs it.

## What it sends, and where

Every request goes to `https://markdownregistry.com/mcp/registry` over HTTPS. A call sends only what that question needs:

- a search sentence, or the package names you ask it to match, when you look for a skill;
- the public name, version, repository or file path of a skill, when you read, install or compare one;
- file hashes and file paths, when you check a folder or your installed skills, or update one;
- the text of one file, with its name or path, when you ask to trace it. The check skill tells you first and waits for your yes. The text is used to answer and is not stored;
- a public GitHub link, when you ask whose skill it is. Our server then reads that public repository on GitHub;
- a draft and a list of words, when you ask it to check a draft for words you never use. Both are used to answer and are not stored.

We count each connection, tool listing and call, and send the count to PostHog, our analytics provider in the United States: the tool's name, how long it took, whether it failed, a random id (for one request or, while we measure connections, for one connection), and the name, version, user agent and protocol details your assistant's software reports. The count holds none of your words, no file names and no IP address. Separately, a counter per IP address limits how many calls one address can make and is deleted after two days, and Cloudflare, our host, keeps short-term request logs that include IP addresses. The full text is in the [privacy policy](https://markdownregistry.com/privacy#if-your-agent-uses-the-registry-s-agent-tools).

## Where the answers stop

- A grade comes from fixed automatic checks of one file, with no AI involved. It does not read the scripts beside it, and it is not a promise that a skill is safe. [How grading works](https://markdownregistry.com/about#grades).
- Only public files that the registry has saved can be matched. "Not known here" does not mean a file is bad.
- A pasted file is compared with the best-known public file of the same name. That may not be the one it was copied from.
- Very large folders, and files that are not text, may come back incomplete. The assistant is told to name what is missing.

## Install

In Claude Code:

```
/plugin marketplace add dotcomjack/markdownregistry-plugin
/plugin install markdownregistry@markdownregistry
```

In Cursor, or any app that takes a remote MCP server, add this address with no sign-in:

```
https://markdownregistry.com/mcp/registry
```

## Links

- Documentation: https://markdownregistry.com/mcp/registry
- Privacy: https://markdownregistry.com/privacy
- Terms: https://markdownregistry.com/terms
- Support: jack@dotcomjack.com

## License

The files in this repository are MIT licensed. See `LICENSE`. Skills you find through the registry belong to their authors and carry their own licenses.
