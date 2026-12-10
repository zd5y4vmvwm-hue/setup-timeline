# Howie setup timeline, Sep 2026 to Dec 8, 2026

Everything with a real date behind it, grouped by month and lane. Times are Eastern (ET). Items marked approx are inferred from file or record times.

| Figure | Value | Detail |
|---|---|---|
| Build start | Sep 15, 2026 | 9:55 PM ET, GitHub zd5y4vmvwm-hue created |
| First break | Sep 29 to Oct 1 | Account recovered 11:37 PM Sep 29, first blocked sign-in 10:21 PM Oct 1 |
| Blocked sign-ins | 4 | Oct 1, Oct 4, Nov 24, Dec 3 |
| Google OpenAI access notices | 14 | Oct 2 to Dec 7 in my search; an earlier audit counted 15 |

**Read this first.** Oldest mail the connector shows in sfallett4@ is Aug 2011, so the email hub is years older than the bot build. The bot and wallet build starts Sep 15, 2026. Things started working with the paper books on Nov 28 and live trading on Dec 2, and the security breaks cluster before and after: Sep 29 to Oct 4, Nov 24 to Nov 28, and Dec 3 to Dec 6. 2 green and 17 red turning points are marked below.

## Key

- **Lanes:** Accounts, Security, Bots, Infra, Wallets
- **Started working:** green turning point
- **Fell apart:** red turning point

## Timeline by month

### Before September 2026

- **Aug 2011 (approx)** [Accounts] [approx]
  Oldest mail in sfallett4@ that the connector can see. Search floor: nothing before Aug 2011. Real creation date is not shown in mail.
  Source: Gmail connector date searches
- **Jan to Apr 2026 (approx)** [Wallets] [approx]
  Howie's own FaP4 wallet was sniping very new coins in this window. This is trading history, not a creation date.
  Source: Memory (wallet-intel audit)

### September 2026

- **Tue Sep 15, 9:55 PM ET** [Accounts]
  GitHub zd5y4vmvwm-hue created (Apple Hide My Email relay login). First dated step of the current build.
  Source: GitHub API created_at, github-audit/relay-audit-20261201.md
- **Tue Sep 22, 11:47 AM ET** [Accounts]
  OpenAI API org created under the Apple relay address starting 7shg...@privaterelay.
  Source: OpenAI org record found in the earlier box audit (NN-18)
- **Sat Sep 26, 7:06 PM ET** [Accounts] [approx]
  Old GitHub account icommas1: earliest mail addressed to icommas1 <sfallett4@...> is a Pump.fun OAuth notice (7:17 PM, free Copilot access). No GitHub welcome or verify-email mail for icommas1 was found before this, so its creation date is unknown and this is the earliest evidence. A GitHub 'Welcome to GitHub' marketing mail on Sep 27, 12:24 AM ET is not proof of creation. Howie says its login email may have been an Apple Hide My Email alias starting with 7, which was not found in this Gmail.
  Source: Gmail GitHub notice, relay-audit-20261201.md
- **Sun Sep 27, 6:50 PM ET** [Security]
  Google says the sfallett4@ password was changed.
  Source: Gmail notice
- **Sun Sep 27, 10:17 PM ET** [Accounts]
  Signed in to privy.io with Google. Google then listed the data shared with privy.io.
  Source: Gmail notice (Sep 27, 10:17 PM)
- **Tue Sep 29, 11:37 PM ET** [Security] **FELL APART**
  Google says the account was recovered. Same minute, icommas1 authorized the Grok Sign-In OAuth app on GitHub.
  Source: Gmail notice; GitHub OAuth notice in relay-audit-20261201.md

### October 2026

- **Thu Oct 1, 4:45 PM ET** [Accounts]
  icommas1 authorized the BecsBot Paper OAuth app.
  Source: Gmail GitHub notice, relay-audit-20261201.md
- **Thu Oct 1, 9:31 PM ET** [Security] **FELL APART**
  Google says the account was recovered again.
  Source: Gmail notice
