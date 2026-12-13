# Callum Parker

I build AI automation for real businesses, starting with my own.

In 2017 I started CMP Trading Room, an online trading education business. Since then I've automated most of its day-to-day work with Claude: setting up the daily live show, cutting the videos and checking each clip before I approve it. It's more than 80 automations now (Claude Code, the Claude API, skills, connectors and scheduled tasks), and they save me at least 20 hours a week.

I've also worked as a graduate project manager on two SAP warehouse projects, for Bentley Motors and Warburtons.

## How I build

- Find the slow, manual part of the business, build a working version in days and test it in real use.
- Then make it reliable: people approve anything public, checks run before anything goes out, files are backed up before changes, and the cost of each automation is tracked.
- I write my code with AI and review and test it myself.

## Examples

Cleaned-up, standalone versions of systems I run every day. Each one has tests you can run without any accounts or keys.

- **[idea-to-agent](https://github.com/callumparker-ai/idea-to-agent)**: takes an idea sent as a message, files it for the right AI agent and holds anything public until a person approves it.
- **[shorts-rule-gate](https://github.com/callumparker-ai/shorts-rule-gate)**: checks short video clips against a written rulebook, with free checks first and one Claude check last, before a person approves them.
- **[youtube-quota-guard](https://github.com/callumparker-ai/youtube-quota-guard)**: one approval queue for YouTube title and thumbnail changes that never runs the channel out of quota.
- **[claude-cost-logger](https://github.com/callumparker-ai/claude-cost-logger)**: records the cost of every Claude API call by script and job, with a one-line daily summary.

## Recent work (autumn 2026)

- **Live stream setup:** Schedules my YouTube broadcast each weekday, writes the title with Claude and builds the thumbnail. One morning my PC slept and the stream went out without a thumbnail, so I added a fallback for late starts.
- **Discord bot and Claude agents:** I type a task in Discord, the bot files it, and the right Claude Code agent picks it up and marks it done. Every short video also arrives there as a card, and only gets booked if I press Approve.
- **YouTube quota guard:** Other tasks used up most of a day's API quota, so it now counts calls and keeps 4,000 units a day back for uploads.
- **Monitoring:** Each automation on my PC reports when it last ran, and the cost of each Claude API call is logged.

Built with Claude Code, Python, the YouTube API and Discord.

## Contact

[My site](https://callumparker-ai.github.io) | [LinkedIn](https://www.linkedin.com/in/callum-parker1997/)

Based in Newark, Nottinghamshire, UK. Open to AI automation and AI operations roles, remote first.
