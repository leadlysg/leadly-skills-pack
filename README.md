<p align="center"><img src=".claude-plugin/icon.png" width="96" alt="Leadly"></p>

# Leadly Skills Pack

Marketing skills for Claude and ChatGPT, built for owners of small service businesses. Each skill does one marketing job
the same way every time: it asks only what that job needs, does the work, and hands you the result. Nothing is ever
sent, posted or deleted for you.

Built by [Leadly](https://www.leadly.sg). Version 0.3.5.

## What are skills?

A skill is a short set of instructions your AI reads when you ask for that kind of work. Add the pack once, then just
ask in plain words, for example "analyse my ads". There is nothing to set up first.

## Available skills

| Skill | Say | What you get | What you need |
|-------|-----|--------------|---------------|
| [save-my-brand-kit](skills/save-my-brand-kit/) | "save my brand kit" | Optional. One short file about your business, so the other skills ask fewer questions. | Your website, or a few answers |
| [analyse-ad-performance](skills/analyse-ad-performance/) | "analyse my ads" | This week against last week, or this month against last month, for your ads: what got better, what got worse, and what to change. | An export from your ad account (Meta or Google) |
| [content-consistency](skills/content-consistency/) | "plan my posts" | Twelve posts for the next four weeks that sound and look like you, planned in a table; made in Canva if Canva is connected. | Canva connected, or nothing |
| [clean-up-my-mailbox](skills/clean-up-my-mailbox/) | "clean up my mailbox" | Your mailbox sorted the way you want it from now on: the labels, the rules, and the old mail filed. | Your mailbox connected (Gmail or Outlook) |

## Installation

Install from this repository and new or improved skills reach you as we publish them. A downloaded ZIP does not
update.

### Claude (web and desktop, paid plans)

1. In the sidebar, click **Plugins**.
2. Click **Add**, then **Add marketplace**.
3. Enter `leadlysg/leadly-skills-pack`.
4. Click **Leadly** in the list and add it.

To get new skills, open the marketplace's menu on the **Plugins** page and choose **Check for updates**.

### Claude Code

```bash
/plugin marketplace add leadlysg/leadly-skills-pack
/plugin install leadly@leadly-skills-pack
```

Claude Code only updates plugins from other marketplaces when you allow it: run `/plugin`, open **Marketplaces**,
choose `leadly-skills-pack` and turn on auto-update. Or update by hand with `/plugin marketplace update`.

### Codex

```bash
codex plugin marketplace add leadlysg/leadly-skills-pack
```

Then install **leadly** from inside a Codex session. Update with `codex plugin marketplace upgrade`.

### ChatGPT

1. Download `leadly-skills-pack.zip` from the [latest release](https://github.com/leadlysg/leadly-skills-pack/releases/latest).
2. In the sidebar, click **Plugins**.
3. Click **Add**, then **Upload plugin archive**, and choose the file.

An uploaded file does not update. Download the new release and upload it again when we publish one.

## Usage

Ask for the job in your own words:

```
analyse my ads
plan my posts
clean up my mailbox
```

The skill asks its questions one at a time, with a suggested answer you can accept by saying "yes". At the end it
offers to remember your answers so it skips them next time.

## Your brand kit (optional)

`save-my-brand-kit` writes one short file about your business: what you sell, who to, prices, how you write, your
colours. Attach it to a chat, or keep it in a Claude Project, and every skill skips the questions it answers. No skill
needs it.

## Safety

- Nothing is sent, posted, deleted or paid for. You press the button.
- Skills use only the facts you give them, your files and the tools you connect. A missing fact is left as a gap for
  you to fill, never made up.
- Skills read only the accounts you connect to your AI app, and only for the job you asked for.

## Updates

See [CHANGELOG.md](CHANGELOG.md) and [VERSIONS.md](VERSIONS.md).

## Questions

[Open an issue](https://github.com/leadlysg/leadly-skills-pack/issues), or write to hello@leadly.sg.

## License

[MIT](LICENSE). Structure inspired by [Marketing Skills](https://github.com/coreyhaines31/marketingskills) by Corey
Haines (MIT).