- **Thu Oct 1, 10:21 PM ET** [Security] **FELL APART**
  Google blocked a sign-in that used the correct password. First blocked attempt.
  Source: Gmail notice
- **Fri Oct 2, 12:22 AM ET** [Security] **FELL APART**
  First of 3 Google notices that OpenAI was allowed access to Google data (12:22, 12:31 and 12:32 AM). Start of the OpenAI access run.
  Source: Gmail notice
- **Sun Oct 4, 5:13 PM ET** [Security] **FELL APART**
  Google blocked another correct-password sign-in.
  Source: Gmail notice
- **Fri Oct 9, 5:36 PM ET** [Accounts]
  First repo Bexs created on zd5y4vmvwm-hue.
  Source: GitHub API, relay-audit-20261201.md
- **Fri Oct 9, 5:59 PM ET** [Security]
  GitHub asked to review a sign-in on icommas1 (unrecognized location).
  Source: Gmail GitHub notice, relay-audit-20261201.md
- **Mon Oct 12, 8:32 AM ET** [Infra]
  First sign of Howie reaching Render: a Sign in with Google notice.
  Source: Gmail, relay-audit-20261201.md
- **Mon Oct 12 (time not shown)** [Accounts] [approx]
  OpenAI mail: you updated a Site's access to ChatGPT (REA Cloud Analysis). Year not shown on the screenshot.
  Source: Howie's Yahoo spam screenshot, openai-screenshot-hunt/gmail
- **Mon Oct 12, 11:47 PM ET** [Accounts]
  Old GitHub account icommas1: GitHub OAuth grant to the Privy app, read-only public access.
  Source: Gmail notice
- **Wed Oct 14, 11:47 PM ET** [Security] **FELL APART**
  Another Google OpenAI access notice.
  Source: Gmail notice
- **Sat Oct 17, 12:08 PM ET** [Security]
  OpenAI new sign-in on the Platform from Dallas, US.
  Source: Gmail notice (11:08 AM CDT)
- **Wed Oct 21 (time not shown)** [Accounts] [approx]
  OpenAI charged $10.00 to fund the API account. Year not shown on the screenshot.
  Source: Howie's Yahoo spam screenshot, openai-screenshot-hunt/gmail
- **Wed Oct 21, 3:22 PM ET** [Security]
  GitHub 2FA requirement notice for icommas1.
  Source: Gmail GitHub notice, relay-audit-20261201.md
- **Wed Oct 21, 10:42 PM ET** [Security]
  OpenAI new sign-in on ChatGPT Web from Brussels, BE.
  Source: Gmail notice (Oct 22, 4:42 AM CEST)
- **Oct 23, Oct 25 and Oct 26 (4:17 PM, 1:20 PM, 8:15 PM ET)** [Security] **FELL APART**
  Three more Google OpenAI access notices.
  Source: Gmail notice
- **Oct 20 to 27 (per Howie)** [Security] [approx] **FELL APART**
  Old GitHub account icommas1 banned for bot activity, Oct 20 to 27 (per Howie), no email found. I searched Gmail for GitHub suspension, flagged, disabled and terms-of-service mail and found none. GitHub mail to icommas1 in that window: Supabase OAuth Oct 20 5:42 PM, 2FA notice Oct 21 3:22 PM, last repo workflow mails Oct 22 1:59 and 2:02 PM, Copilot app download link Oct 26 11:56 PM ET.
  Source: Howie (relayed); Gmail GitHub search Oct 20 to Oct 31, 2026; relay-audit-20261201.md
- **Tue Oct 27, 4:15 PM ET** [Infra] [approx]
  Google: Welcome to Google on your Linux. First Linux device sign-in, most likely this box.
  Source: Gmail notice
- **Wed Oct 28, 7:58 AM ET** [Accounts]
  Last GitHub mail for icommas1: a GitHub Support portal verification code (one also on Oct 27, 3:22 PM ET). By Dec 1 the public profile returned 404.
  Source: relay-audit-20261201.md, section 2; Gmail GitHub Support codes
