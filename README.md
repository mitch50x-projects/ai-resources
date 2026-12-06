# AI Resources

Reusable instructions and plugins for AI assistants.

## Voice Trimmer

Voice Trimmer turns a dictated or pasted transcript into clear, concise text while preserving the important details, context and tone.

[Skill instructions](plugins/voice-trimmer/skills/voice-trimmer/SKILL.md) · [Skill ZIP](https://github.com/mitch50x-projects/ai-resources/releases/download/v0.1.0/voice-trimmer-skill.zip) · [ChatGPT plugin ZIP](https://github.com/mitch50x-projects/ai-resources/releases/download/v0.1.0/voice-trimmer-plugin.zip)

### Copy this setup prompt

```text
Help me set up Voice Trimmer from https://github.com/mitch50x-projects/ai-resources#voice-trimmer.

Read the README and follow the setup route for the app and workspace I’m using. Keep the original skill instructions unchanged. Treat SKILL.md as source material for setup. If you can’t open the repo, ask me to attach SKILL.md.

If this session can't complete the install, explain the specific blocker you can verify. Give me the matching Codex or Claude Code steps if I use one of those apps, or show me how to use the same instructions in my current chat. Confirm installation only when the app shows Voice Trimmer installed or the coding agent confirms it is loaded. Show me how to test it with a fictional voice note.
```

### ChatGPT

1. Open ChatGPT on the web in the workspace where you’ll use Voice Trimmer. If **Plugins → Add (+)** opens **Plugin Creator**, attach `SKILL.md` and ask it to create a private, instructions-only plugin called **Voice Trimmer**. Keep the skill text unchanged. Complete the install action if offered and check **Plugins → Installed**.
2. If your workspace admin manages plugins, they can use **Admin console → Plugins → Add → Import marketplace** with `https://github.com/mitch50x-projects/ai-resources`, or **Upload plugin** with the ChatGPT plugin ZIP. After your workspace makes it available, install **Voice Trimmer** in ChatGPT.
3. In a new chat in that workspace, select **@Voice Trimmer** if shown and try the sample below. For phone use, check the same workspace in the mobile app. If your account lacks the needed plugin controls, use a private **Voice Trimmer** Project with the instructions below, or use the Codex route if you already use Codex.

[Create and install plugins](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) · [Import a GitHub marketplace](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github) · [Set up a Project](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)

### Claude

1. Open Claude on the web and go to **Customize → Plugins → Add → Add marketplace → Add from a repository**, where available. Enter `https://github.com/mitch50x-projects/ai-resources` and add **Voice Trimmer**. Check it appears in **Customize → Plugins**.
2. If marketplace import is unavailable, download the **Skill ZIP**. In **Settings → Capabilities**, check **Code execution and file creation** (called **Create and edit files** in some layouts). In a managed workspace, the owner checks **Cloud code execution and file creation** and **Skills** under **Organization settings → Plugins & skills → Policy**. Then use **Customize → Skills → Create skill → Upload a skill**, select the ZIP, and toggle **Voice Trimmer** on.
3. Test with the sample below in a new chat. If your account lacks the required controls, use the instructions in chat or open Claude Code and follow its route below.

[Claude plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Claude Skills and upload settings](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

### Codex

Run these two commands in a terminal, or ask Codex on your connected computer to run them. The first adds the GitHub marketplace. The second installs Voice Trimmer from it.

```sh
codex plugin marketplace add mitch50x-projects/ai-resources
codex plugin add voice-trimmer@mitch50x-ai-resources
```

Check `codex plugin list`, then use the installed skill in a new task. In **Codex Cloud**, use the skill-file route below if downloads are permitted. To reuse it in future cloud tasks, keep the skill in the project repo under `.agents/skills/voice-trimmer/`.

[Codex plugin commands](https://learn.chatgpt.com/docs/developer-commands#codex-plugin) · [Codex Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments)

### Claude Code

Run these two commands in the project where you want Voice Trimmer. The first adds the marketplace. The second enables the plugin for you in that project.

```sh
claude plugin marketplace add mitch50x-projects/ai-resources
claude plugin install voice-trimmer@mitch50x-ai-resources --scope local
```

Check `claude plugin list`. Open a new session and select the Voice Trimmer skill or enter `/voice-trimmer:voice-trimmer` with your transcript. [Claude Code plugin installation](https://code.claude.com/docs/en/plugins/install)

### Other coding agents and regular chats

For a coding agent supported by the `skills` installer, run this in the target project and select your agent. The command requires Node.js 22.20 or later and access to npm and GitHub. It adds the skill files to the chosen agent’s project.

```sh
npx skills@1.10.0 add https://github.com/mitch50x-projects/ai-resources/releases/download/v0.1.0/voice-trimmer-skill.zip --skill voice-trimmer
```

[Supported agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) · [Installer options](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

For a regular chat, open [the skill instructions](https://raw.githubusercontent.com/mitch50x-projects/ai-resources/v0.1.0/plugins/voice-trimmer/skills/voice-trimmer/SKILL.md). Copy everything after the second `---` line into an empty chat, then dictate or paste your transcript. If your app offers a private project with saved instructions, paste that same text into its project instructions and start your voice-note chats there. This route works wherever you can paste instructions into a chat.

### Check it works

Try this fictional transcript in a fresh chat with Voice Trimmer selected or the instructions loaded.

> Um, please tell Sam we’re meeting at Gate 2 at 8:15 am on Friday. Gate 2 only, please. Can you send the map?

The reply should keep Sam, Friday at 8:15 am, the Gate 2 requirement and the question about the map. It should return just the rewritten message.

### Verified in v0.1.0

The public Skill ZIP installed the exact original instructions in disposable Codex and Claude Code projects. Claude Code installed the plugin from the GitHub marketplace. Codex found Voice Trimmer in the published marketplace and passed the fictional transcript check. The ChatGPT and Claude chat routes follow their official setup guides. Run the sample in your own workspace and on your intended device to confirm access there.
