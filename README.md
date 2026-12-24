# Reddit Ads Agent

See where your Reddit Ads spend goes and what to look at first. Your AI assistant checks the account, proposes communities and keywords, drafts ads in plain language, sorts comments, compares placements and plans one clean test. Answers show the numbers and the dates, and say what was not checked.

Here "Agent" means that the assistant takes one Reddit Ads task from your question to a list or draft that you decide on. It does not run by itself, does not watch your account and changes nothing without your yes.

This plugin is independent of Reddit. Reddit does not make, sponsor or endorse it.

## How to start

1. Install the plugin.
2. Choose what you need:
   - **Planning and writing:** the community list, the ads and the test plan need no account access. Describe your product and your customer.
   - **Live data:** for the audit, the placements and the comments, add an MCP connector that can read Reddit Ads in the settings of your AI app.
   - **Files:** or download reports from Reddit Ads as CSV and add them to the chat, or paste the comments. No connector is needed.
3. Ask one of the questions below. If something is missing, the skill asks for it.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Audit my Reddit ads and show what to fix first."
- "Which subreddits and keywords fit our standing desk, and which should we exclude?"
- "Write five Reddit ads for our free trial that do not sound like advertising."
- "Sort the comments under my ads and draft replies to the questions."
- "Do our ads work better in the feed or in conversations?"
- "Plan a test of two Reddit ads and tell me what budget it needs."

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `reddit-ads-account-checkup` | "Check my Reddit Ads account" | A ranked fix list with the spend behind each item |
| `reddit-ads-community-picker` | "Where should I advertise on Reddit?" | Communities, interests and keywords to target, test or exclude, with reasons |
| `reddit-ads-message-set` | "Write Reddit ads for this offer" | Four to six ads with character counts and the source of each claim |
| `reddit-ads-comment-review` | "What do people say under my ads?" | Sorted comments, reply drafts, and changes for the ad or page |
| `reddit-ads-placement-review` | "Feed or conversations?" | Keep, separate, test, exclude or too little data for each row |
| `reddit-ads-test-plan` | "How do I test this?" | Versions, budget, days and the decision rule before the start |

## What data each skill uses

| Data | Used for |
|---|---|
| Reddit Ads reports and settings | `reddit-ads-account-checkup` and `reddit-ads-placement-review` |
| Comments under your ads, without user names | `reddit-ads-comment-review` |
| Your description of the product, the customer and the offer | `reddit-ads-community-picker`, `reddit-ads-message-set` and `reddit-ads-test-plan` |

## Stay in control

The plugin contains only text instructions. It has no connector, scripts or automation of its own. What the assistant can read or change depends on the connector you add.

The checkup and the test plan change nothing. The other four can edit targeting, placements, hours, budgets or ad text, create paused ads or ad groups, post a reply, and remove, lock or mark a comment as spam, but only if your connector supports it. They show the old and new value, or the exact text, and wait for your yes. Each public reply needs its own yes. So does starting an ad, because it spends money. That is an instruction, not a technical lock, so check the permissions of your connector.

What the plugin cannot do:

- forecast how many results you will get or what they will cost;
- influence how Reddit shows, prices or approves ads;
- write posts, reviews or comments that pretend to come from ordinary users;
- make pictures or video.

## If something does not work

- **The assistant says there is no data:** check that your connector is signed in and can see the right ad account, or add an export.
- **Rows are missing:** the Reddit dashboard shows up to 100 rows in a breakdown. Export a report or choose fewer campaigns.
- **There are no numbers by device or hour:** your report may not have them. The placement skill says what to do instead.
- **The assistant cannot open a community:** use the reading list from the skill and paste your notes without user names.
- **A reply cannot be posted:** your connector may only read, or your user may lack administrator access. Copy the text and post it from the advertiser's account.
- **The answer is "too little data":** the skills give no verdict on a handful of results. Choose longer dates or wait.

## Privacy and support

The plugin collects nothing and stores nothing. See [PRIVACY.md](PRIVACY.md). For questions and problems, open an issue in the Issues tab of this repository, without personal or account data.

## License

MIT. See the LICENSE file.