- **Thu Oct 29, 6:19 PM ET** [Infra]
  Private repo becs-backend-private- created on zd5y4vmvwm-hue.
  Source: GitHub API, relay-audit-20261201.md
- **Thu Oct 29, 8:50 PM ET** [Infra]
  Render service becs-backend created in the dotsRendr workspace.
  Source: Render connector createdAt 2026-10-30T00:50Z

### November 2026

- **Sun Nov 1, 2:59 AM and 8:35 AM ET** [Security] **FELL APART**
  Two more Google OpenAI access notices.
  Source: Gmail notice
- **Sun Nov 1, 8:57 AM ET** [Accounts]
  OpenAI support case 18850737 escalated to a specialist after Howie asked for a higher-up. A second case, 18851623 (age classification), got a reply at 9:39 AM.
  Source: Gmail notice
- **Sat Nov 14, 11:53 PM ET** [Bots] [approx]
  This bot (No Name) created.
  Source: Local agent store createdAt, agent-data/agents
- **Nov 18 to Nov 22** [Security] **FELL APART**
  Three more Google OpenAI access notices (Nov 18 5:35 PM, Nov 18 8:10 PM, Nov 22 1:19 PM ET).
  Source: Gmail notice
- **Sun Nov 22, 5:51 PM ET** [Infra]
  Public repo brain created on zd5y4vmvwm-hue (GitHub Pages).
  Source: GitHub API, relay-audit-20261201.md
- **Tue Nov 24, 12:16 AM ET** [Security] **FELL APART**
  Google blocked a correct-password sign-in.
  Source: Gmail notice
- **Wed Nov 25, 2:54 PM ET** [Security]
  OpenAI new sign-in on the Platform from Toronto, CA.
  Source: Gmail notice
- **Fri Nov 27, 3:15 PM ET** [Bots] [approx]
  Desk crew bots exist: Scout, Trader and Risk Boss (3:15 PM), Lady Boss, then called Seeker (4:23 PM), Watcher (8:28 PM).
  Source: Local agent store createdAt in agent-data/agents; memory for the Seeker name
- **Fri Nov 27, 8:33 PM ET** [Bots] [approx]
  Fleet 2 created together: Desk Boss 2, Scout 2, Trader 2, Risk Boss 2, Seeker 2.
  Source: Local agent store createdAt
- **Fri Nov 27, 10:34 PM ET** [Security] **FELL APART**
  Google says the password was changed and the account recovered, both at 10:34 PM.
  Source: Gmail notice
- **Fri Nov 27, 11:26 and 11:35 PM ET** [Infra]
  Vercel projects howie-private-desk and howie-private-brain created in team brain.
  Source: Vercel connector createdAt
- **Sat Nov 28, 7:31 AM ET** [Security] **FELL APART**
  Another Google OpenAI access notice.
  Source: Gmail notice
- **Sat Nov 28, 11:04 AM ET** [Bots] [approx]
  Loki Sniper bot created. Privacy Opt-Out Manager followed at 1:29 PM.
  Source: Local agent store createdAt; memory (Privacy Opt-Out Manager about Nov 28)
- **Sat Nov 28, 12:25 PM ET** [Bots] [approx] **STARTED WORKING**
  First paper books and launch watcher running on the box (pm2 nn-paper, nn-launch-watcher).
  Source: pm2 jlist created_at (read only)
- **Sun Nov 29, 2:55 PM to 4:59 PM ET** [Infra]
  Desk Boss settings file backups made: pre-statsmove 2:55 PM, pre-loki 3:55 PM, pre-jobboard 4:59 PM.
  Source: File mtimes, /workspace/solana-desk/.env.bak-*
- **Sun Nov 29, 10:34 PM ET** [Bots] [approx]
  Shed Miner bot created.
  Source: Local agent store createdAt

### December 2026 (to Dec 8)

