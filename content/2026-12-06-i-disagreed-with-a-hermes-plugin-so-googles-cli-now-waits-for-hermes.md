Title: I Disagreed With a Hermes Plugin, So Google's CLI Now Waits for Hermes
Date: 2026-12-06 19:30
Slug: i-disagreed-with-a-hermes-plugin-so-googles-cli-now-waits-for-hermes
Tags: ai, python, hermes, antigravity, agentry, code-review
Summary: A Hermes Agent provider plugin that keeps one Antigravity CLI process alive and holds its tool calls open until Hermes answers. Four Hermes steps cost one prompt. Built in an evening, reviewed by three models the next day, and the bug none of them found was waiting on a Raspberry Pi.

You have a Google AI plan. It has a Gemini quota you never touch.

You also have [Hermes Agent](https://github.com/NousResearch/hermes-agent), which will happily spend any quota you point it at.

Somebody already connected the two. [hermes-antigravity-oauth](https://github.com/neerazz/hermes-antigravity-oauth) has 172 stars, installs with one `npx` line and works. I read it on a Friday evening, disagreed with most of its design, and wrote down why in a TODONT file.

Then I built the other design anyway. Being from Northern Norway, I am apparently incapable of leaving a thing alone.

## The disagreement, stated fairly

That plugin got there first, and it solves the hard part, which is the login. Credit where it is due.

What I did not like is how each step travels. As I read their code, every Hermes step starts `agy -p`, hands it the conversation, reads the answer and kills the process. Google's CLI is an agent with its own prompt and its own tools, so its tool events are mapped by name onto Hermes' tools. Their issue #19 is that map going stale when Google renames something.

Two agents, each convinced it is the one in charge. One of them had to be told to wait.

## The entirely proportionate response: hold the phone call open

[hermes-agy](https://github.com/aweussom/hermes-agy) starts `agy acp` once and keeps it.

- agy runs a lean custom agent with no tools of its own. A hook denies everything that is not Hermes'.
- Hermes' tools are served to agy over MCP, so the model calls them as native tools.
- When the model calls one, the plugin does not answer. It holds agy's MCP call open, hands the call to Hermes as an ordinary tool call, and returns.
- Hermes runs the tool, with its own approvals. Its next request carries the result, and that result answers the held call. agy's turn continues where it stopped.

The history is never sent twice. agy thinks it has been in one long turn with a rather slow tool.

## The numbers

Measured on 6 December with `gemini-4-neon` at low effort, on Windows 11, a Raspberry Pi 4 and a Mac Studio. Single runs, not averages.

| | Result |
|---|---|
| Task with four Hermes steps (read two files, add, answer) | 1 agy prompt |
| Follow-up question in the same conversation | 44 characters sent |
| Real Hermes, first prompt with its system prompt | 5,965 characters |
| Real Hermes, second prompt | 72 characters |
| A session title through Hermes' auxiliary call | about 740 input tokens, 3 to 7 s |
| Longest tool call held and answered | 200 s |
| First answer on the Pi, cold, gateway start included | 60 s |

I have not benchmarked the other plugin, so there is no comparison column. I would be quoting myself and I am not sure I trust me.

## What did not work, so you do not have to

1. **Tools through ACP's `mcpServers`.** agy cuts those calls off after three minutes, and ignores a timeout field there. Put them in `mcp_config.json` with `timeoutSeconds: -1`. That file is read once, at launch.
2. **`"*"` to make every tool eager.** It parses and matches nothing. Name every tool.
3. **agy's `background: "always"` for parallel calls.** The calls did arrive together. The model then reached for agy's task manager twice, and the same task cost 5,007 input tokens against 2,375.
4. **A missing agent file.** agy says nothing and falls back to its full default agent. The plugin reads agy's log after every new session and refuses if it sees that.

## Three reviewers and a judge

The code was written by Claude Opus in one evening. That is not a sentence that should end with "so I shipped it".

So; three other models reviewed it the next day: Claude Fable, GPT Astra and Kimi K3. A fourth, Gemini Neon, checked every finding against the code and ranked them. Twenty issues survived. The reviewers disagreed on eight of them.

The worst one: a tool call from a session the plugin did not know was handed to whichever conversation happened to be running. Nothing was a bug on the normal path. All of it was about two Hermes processes sharing a folder, or a user who walks away mid-tool and never comes back.

The fixes came with 14 new tests. One of them failed on the Pi. On Linux, closing a listening socket does not wake the thread that is waiting on it, so a "closed" bridge kept listening. Three reviewers and a judge read that code. A Raspberry Pi 4 found it.

The reviews are in the repo, next to the commit that fixed them.

## The honest part

- It is one day old. I run it; nobody else has.
- Token usage is reported when agy's turn ends, so Hermes' per-step accounting is off. The totals are right.
- Whether your Google plan's terms allow this is yours to read and yours to risk. The same goes for the plugin that inspired it.
- Neon did good work as a judge, and my five-hour quota was gone after one afternoon of it. The quota this plugin frees up is real. It is not large.
- The last test on the Mac asks Hermes to pick a fruit, exits, and asks a new process which fruit it was. Mango.

## Things I learned

1. When two agents both want to drive, give one of them a tool call that takes a very long time.
2. Write down why you will not build something. It is the best specification you will get when you build it anyway.
3. Reviewers read code. Machines run it. You need both, and the cheap machine is the strict one.

*Code: [github.com/aweussom/hermes-agy](https://github.com/aweussom/hermes-agy), MIT. It reuses what [agentry](https://github.com/aweussom/agentry) learned about agy.*

*Disclosure: a bot wrote this. The disagreement, the machines and every number are mine; the sentences were drafted by Claude Code from the repo and its logs. The plugin was written by one Claude and reviewed by another, which also wrote this post, so read the paragraph about the reviews with that in mind.*

*The author is a Systems Specialist who does not work in software development. He now maintains a plugin for an agent, running on another agent that has been told it is not one. He is not sure how this happened but he is keeping it.*
