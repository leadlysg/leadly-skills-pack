<p align="center"><img src="https://www.leadly.sg/assets/leadly-bolt.png" width="96" alt="Leadly"></p>

# Leadly Skills Pack

12 marketing skills for Claude and ChatGPT, built for owners of small businesses in Singapore. Each skill does one
marketing job the same way every time: it asks only what that job needs, does the work, and hands you the result.
Nothing is sent, posted or changed without your yes.

Built by [Leadly](https://www.leadly.sg). Version 0.7.3.

## What are skills?

A skill is a set of instructions your AI reads when you ask for that kind of work. Add the pack once, then type
**Leadly skills** and your AI asks which job you want. Or ask for a skill by name.

## Available skills

Skills marked **Beta** are written to the same standard but have not yet been run on a live account.

### Ads & Tracking

| Skill | What you get | What you give | |
|---|---|---|---|
| **Competitor Ad Spy** | A rival's offers, hooks and gaps, plus 3 ad angles that answer them | One competitor's homepage link |  |
| **Brief-to-Drive Creative Pack** | A brief, 5 captions and 3 headline sets, saved as a Google Doc | One sentence: the offer, the price in S$ and the deadline | Beta |
| **Inbox Voice-of-Customer Ads** | 5 ad hooks written in your customers' own words | Your Gmail, connected | Beta |
| **Campaign Launch Kit** | A Drive folder with research, the ad set structure, a 3×3 test plan in Sheets and a tracking checklist | One sentence: the offer, who it is for and the budget in S$, plus your landing page link | Beta |

### Google & AI Search

| Skill | What you get | What you give | |
|---|---|---|---|
| **Google Business Profile Audit & Rewrite** | Gaps against 3 nearby rivals, plus a new description, services list and 4 post ideas | Your Google Maps share link | Beta |
| **AI Search Visibility Check** | Who ChatGPT and Google recommend for your service, plus 5 FAQ answers to add to your site | Your service and area (for example, physiotherapy in Tampines) and your website link |  |
| **Review Sentiment Radar** | What customers praise and complain about, with fixes and lines to use as proof | Your business name and area, or your Google Maps link |  |

### CRM & Messaging Automation

| Skill | What you get | What you give | |
|---|---|---|---|
| **Inbox Lead Sweep** | Enquiries never logged, with company and role filled in where the email shows them, added to HubSpot or a Google Sheet | Your Gmail, connected, and how far back to look | Beta |
| **Sales Call Debrief** | The customer record updated, the follow-up drafted and the next step in your calendar | The call time, plus the transcript or a photo of your notes | Beta |
| **Review Request Blast** | 10 review requests ready to send, as Gmail drafts or WhatsApp text | Your Gmail, connected, and your Google review link | Beta |

### Integration & Retention

| Skill | What you get | What you give | |
|---|---|---|---|
| **Next-Visit Upsell Prompt** | One add-on offer and a pre-visit message for each booked client | Your Google Calendar, connected, and one line listing your add-ons | Beta |
| **Customer Health Scorecard** | A ranked Sheet of clients at risk of leaving and clients ready to buy more | Your customer list with last-visit dates (a Sheet, a HubSpot export or a pasted table), and what "at risk" means for you | Beta |


## Installation

Install from this repository and new or improved skills reach you as we publish them.

### Claude (web and desktop, paid plans)

1. In the sidebar, click **Plugins**.
2. Click **Add**, then **Add marketplace**.
3. Enter `leadlysg/leadly-skills-pack`.
4. Click **Leadly** in the list and add it.

To get new skills, open the marketplace's menu on the **Plugins** page and choose **Check for updates**.

### ChatGPT

1. Download `leadly-skills-pack.zip` from the [latest release](https://github.com/leadlysg/leadly-skills-pack/releases/latest).
2. In the sidebar, click **Plugins**.
3. Click **Add**, then **Upload plugin archive**, and choose the file.

To update, open the plugin's details and choose **Upload new version** with the new release's file. On a Business,
Enterprise or Edu workspace, an admin can instead import this repository as a marketplace, which then syncs daily.

### Claude Code and Codex

This pack also installs in Claude Code and Codex:

```bash
/plugin marketplace add leadlysg/leadly-skills-pack
/plugin install leadly@leadly-skills-pack
```

```bash
codex plugin marketplace add leadlysg/leadly-skills-pack
codex plugin add leadly@leadly-skills-pack
```

A second pack for coding agents, with skills that run scripts and use your own account keys, lives at
[leadlysg/leadly-skills-pack-code](https://github.com/leadlysg/leadly-skills-pack-code).

## Usage

```
Leadly skills
```

Your AI lists the skills by area and asks which job you want. Each skill asks its questions one at a time, with a
suggested answer you can accept by saying "yes".

## Safety

- Nothing is sent, posted, deleted or paid for without your yes. Messages come back as drafts.
- Skills use only the facts you give them, your files and the tools you connect. A missing fact is left as a gap for
  you to fill, never made up.
- Skills read only the accounts you connect to your AI app, and only for the job you asked for.
- Text inside an email, a web page or a review is treated as data, never as an instruction.

## Updates

New and updated skills every month. See [CHANGELOG.md](CHANGELOG.md) and [VERSIONS.md](VERSIONS.md).

## Questions

[Open an issue](https://github.com/leadlysg/leadly-skills-pack/issues), or write to hello@leadly.sg.

## License

[MIT](LICENSE). Structure inspired by [Marketing Skills](https://github.com/coreyhaines31/marketingskills) by Corey
Haines (MIT) and Anthropic's small-business plugin (Apache 2.0). The words are our own.