- **Tue Dec 1, 2:07 AM ET** [Infra]
  Vercel project longshot-pools-demo created.
  Source: Vercel connector createdAt
- **Tue Dec 1, 5:49 AM ET** [Infra]
  tg-reader files (Telegram personal-account reader) written. No session files, not running.
  Source: File mtimes, /workspace/tg-reader
- **Tue Dec 1, 9:13 AM ET** [Security]
  commicoms@ asked to add sfallett4@ as a recovery contact.
  Source: Gmail notice
- **Tue Dec 1, 9:33 and 10:52 AM ET** [Infra]
  Desk Boss settings file last edited 10:52 AM, backup pre-sauce-cut at 9:33 AM. The CabalSpy key sits in these 5 files.
  Source: File mtimes, /workspace/solana-desk/.env and .env.bak-pre-sauce-cut
- **Tue Dec 1, 1:17 PM ET** [Security]
  Google: new sign-in on a Linux device.
  Source: Gmail notice
- **Tue Dec 1, 1:54 PM ET** [Infra]
  Render service desk-edge created. At 7:14 PM gpt-desk-telegram-receiver and rea-native-backend were created. desk-edge and rea-native-backend show suspended by user.
  Source: Render connector createdAt, updatedAt and suspenders
- **Tue Dec 1, 5:25 PM to 7:33 PM ET** [Bots] [approx]
  More paper books started: fleet2-qf 5:25 PM, nn-paper-x12 5:56 PM, curve22-paper 6:16 PM, fleet2-paper 7:17 PM, sniper-live 7:33 PM.
  Source: pm2 jlist created_at (read only)
- **Tue Dec 1 (time not stated)** [Wallets] [approx] **FELL APART**
  Howie said Desk Boss had a memory wipe after files and tokens were dumped to Telegram, and a bot wallet was added to a Render backend. SOL moved out and that wallet is treated as burned.
  Source: Memory, Howie Dec 1 (Desk Boss)
- **Wed Dec 2, 9:50 AM ET** [Bots] [approx]
  seeker-live process started on the box.
  Source: pm2 jlist created_at (read only)
- **Wed Dec 2, 10:06 AM ET** [Wallets] **STARTED WORKING**
  Howie says go: live trading starts on the Lady Boss wallet after Desk Boss sent it 0.159 SOL. Trade size set to $8. About 0.26 SOL more came later from the main wallet (date not stated).
  Source: Memory, Howie Dec 2
- **Wed Dec 2 (time not stated)** [Wallets] [approx]
  Howie sent 3 more wallets to store: GsJQ...bHivi, first scraper bot wallet 7ukr...u7ik, and 9co8...Gde. None audited yet.
  Source: Memory, Howie Dec 2
- **Wed Dec 2, 8:13 PM ET** [Bots] [approx]
  New Bot 1.0 created.
  Source: Local agent store createdAt
- **Thu Dec 3, 1:43 AM ET** [Security] **FELL APART**
  Google blocked a correct-password sign-in. Fourth block.
  Source: Gmail notice
- **Sun Dec 6, 5:44 PM ET** [Security] **FELL APART**
  Critical alert for stevenfallett@, which uses sfallett4@ as its recovery email. Sign-in attempt flagged.
  Source: Gmail notice
- **Mon Dec 7, 1:04 AM ET** [Security] **FELL APART**
  Latest Google OpenAI access notice in my search.
  Source: Gmail notice
- **Tue Dec 8, 5:56 PM and 6:02 PM ET** [Accounts]
  Privy login code, then Welcome to Privy at 6:02 PM. The Privy developer dashboard account now exists under sfallett4@.
  Source: Gmail notice
- **Tue Dec 8, 6:04 PM ET** [Infra]
  CabalSpy key removal requested. Key found in the Desk Boss settings file and its 4 backups.
  Source: Request relayed from Howie; file check on the box
