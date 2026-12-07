# LinkedIn posts

A workspace for drafting and reviewing LinkedIn posts and comments in English and Czech, and archiving posts. The default voice is that of a firmware engineering manager writing for technical readers, with a team or site-level perspective when it adds value. Copilot agent and skill definitions are written in English.

## Draft and review in VS Code

1. Open this repository in VS Code and start a chat with the **Copilot** harness.
2. Select [LinkedIn Writer](.github/agents/linkedin-writer.agent.md) in the agent picker. Share your audience, your main point, and the facts or examples the draft can use. Specify English, Czech, or both. For a comment, include the original post or the point you're replying to.
3. Paste the result into a new chat with [LinkedIn Reviewer](.github/agents/linkedin-reviewer.agent.md), or save the draft under [posts/](posts/) and give the reviewer its path.
4. Verify the claims and publish manually when you are happy with the draft.

**English post prompt:** “Draft an English post for firmware developers and testers. Use my notes on a flaky hardware test to explain the trade-off we faced with our release gate. Keep it grounded in what our team actually did.”

**Czech comment prompt:** “Zkontroluj můj komentář k příspěvku o automatizaci testů firmwaru. Posuď, jestli reaguje na konkrétní bod a přidává něco, co v diskuzi ještě nezaznělo. Původní příspěvek i komentář přikládám.”

The agents load the [writing skill](.github/skills/linkedin-post-writing/SKILL.md) and [review skill](.github/skills/linkedin-post-review/SKILL.md), respectively. You can also use those workflows on their own via `/linkedin-post-writing` or `/linkedin-post-review` in a Copilot chat. If an agent or skill does not appear, use **Chat: Open Customizations** to check discovery.
