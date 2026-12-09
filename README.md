# Marmalade Agency Mode, no terminal needed

Offer AI search work to your clients: every Monday, which brands ChatGPT, Gemini, Perplexity, Google's AI answers
and Copilot recommend to each client's buyers, a ranked plan of pages to write or fix, a report under your own
brand, and HQ, one page that says which clients need you this week and why. It all runs on GitHub's machines. You
click buttons; nothing to install.

[Marmalade](https://github.com/AlexjComeau/marmalade) is open source. This template is its Agency Mode on a weekly
timer, set up from your browser.

## Set it up (about ten minutes)

1. **Make your copy.** Click **Use this template** at the top of this page, then **Create a new repository**.
   Choose **Private**: it holds your clients' answers and your retainers.
2. **Add your key.** Marmalade asks the apps buyers use through [Treg](https://treg.to), one key with one bill,
   paid per answer. Make a key at treg.to. In your new repo, open **Settings > Secrets and variables > Actions >
   New repository secret**, name it `TREG_TOKEN`, and paste the key there. Never paste it anywhere else.
3. **Set up your agency.** Open the **Actions** tab, choose **1. Set up your agency**, click **Run workflow**, and
   fill in your agency's name, your first clients' sites (`a.com,b.com`), and if you like a contact and a colour
   for client reports. It drafts each client's competitors and about 25 questions from its home page, for under a
   cent a client, and writes HQ.
4. **Read each client's questions.** They are in `clients/NAME/marmalade.toml`. Open one, click the pencil icon,
   fix any competitor that is wrong and cut questions no buyer would ask.
5. **First scan.** In **Actions**, choose **2. Weekly run** and click **Run workflow**. From then on it runs every
   Monday by itself. **3. Add clients** adds more whenever you win one; they are scanned the next Monday.

## Where to see it

- **HQ's summary** is on each run's summary page, in the Actions tab.
- **HQ and every client report** are under the run's **Artifacts** as `marmalade-hq`: download it and open
  `hq.html`. They are also committed to this repo each week.
- HQ holds your retainers, so it is never published as a web page.

## What it costs

Drafting is under a cent a client. A scan of 25 questions on six engines is about 60 cents a client, so a
book of ten clients is about $6 a week, paid to Treg per answer. `agency.toml` caps the spend: `monthly_cap`
($100 a month across every client) and `per_client_cap` ($10 a month for any one client). A run that would pass
either skips the client and says why. Change them in `agency.toml`.

## Your brand on client reports

`agency.toml` holds your name, contact, colour and logo. To add a logo, upload a PNG, JPG, SVG or WebP under
512 KB to the repo, then set `logo = "yourlogo.png"` in `agency.toml`. Set `whitelabel = true` to drop the small
"Made with Marmalade" line from everything a client sees.

## Optional

- **Slack, Discord or Teams.** Add the secret `MARMALADE_SLACK_WEBHOOK`, `MARMALADE_DISCORD_WEBHOOK` or
  `MARMALADE_TEAMS_WEBHOOK`, and each Monday's run posts HQ's summary there
  ([how to make each webhook](https://github.com/AlexjComeau/marmalade/blob/main/docs/slack.md)).
- **Owners, retainers and renewals.** Each `[[client]]` in `agency.toml` has `owner`, `retainer` and `renews`. HQ
  uses them for each owner's book, your margin after API spend, and renewals coming up with no rise.

## Rather run it on your own computer?

Paste this into Claude Code, Codex or any coding agent:

```text
Set up Marmalade Agency Mode for my agency from github.com/AlexjComeau/marmalade
```

On your own machine it can draft and ask through the coding agent you are signed in to, with no key at all.
[The Agency Mode guide](https://github.com/AlexjComeau/marmalade/blob/main/docs/agencies.md) has everything else.

## What is in this repo

- `.github/workflows/setup.yml`: step 3, run once.
- `.github/workflows/weekly.yml`: step 5, then every Monday at 07:17 UTC and whenever you click **Run workflow**.
- `.github/workflows/add-clients.yml`: new clients, any time.
- After setup: `agency.toml`, `clients/` (one Marmalade project per client), `hq.html` and `hq.json`.

MIT licensed. Questions and problems: [Marmalade's issues](https://github.com/AlexjComeau/marmalade/issues).