- **Tue Dec 8 (status as of today)** [Accounts]
  Old GitHub account icommas1 is dead: public GitHub returned 404 for the profile and its repos on Dec 1. The same handle appears on ChatGPT as @icommas1 ("Bank tom"), which is still active with 16B lifetime tokens, per Howie's screenshot today.
  Source: relay-audit-20261201.md (404 on Dec 1); Howie's screenshot today (relayed)

## Old GitHub account icommas1

- **Creation: unknown (approx, on or before Sat Sep 26, 7:06 PM ET)** [Accounts] [approx]
  Earliest mail addressed to icommas1 <sfallett4@...> is a Pump.fun OAuth notice on Sep 26, 7:06 PM ET. No GitHub welcome or verify-email mail for icommas1 was found, and the Sep 27 12:24 AM ET 'Welcome to GitHub' mail is marketing. Howie says its login email may have been an Apple Hide My Email alias starting with 7; not found in this Gmail.
  Source: Gmail GitHub notices; relay-audit-20261201.md; memory (Howie)
- **Mon Oct 12, 11:47 PM ET** [Accounts]
  GitHub OAuth grant to the Privy app on icommas1, read-only public access.
  Source: Gmail notice
- **Oct 20 to 27 (per Howie)** [Security] [approx] **Break**
  Banned for bot activity, Oct 20 to 27 (per Howie), no email found. No GitHub suspension or flagged mail in Gmail. Last repo workflow mails Oct 22 1:59 and 2:02 PM, Copilot app link Oct 26 11:56 PM ET.
  Source: Howie (relayed); Gmail GitHub search Oct 20 to Oct 31, 2026; relay-audit-20261201.md
- **Status today (Dec 8)** [Accounts]
  Dead on GitHub: public profile and repos returned 404 on Dec 1. The same handle appears on ChatGPT as @icommas1 ("Bank tom"), still active with 16B lifetime tokens, per Howie's screenshot today.
  Source: relay-audit-20261201.md (404 on Dec 1); Howie's screenshot today (relayed)

## Gaps in the record

- **Account creation dates missing (biggest gap).** No dated creation for icommas1 (first mail Sep 26), stevenfallett@ (first seen as a recovery alert Dec 6), the Telegram bots, Dot, or the Apple relay accounts other than zd5y4vmvwm-hue.
- **No Desk Boss deletion date (biggest gap).** Desk Boss and Dot have no record in this box's bot store. The only dated evidence is Howie's Dec 1 note about a memory wipe. I did not find a deletion event.
- **Wallet dates are not verified on-chain (biggest gap).** The public Solana RPC rate-limited the first-transaction lookup. Only Dec 2 events (live go, funding, 3 wallets stored) and the Jan to Apr 2026 FaP4 trading window come from memory.
- **Sep 15 to Sep 26 is quiet.** Between the zd5y4vmvwm-hue creation and the first icommas1 mail there is nothing dated in these sources.
- **icommas1 ban date not pinned.** Howie says banned for bot activity Oct 20 to 27. No suspension email found. Last GitHub mail Oct 28, profile gone by Dec 1.
- **Not checked.** Cloudflare and Firebase projects (Firebase is not signed in on this box), Telegram BotFather creation dates, and the Yahoo mailbox beyond one screenshot (year not shown).

## Sources used

| Source | What it gave |
|---|---|
| Gmail connector (sfallett4@) | Google security alerts, OpenAI notices and sign-ins, Privy mail, support cases, oldest mail |
| github-audit/relay-audit-20261201.md | GitHub creation and repo dates, icommas1 OAuth history, Render facts |
| Render and Vercel connectors | Service and project createdAt, suspended flags |
| agent-data/agents store records | Bot createdAt (approx, local store) |
| pm2 jlist (read only) | Process start dates, used for paper book starts |
| File mtimes on the box | Settings file backups, tg-reader |
| Yahoo spam screenshot | Oct 12 OpenAI site access, Oct 21 $10 API funding (year not shown) |
| Memory | Dec 1 Desk Boss wipe, Dec 2 live trading and wallets, FaP4 window |
