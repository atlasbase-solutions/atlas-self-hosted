# Changelog

All notable changes to the Atlas Self-Hosted distribution are documented here, newest release first. The version is the Atlas release number: Portal, Tracking Gateway, the migrator, the operator tools, the Portal SPA and the edge image are one release unit and always carry the same number. `UPGRADE.md` lists the supported source versions and the upgrade steps of each release.

Version 1.0.9 is the first public release of this repository. Its section lists every customer-facing change made since the 1.0.0 baseline, so that an installation made from an earlier private build can see everything it is about to receive.

## 1.5.5 — 2026-12-26

Changes since 1.5.3.

### Features

- One partner can now have a different revenue-model deal without a separate offer. On the partner card, next to the individual percentage and thresholds, you can set what happens to a negative period, the partner's own share scale and the partner's own percentages for the deductions of the offer's formula. A partner group can have its own negative balance rule and share scale too. An empty field means "same as the offer", so the percentage is no longer required. The accrual breakdown marks deductions that use individual terms. The same fields are available in the public API for partner terms and group rates.
- A revenue model can now be counted for a calendar month while partners are paid more often. With "Calendar month" selected, every payout period accrues the month to date minus what has already been accrued: the share scale and the cap apply to the month, the fixed part and the guarantee are accrued once, when the month ends, and an event rejected after its week was closed is corrected by the next week of the same month. The accrual shows how its amount was derived. Existing revenue models keep counting per payout period.
- A goal paid as RevShare or Hybrid now says that a share of NGR, GGR or deposits for a period is set in the offer's "Revenue model" section, and links to it.
- The share scale of a revenue model can be counted by the number of approved conversions of a goal instead of the amount of revenue, for example 25% below 10 first deposits and 30% from 10. A conversion counts in the calculation in which it was approved. The same choice is available for a partner's and a partner group's own scale. The formula gets a third kind of line, a fixed amount withheld for every event of a goal. The number of events in an accrual breakdown no longer includes refunds.
- A revenue model can be split into products, for example casino and sport, each with its own events, deductions and share; the negative result of one product either reduces the others or stays with its product. Conditions give players from selected countries or landings their own share and deductions, and a partner's individual terms can also name the partner's campaigns and link labels. The country and the landing come from the click that brought the player and apply to all of the player's later events. The accrual shows the calculation of every part. The rate matrix of per-conversion goals gets the landing as a dimension.

### Fixes

- A revenue model whose share scale pays each layer at its own rate is now calculated the same way on every recalculation. Previously only the first calculation of a period used the layers; the next one paid the rate of the reached step on the whole base, so the partner was credited more than the deal says. Amounts of open periods are corrected automatically.
- A conversion reported by the player's identifier, without a click, now gets the rate matrix row of the player's own country, device, OS, browser and landing. Previously such a conversion had no country and was paid at the goal's base rate even when the matrix had a row for that country. This changes the amounts of new accruals on offers with a rate matrix; existing accruals are not recalculated. Device, OS and browser are known only for players whose first click arrives after the upgrade.
- The breakdown of a revenue-model accrual now lists the fixed part, the guarantee and the cap when they changed the amount, so the accrued sum can be derived line by line. A zero carry-over is no longer shown.
- A revenue-model accrual of an open period is now recalculated when all of the partner's events in the period have been rejected; previously it kept the old amount. An event removed from the formula in the middle of a period stays in the calculation of that period, which follows the formula it started with. A "not calculated" mark is removed once the accrual can be calculated again.

## 1.5.3 — 2026-12-26

Changes since 1.5.2.

### Security

- The portal and the gateway are built with Go 1.27.5 and an updated network library. This closes published denial-of-service issues in request and header parsing, HTTP/2 handling and JSON decoding.

### Features

- The clicks of one campaign can now be split between 2 to 10 landing pages of its offer by weight. The split can be turned on, changed or turned off while the campaign is running, and the tracking link stays the same. The campaign shows which landing page converts better and an estimated spend and ROI for each one. The results of an offer's own landing rotation no longer include clicks from campaigns that choose the landing page themselves, so past comparisons may change slightly.
- An offer's domains can be checked on demand: the portal server connects to each of them and shows the step where the connection breaks — name resolution, connection, TLS, certificate or download. The portal then makes outbound DNS queries and connections to the offer's own domains on ports 443 and 80; allow them in the egress firewall if you want to use the check.
- With a license that names only the portal domain, the network owner changes tracking and postback domains in Settings → Domains without having the license reissued. The screen shows how many domain slots are used and does not let you exceed the number in the license; domains that already work are never switched off.

  A tracking domain you remove can keep accepting clicks until a date you choose, for up to 90 days, and is then removed automatically. This works with any license. The license check now also reports the number of tracking domain slots in use, without domain names.

## 1.5.2 — 2026-12-22

Changes since 1.5.1.

### Fixes

- A first start on empty volumes no longer fails at the gateway migration with a refused ClickHouse connection: the ClickHouse health check (and the Kubernetes startup and readiness probes) now reach the server over the network, so they pass only after its one-time initialisation has finished rather than during it.

## 1.5.1 — 2026-12-22

Changes since 1.4.0.

### Features

- Analytics → Cohorts is now a cohort builder: pick who enters the cohort and what should happen to them, add conditions on offers, partners, countries, sub labels and event amounts, and see the result immediately as curves by age or as a classic cohort table. Templates cover click conversion speed, registration to first deposit, second deposit and player value; an optional expectation (for example 35% first deposits by day 3) highlights partners that fall behind, and network staff can open the list of players behind any cell. Cohorts from a player event also work without the event analytics store.

### Fixes

- Click cohorts filtered by a conversion goal no longer fail with an internal error.
- Cohort columns D3, D7, D14 and D30 now cover every day of their window (D2–3, D4–7, D8–14, D15–30): events on the days between the columns were previously left out of the matrix, its totals and the cumulative mode. An unfinished row no longer shows a total that includes cells still hidden as not yet due.
- In the cohort builder, a goals block marked as needing a fix no longer draws a second red stripe across the left edge of its goal chips; the block is marked by a single stripe at its edge and the chips stay aligned.

## 1.4.0 — 2026-12-04

Changes since 1.3.3.

### Features

- Every portal user can connect an AI assistant — Claude, ChatGPT and any other AI agent that supports MCP — to the network's data at `https://<portal domain>/mcp`. The person signs in to the portal and approves the assistant on a consent screen; the assistant then gets the statistics, offers, conversions and payouts that this person sees in the portal, with the rights of their account and without payment details, contacts, visitor IP addresses or secrets. Users see and revoke their connections under Account → AI assistants, and the network owner turns AI assistant access on or off per role or per person and sees every connection of the network under Settings → API.

## 1.3.3 — 2026-11-24

Changes since 1.3.2.

### Security

- The portal and the gateway are built with Go 1.27.4 and `github.com/klauspost/compress` v1.20.2, which close a published crash in the HTTP/1 server and a panic in frame decompression.

### Features

- A self-hosted installation now applies the terms carried by its license: when the license sets a limit on advertisers, service API keys or webhook endpoints, nothing can be created above it, and the License section in Settings shows these terms (“no limits” when the license carries none). New terms arrive with the next license check, without replacing the key. Once an hour the portal counts the month's attributed conversions and reports this single number with the license check; it never blocks traffic. Licenses issued before this release carry no terms and keep working as before.

## 1.3.2 — 2026-11-16

Changes since 1.3.1.

### Fixes

- The portal reads more consistently: amounts are formatted for your language on every screen and so are rate percentages (no more `1840.000000 EUR` in anti-fraud, `1840.00` in campaigns or `12.5 %` in a Russian offer card); the revenue model form shows rates without trailing zeros and accepts a decimal comma, screen descriptions are shorter, internal technical terms and raw codes are replaced with plain names, the anti-fraud overview and investigation queue use the same cards, tables and filters as the rest of the portal, and dashboards no longer repeat the same numbers or show empty widgets.
- The portal now ships its fonts with the web app instead of loading them from Google Fonts, so it looks the same in a closed network without internet access and visitors' browsers no longer contact a third party.

## 1.3.1 — 2026-11-15

Changes since 1.3.0.

### Security

- Portal accounts can now be protected with a second sign-in factor: a one-time code from an authenticator app (TOTP), with ten single-use recovery codes for a lost phone. Any user can turn it on under Account → Security, and the network owner can make it mandatory separately for network staff, advertiser accounts and partner accounts under Settings → Security; a user without a factor in a required group sets it up right after entering the password. Whoever may reset a user's password may also reset their second factor, the account owner gets an email about every change, and every change is recorded in the activity log. A password reset by email does not remove the second factor.

## 1.3.0 — 2026-11-12

Changes since 1.2.3.

### Features

- In `direct` mode the bundled edge serves the certificates the network owner uploads in Settings → Domains, and the operator can set a certificate for a host with `config/tls/<host>.crt` and `<host>.key`, which wins over the portal. The edge picks up a change within seconds without a restart and returns a host to its own certificate a day before an uploaded one expires.
- The network owner can now install the network's own TLS certificate for its domains in Settings → Domains instead of the automatically issued one. The portal checks the certificate, its chain and private key before anything changes, shows which domains it will cover and asks to confirm a replacement, a soon expiry or a private certificate authority. The edge serves the certificate within seconds, a day before it expires the domains return to the automatic certificate, and the owner is warned 30 and 7 days ahead. The private key is stored encrypted and is never shown again.
- Issuing a certificate no longer means handling a private key: in Settings → Domains the network owner chooses the names and the key type, the portal generates the key and a certificate signing request (CSR) to send to any certificate authority, and the issued certificate is uploaded alone — the portal matches it to its request by the public key, and the key never leaves the server. «Reissue» on a certificate prepares a request with the same names and key type, a request that gets no certificate within 30 days destroys its key, and every page of the portal shows the owner a banner when a certificate expires within two weeks.
- New edge mode `ATLAS_EDGE_MODE=manual` for installations that must use only their own certificates: the edge never requests a certificate from any authority, every portal, tracking and postback domain is served with the certificate installed for it in Settings → Domains (or by the operator in `config/tls/`), and a certificate is served until the moment it expires. A private certificate authority is accepted on any domain after confirmation; a domain without a certificate does not open over HTTPS, and the portal says so on every page. The first-run wizard issues the certificate signing request for the portal domain itself, so the private key never travels over plain HTTP, and `atlas-setup-code requests` prints the public key fingerprints of open requests to compare with the wizard without replacing the setup code.

## 1.2.3 — 2026-11-10

Changes since 1.2.2.

### Features

- The License section now has an Updates block: it shows the installed version, the latest released version with its publication date and when this was last checked, and, when a newer version exists, links to its changelog and upgrade notes and gives the server administrator a ready `atlas-update-check -download` command. The portal asks Atlas only when the network owner clicks "Check now" (at most once every 10 minutes); it never checks on its own and never installs anything. `atlas-update-check` now also finds a license installed from the portal, so the command works without copying the license into the environment.

## 1.2.2 — 2026-11-04

Changes since 1.2.1.

### Features

- An offer can now allow partner deep links: a partner adds `url=<page address>` to their short link and the visitor lands on that advertiser page instead of the offer landing, as long as the page is on one of the domains the offer allows. The offer's tracking parameters such as the click ID are carried into the page address, an address that does not fit never refuses the click and is explained in the click log, and reports gain a "Deep link page" breakdown; partners get a page field next to their link in the offer card and a `deep_link` field in the batch tracking-links API.

## 1.2.1 — 2026-10-31

Changes since 1.2.0.

### Security

- The portal and the gateway are built with Go 1.27.3 and `golang.org/x/net` v0.60.0, which close published vulnerabilities in the HTTP/1 and HTTP/2 stack, TLS, certificate verification, MIME header parsing and `html/template`.

## 1.2.0 — 2026-10-27

Changes since 1.1.8.

### Features

- A network can now review its advertisers' offers. In Settings → Advertisers the network owner chooses whether the network approves an offer's first launch only, or also risky changes of a launched offer (target address, landings, payouts and rates, commission program, a weaker postback mode). An advertiser's request waits in the "Awaiting review" queue; an approval applies it exactly as submitted, a rejection returns it with a reason. A trusted advertiser can be marked "No review". Review is off by default, so existing networks keep working as before.

## 1.1.8 — 2026-10-19

Changes since 1.1.7.

### Features

- The setup wizard and Settings → Domains now explain why a certificate is still missing — for example, that port 80 is closed, that the DNS record points elsewhere, or that the certificate authority is rate-limiting the name — instead of only waiting. The reasons come from a status file written by the bundled edge on a new `edge-status` volume; without it the portal works as before and shows no reasons.
- While no portal domain is declared, the edge in `direct` mode also serves HTTPS on the server's public address, with a short-lived Let's Encrypt certificate for the address itself; if that certificate cannot be issued, it falls back to a certificate of its own authority, which the browser warns about. A setup finished without domains keeps the portal on HTTPS at that address, plain HTTP there redirects to it, and once a portal domain is declared the address redirects to the domain instead.
- The one-line installer now waits up to two minutes for the HTTPS certificate on the server's public address and, once it is issued, saves and prints the first-run wizard link as `https://<server address>/setup#code=…`; `atlas-setup-code` does the same. When the certificate is not issued in time, the link stays on plain HTTP and the installer says why that usually happens.
- Until a portal domain is declared, links in emails sent by the portal (invitations, password resets, payout documents) point to the server's public address instead of being left empty. Without domains, "Data for the manager" no longer offers to request a license, which is issued for the domains: it explains that the domains come first and, in Settings → License, leads to Settings → Domains.
- The network owner can now declare and change the installation's domains in Settings → Domains, including for the first time after finishing setup without them. Every new name is checked to lead to this server before it is saved, certificates for new names are issued automatically, and the screen warns beforehand when a change removes an address that placed links may use or no longer matches the license.
- The first-run wizard can now be finished without domains: "I'll add domains later" takes the owner step to HTTPS on the server's public address, where the owner account is created. The wizard says beforehand whether that address has a public certificate or a certificate of the server's own authority that the browser will warn about, and the license step explains that a license is issued for the domains, which are added after signing in.

## 1.1.7 — 2026-10-19

Changes since 1.1.6.

### Features

- An installation without a confirmed license no longer locks everyone out of the portal. You can sign in with any role and work with your data and settings, while a banner on every screen names the reason and gives the network owner an "Install license" button that opens Settings → License. Until a license is confirmed, traffic intake stays stopped, offer creation, closing payout periods, issuing, confirming, paying and sending payout documents are unavailable, and the public API answers `403 license_required`. Sending a payout document to a partner is now frozen in the same way as the other payout actions. The anonymous activation page is still available from the sign-in screen at `/license/activate` for an installation where nobody can sign in.

## 1.1.6 — 2026-10-19

Changes since 1.1.5.

### Fixes

- The one-line installer no longer stops silently after "Registering the setup code" when it is run as `curl … | sh`: it now always finishes, prints and saves the first-run wizard link and installs `atlas-setup-code`. It waits for a server that is still installing its own updates, retries dropped downloads and a slow first start, shows the state and recent log of a service that does not start, and running the same command again continues an existing installation instead of refusing it.

### Operations

- The minimum server is now 4 vCPU, 8 GB of memory and 100 GB of disk, and the one-line installer warns below those figures. For reference, such a server takes about 3,000 tracking requests per second at peak — roughly 259 million events a day; that is a ceiling, not a working level, so leave headroom. The README now also states the capacity of larger installs: an all-in-one VPS with 12 CPU takes up to 75,000 requests per second (about 6.48 billion events a day), and in a distributed install each edge node takes up to 100,000 (about 8.64 billion a day).

## 1.1.5 — 2026-10-16

Changes since 1.1.4.

### Features

- Network owners can register outbound webhook endpoints and receive signed events about conversions (created, status changed, reversed), partners' offer access (requested, granted, rejected, revoked) and network alerts. Every event is queued in the same transaction as the change it describes and delivered as an HMAC-SHA256 signed POST with retries for about a day; an endpoint that accepts nothing for 72 hours is switched off and reported in "Needs attention".

## 1.1.4 — 2026-10-15

Changes since 1.1.1.

### Features

- Dashboard charts were redesigned: the activity chart shows period totals with the change against the previous period, a dashed previous-period line, columns for the second metric and shaded weekends; KPI tiles get a trend line; gauges mark where progress should be now and state the status in words; breakdowns, the funnel, share rings and the hour-by-weekday map are easier to read.
- The portal can now check every live network domain against Google Web Risk, the lists browsers use to show a dangerous-site warning. The network owner enters their own Web Risk API key in Settings → Domain reputation and turns the check on. Domains are checked hourly, a flagged one every 15 minutes. A flagged domain shows its threat type in the Domains block, raises a critical item in «Needs attention» and is recorded in the activity log. Atlas never disables a domain on its own. The check is off by default; when enabled, the portal connects to `webrisk.googleapis.com:443`.
- The network owner can now receive «Needs attention» signals by email instead of only seeing them on the dashboard. In Settings → Alerts, choose staff recipients and the message language, then pick which signals to send. The signals are a flagged domain, conversions not reaching the ad account, campaigns without conversions, offers at their cap, a traffic or conversion-rate drop, undelivered postbacks, a missing exchange rate and the licence. Atlas sends an alert when a signal starts, a reminder once a day while it lasts, and a message when it clears. The history of sent alerts is shown in the block and in a dashboard widget. Alerts go through the network's own SMTP and are off by default.
- Analytics → Cohorts has a new Players mode: players are grouped by the calendar month of their first deposit or registration, with deposits, withdrawals, net deposits, bets, wins, bonuses, depositing players and the partner payout shown for each month from M0 to M12. Values can be cumulative and per player (lifetime value), split by up to two dimensions, and converted into the network currency. The data comes from the accrual ledger, so the mode works without event analytics. NGR and revenue-share commission are not shown per player: they exist only per period, offer and partner. The same matrix is available in the public API at `/api/v1/stats/player-cohort` and `/api/v1/me/stats/player-cohort`.
- Player qualification on a CPA goal can now combine several criteria, all of which must be met within the same window: the deposit sum, the wager sum, the wager as a multiple of the window's deposits, and the number of deposits. Bets arrive through the existing bet goal by postback or activity import. Accruals show progress on each criterion, and a rejection names the criteria that were not met. Existing offers keep working unchanged: their condition is the deposit sum alone.
- The System settings navigation is easier to scan: blocks are arranged in six groups, the column scrolls on its own so the last blocks are reachable on a laptop screen, and the open block is always scrolled into view, including the narrow-screen strip. Every block now shows its state the same way — a coloured dot and a lowercase label, with orange reserved for what needs your action — the Domains block gained a state, a missing licence is no longer labelled "revoked", and a cloud network sees its plan name instead of "not applicable".
- The System settings navigation is now compact: each block takes one line, its state is a dot next to the name with the wording in a tooltip, and only states that need your action are written out under the name. The whole list fits on a 1080-pixel screen without scrolling.

### Fixes

- Cloning an offer now copies each goal whole: the advertiser rate, the event qualification threshold and the player qualification condition with all its criteria. Previously only the model, payout, currency and hold period were copied, so a clone silently lost the network's revenue and the qualification its first deposits were paid on.

## 1.1.1 — 2026-10-09

Changes since 1.1.0.

### Fixes

- The tracking database migrator no longer stops after 30 seconds. A ClickHouse migration that changes a column type waits until the table has been rewritten, which takes minutes or hours on a large installation; the migrator used to give up midway, leave its migration lock behind and keep the new version from starting. It now runs until the migration finishes; `-timeout` still sets a limit when given explicitly.

## 1.1.0 — 2026-10-09

Changes since 1.0.12.

### Features

- Advertisers can now be connected through an integration profile: it tells Atlas how the advertiser's platform names its postback parameters, which event values mean which goal or refund, whether amounts come in cents and which currency a postback without one is in. The network keeps its own profiles, assigns one to an advertiser for all its offers or to a single offer, and gives the operator an address of the form `/postback/p/{code}`. "Check postback" shows how Atlas reads a sample address before launch. In the portal, profiles are kept under Advertisers → Integration profiles, chosen on the advertiser card, and the offer's Postback tab shows the address, the operator instructions and the check; the click ID parameter field is gone from that tab. Operators that send no postbacks can upload player activity of one offer as a CSV file (`event_date,external_id,goal,amount,currency` plus the optional `txid`, `clickid` and `promo_code`) — in the offer card under Postback, on the new Player activity tab of Data import, or through the API with the new `activity:import` scope. Each row is processed exactly like a postback: the first row of a player that carries a click ID or promo code binds the player to the partner, and the player's rows below are attributed by that binding. A file of up to 100,000 rows is checked at once and processed in the background, with its progress and result shown on screen and available in the API by job number; uploading the same file again creates nothing new. Network managers and the advertiser themselves, for their own offers, can upload as well as the network owner. The existing `/postback` address keeps working unchanged; an offer's custom click ID parameter name is carried over into a profile of its own.
- Networks can now bill their advertisers inside the portal. From the advertiser's card the network issues a statement for a period: approved CPA conversions at the advertiser's rate, their reversals, credits for conversions rejected after billing, and listing fees, one statement per currency. The network records payments as they arrive, including partial payments and corrections, and can void a statement that has no payments yet. The advertiser sees the statement in their own cabinet, checks the lines against their player and transaction IDs, confirms it or disputes a line with a comment; the network accepts or rejects each dispute. A new "Who owes what" screen shows, per advertiser and currency, what is not billed yet, what is billed and unpaid, and what is overdue, and a "needs attention" signal flags overdue statements. Statements and payments are also available through the public API. A new payout setting, "Pay publishers after the advertiser has paid", off by default, keeps approved CPA accruals out of payout documents until the advertiser has fully paid the statement they are in; publishers see why such an accrual is waiting.
- A postback can now carry the operator's verdict that a player is a bonus abuser: `status=player_fraud`, with `bonus_abuse`, `fraud` and `multiaccount` accepted as the same value in any letter case. Conversion events also carry a derived reference of the visitor's device fingerprint (`fp_ref`), computed the same privacy-preserving way as the address reference, so device-based anti-fraud rules can count players per device.

  When such a flag arrives, the player's per-conversion payouts on the offer are cancelled as the advertiser's own decision, with the new reason code `operator_fraud`: payouts not yet in a payout document are rejected, approved ones already in a document are clawed back, and the player's later conversions arrive rejected until a network user clears the flag. Period-based payouts (NGR, CPC/CPM, referral) are not touched. With anti-fraud enabled, the flag also opens an investigation of the partner, and the flag is cleared from that investigation.

  Anti-fraud rules gain two conversion signals, `fingerprint_player_count` and `fingerprint_publisher_count`: how many different players and partners came from one device within a window of up to 720 hours. They are known only for click-attributed conversions recorded after the upgrade, and a backtest replays them from stored observations.

  Three player-behaviour signals are added for rules evaluated on withdrawal and bonus events: `player_withdrawal_ratio` and `player_bonus_ratio` (withdrawals or bonuses to deposits within a window from the first deposit) and `first_withdrawal_after_deposit_seconds`. Deposits, withdrawals and bonuses are recognised by the standard goal keys `ftd`, `deposit`, `withdrawal` and `bonus`. When such a rule holds money in blocking mode, it also holds the player's not yet approved payouts on the offer, and the investigation is linked to them.

  Anti-fraud partner statistics now report confirmed losses: payouts cancelled by the advertiser's player flag appear as `amount_confirmed` (also in the overview) and as `operator_fraud`, which is no longer always unknown. Each partner also gets `player_quality`: how many of the players they brought made no second deposit within 7 and 30 days, withdrew soon after the first deposit (threshold `early_withdrawal_hours`, 24 by default) or were flagged by the advertiser.

  How much a flag is trusted is set per advertiser by the network: **Immediately** (the default, as above) or **After the network's review**. In review mode a flag cancels nothing: the player's payouts that are not approved yet are held with the reason code `operator_fraud_review`, new payouts of the player wait too, and a network user confirms the flag (which then works as above) or dismisses it (which approves what was held) from the held payout, with a comment. The advertiser card shows the network how many of its players with a first deposit it flagged over 90 days and how many partner payouts that cancelled. A partner sees the date and their manager's contact on a payout cancelled or held by a flag. In a CPA offer, `withdrawal` and `bonus` goals added as NGR components no longer require a revenue model, so the behaviour signals can read them.
- The integration profile catalog now ships with draft profiles for Cellxpert and Affilka (SOFTSWISS). A draft profile gives a ready postback address for registration, first deposit and deposit with the goal fixed in each address, and names the offer link parameter that carries the click ID. It contains only what the system's public data confirms: the amount and currency macros are marked to be checked with the operator rather than guessed. Draft profiles are labelled "not verified" wherever they are chosen, and an assigned draft profile shows a reminder to test the first postback before sending traffic.
- In a network with a network currency and exchange rates, a transaction amount in another currency is now converted at the rate of the event date: the qualification threshold, percentage payouts and the advertiser's percentage rate use the converted amount, the margin is computed in the payout currency, and the rate is kept with the accrual. An accrual with no rate fresh enough waits with the reason "No exchange rate" and is re-priced automatically once the rate is entered, unless someone has already decided it.
- In a network that converts currencies, NGR components that arrived in other currencies are converted into the program currency at the rate of their event day before the formula adds them up, and the rates are shown in the slice breakdown. A slice still missing a rate waits with the reason "No exchange rate" and is computed on the next run after the rate is entered. The amount measure of a volume ladder counts converted turnover the same way.
- Exchange rates need less manual upkeep. A currency can have its own rate shelf life — one day for bitcoin, say — while the others follow the network's general one; the rates screen shows the shelf life each rate is judged by. A "needs attention" signal now warns a day ahead that a currency's rate is about to go stale, before accruals start waiting for it. Atlas can also take the European Central Bank reference rates for about 30 currencies automatically: once enabled it fills in any date that has no rate yet, including the last 90 days, and a rate entered by hand for the same date always wins. In the Atlas cloud this is always on; in a self-hosted installation the network owner turns it on in the payout settings. Cryptocurrency rates are still entered by hand.
- In a network that converts currencies, the money report also returns a total in the network currency next to the per-currency breakdown, converted at the rate of each event day; rows that could not be converted are counted separately instead of being silently left out. The "Needs attention" widget shows how many accruals are waiting for an exchange rate.
- The public API gains `GET /api/v1/payouts/fx-rates` and `POST /api/v1/payouts/fx-rates`, so a network's accounting system can read and load exchange rates (scopes `payouts:read` and `payouts:write`; writes require an Idempotency-Key). Accruals expose the conversions applied in `rate_snapshot.fx`; conversions that describe the network's revenue are hidden from advertiser and publisher keys.
- New "Exchange rates" screen under Payouts and a "Currency conversion" block in the payout settings: the owner chooses the network currency and the rate shelf life, finance staff enter rates by hand or upload a CSV file, and out-of-date rates are highlighted. The accrual card and the NGR breakdown show the conversions applied, the Money tool shows a total in the network currency, and an offer goal's advertiser rate can be set in another currency.
- In a network that converts currencies, period slices (pay-per-click and impression totals, NGR revenue share, referral rewards, volume bonuses) of a partner with a payment profile in another currency are converted into the profile currency when the period is closed, at the rate of the period's last day, so the partner gets one payout document. The retroactive volume bonus now counts accruals already converted into the profile currency at their deal amount.
- In a network that converts currencies, a partner with a payment profile now receives per-conversion accruals in the profile's currency, converted at the rate of the event date, while the amount in the deal currency is kept with the accrual. The payout threshold is converted into the balance currency at the rate of the issue date. The advertiser rate of an offer goal, rate rule, tier or group rate may now be in a different currency from the payout.
- Money amounts are now stored with eight decimal places instead of six, and the currency list gains the major cryptocurrencies: USDC, BTC, ETH, LTC, BCH, DOGE, TRX, XRP, SOL, TON and BNB. A crypto deposit or payout is kept and shown without rounding away satoshis; fiat amounts look the same as before. A postback amount with more than eight decimals is rounded to eight on intake, and an amount with more than 18 integer digits is rejected as invalid. Money values in API responses and CSV exports now carry eight decimal places (for example `"12.50000000"` instead of `"12.500000"`); the value itself is unchanged.
- The network can choose its network currency and keep a manual table of exchange rates: the owner sets the currency and how many days old a rate may be, while staff with finance access enter rates one by one or upload a CSV file (`date,currency,rate`). Every correction is kept as a new version, and the network currency cannot change once the first rate is entered. Nothing is converted yet: until conversion is switched on in accruals, behaviour is unchanged.
- A CPA or hybrid goal can now require a player deposit baseline: the accrual is paid only once the player deposits at least a set amount within a window counted from the goal's event, either in one deposit or in total. The amount can differ per country in the rate matrix. Until then the accrual waits on hold with the reason "waiting for the player's deposits"; when the window ends without reaching the amount, it is rejected and the partner's postback reports the rejection. The partner sees how far the player has got and how many days are left, the earnings page names the part of the hold waiting for players, and the money report shows QFTD — accruals that passed the threshold. A goal uses either the event threshold or the baseline, not both. The `deposit` goal that counts towards the baseline is added as an NGR component that pays nothing itself, and because it counts towards the baseline the offer can go live without a revenue model; a component that does not count towards a baseline still needs one. When the partner is paid in another currency, an accrual waiting for the baseline is already converted into the currency of the partner's payment profile.

### Fixes

- Conversions attributed without a click — later deposits matched to a player by the player ID, conversions by promo code, and rows of the player activity import — now carry the offer's advertiser. They used to arrive without one, so they were missing from payouts split by advertiser, from the advertiser's own cabinet and from statistics broken down by advertiser, and an advertiser's partner could get a separate payout document for them. Conversions recorded before the update keep no advertiser.
- The network's month forecast (Analytics → Forecast and the "Month forecast" dashboard widget) now uses exchange rates. Revenue the advertiser sent in another currency counts as known once Atlas has converted it for the accrual, so a multi-currency network no longer loses its revenue and margin forecast. When a network currency is selected, the forecast opens on a combined view in that currency, with each day's amounts converted at that day's rate; accruals that have no rate for their day are left out and counted, so the combined figure never passes itself off as complete. The dashboard widget shows the same combined forecast.
- A rejected postback whose amount was not a number or did not fit the money column could stop the tracking service from recording postback history in analytics: every later postback trace stayed undelivered until the service was restarted, and the same record stopped it again. Such an amount is no longer written into the amount column of the postback history — the text the advertiser sent is still kept in the request parameters — and an amount the analytics store cannot accept is written as zero instead of blocking the batch.

## 1.0.12 — 2026-10-06

Changes since 1.0.11.

### Features

- Analytics has a new Forecast tab for the network owner and managers: how the current month will end for network revenue, partner payouts and margin, shown as a range at the pace of the last two weeks, with a breakdown by advertiser, offer or partner and a note on money still on hold. The dashboard gets a matching "Month forecast" widget.

### Fixes

- The "⋯" row actions menu on the Flows, Campaigns and Traffic sources lists opened as a thin clipped strip when the table had only a few rows; it now opens in full above the table and flips upwards near the bottom of the window.

## 1.0.11 — 2026-10-05

Changes since 1.0.10.

### Features

- `atlas-update-check` now gets only the current version number from Atlas and downloads the whole release from this GitHub repository (the `vX.Y.Z` tag archive) with `-download <new or empty directory>`, keeping it only if every file matches the Atlas release signature. Downloading needs outbound HTTPS to `github.com` and `codeload.github.com`.

## 1.0.10 — 2026-09-29

Changes since 1.0.9.

### Security

- The release signature now covers every file of the distribution — Dockerfiles, `docker-compose.yml`, edge configuration, scripts, Kubernetes manifests and the portal web application — not only the binaries. `atlas-update-check -verify` and the installer refuse a distribution with a changed, missing or unlisted file; your own files (`.env`, `env/*.env`, `license/`, `backups/`, `downloads/`, `tmp/`, keys and certificates) are not checked.

### Fixes

- A cloned campaign or offer is now named with a copy suffix in the portal's interface language instead of a fixed Russian suffix for campaigns and a fixed English one for offers.

## 1.0.9 — 2026-09-28

### Security

- License checks are stricter: a portal domain that does not match the license now stops the portal's application API, and the screen names the reason.
- The link check available on a fresh installation no longer accepts postbacks; run end-to-end conversion tests through a licensed tracking domain.
- The reputation-data endpoint is now built into Portal as `https://antifraud.getatlasbase.com` and can no longer be changed by configuration; `PORTAL_ANTIFRAUD_FEED_URL` is ignored and Portal logs a warning when it is set.
- Access checks now look at the person and the object, not only at the role, and the public API applies the same check as the portal. An advertiser can still see every partner working with their offers but can change only their own private partners; a shared network partner's profile, status, logins, team, invitations, logo and tracking links are no longer editable from the advertiser's cabinet. A payout statement is sent to the address on the partner's card, and only network staff can enter another recipient. A manager without finance access can no longer confirm or cancel payouts through the API, and a partner's team member who is not the main login can no longer change payment details there. Network-wide payout totals and revenue-share breakdowns are shown only to network staff. The advertiser's partner list and a shared partner's card no longer fail to open because of missing labels. Sign-in takes the same time for known and unknown addresses, the staff directory no longer searches by email, and server errors no longer include internal database messages.
- The tracking host now publishes the intake routes only — clicks, landing-page clicks, impressions, postbacks, the public refusal preview, `/health/*` and `/version` — and answers 404 to anything else. The tracking service's Prometheus metrics moved from the public port to a separate internal address (`METRICS_ADDR`, `:9108` by default), so traffic volumes, refusal rates and anti-fraud signals are no longer reachable from the internet. Readiness and startup answer from outside with a status only, with the reason in the service log, and the edge writes postback log lines without the query string that carries the receiver's token. The edge now sets the forwarding headers itself: a header from a client is replaced unless it comes from the proxy subnet you named.
- A service no longer starts with a secret left from the configuration example or with a weak encryption key. Any value carrying the `CHANGE_ME` marker — including a password inside a database URL — is refused, and the encryption keys `PORTAL_SECRET_KEY` and `ATLAS_CONFIG_SECRET_KEY` must now be exactly 32 random bytes in hex or base64 instead of a passphrase of any length. The initial owner password from `PORTAL_OWNER_PASSWORD` is checked against the password policy and has to be replaced at the first sign-in. `PORTAL_SESSION_SECRET` protected nothing and has been removed.
- Outbound requests to an address entered in the portal — postbacks, conversions returned to a traffic source, the receiver test event and the SMTP server — now go only to globally routable unicast addresses. Carrier-grade NAT (`100.64.0.0/10`, used by Tailscale, Kubernetes and some cloud metadata services), benchmark, documentation and reserved ranges, and NAT64/6to4/Teredo addresses embedding an internal IPv4 are refused as well. The receiver test event no longer shows the network error text and shows a response only from an allowed address; a return address written as an internal IP is refused when saved. An SMTP server on a port other than 25, 465, 587 or 2525 is reachable only inside a subnet the operator allowed.
- A postback no longer writes anything before its token is checked. A partner could previously bind any player to themselves, and take the player's lifetime revenue share, by sending a postback with no token; the player binding is now stored only after the token (and, in strict mode, the signature) is accepted. A postback that matches no click, player or promo code now answers `401` unless it carries a valid token, the same as a postback with a wrong token, so the response no longer reveals which click IDs, players or promo codes exist. Look up the reason in Analytics by the `X-Atlas-Request-Id` header. New and cloned offers are created in Observation mode with both a postback token and a signing key, shown once right after creation. The postback tab shows the share of correctly signed postbacks over the last 7 days and offers to switch to strict mode once all of them are signed.
- Releases are signed with a dedicated Atlas release key. `atlas-update-check -verify <dir>` checks an unpacked distribution without a license or network access, and the installer runs that check before installing anything.
- An offline license file is now checked the same way as the license itself; the reason a file is not accepted is written to the startup log.
- `ATLAS_LICENSE_FILE` now accepts only an offline license file; a license string placed there is treated like `ATLAS_LICENSE_TOKEN`. Installations that mount the offline license file they were issued are not affected.
- Distributions are signed with the Atlas release key `rel2`, fingerprint `51fe2e81bd1cd484`. `atlas-update-check -verify` and the installer print the fingerprint of the key that signed the distribution; compare it with the one published in the README and in the Atlas documentation.

### Features

- Portal and Gateway now trust the production signing key of Atlas reputation packages, so an installation with the reputation-data subscription can receive and verify them. Packages signed by any other key are still rejected.
- The offer's Landings tab now shows the results of landing A/B rotation: clicks, conversions, conversion rate with its confidence range, payout and network revenue per click for every variant, and a plain verdict on whether the leader is really better or more traffic is needed. Weights are saved as one set, every change of the traffic split starts a new experiment that can be compared on its own, and the tab warns that partner-specific landings do not apply while rotation is on.
- Anti-fraud conversion rules can now catch registration farms: the new signal "Conversions of the same goal from address" counts conversions of one goal from the same visitor address within a window (IPv4 whole, IPv6 per /64 subnet), and the new "Conversion goal" signal narrows a rule to a goal picked from your offers. The visitor address is never stored: the tracking gateway turns it into a derived value at click time, before EU anonymisation, and the portal stores only a value derived again with your network's key; deleting links by an address now also removes these observations.
- The license check now also reports the domain names on which the installation received traffic, with a request count per name. No click, conversion or visitor data is sent, and an isolated installation sends nothing.
- An installation without a confirmed license lets you paste the license on the portal screen shown before sign-in, with the installation's domains, ID and version ready to copy for your Atlas account manager. The Network Owner can replace, restore or remove the license in Settings → License, which also shows where the license comes from and whether traffic intake has confirmed it.
- The license can be installed from the portal: pasted on the activation screen of an installation that is not yet activated, and replaced, restored or removed by the Network Owner in Settings → License. It is stored in the file named by `ATLAS_LICENSE_TOKEN_FILE` and takes effect without a restart. `ATLAS_LICENSE_TOKEN` in the configuration still takes precedence, and the new optional `PORTAL_GATEWAY_INTERNAL_URL` tells the portal where to read the tracking gateway's state (default `http://gateway:9108`).
- Portal and Gateway accept the license from a file named by the new optional `ATLAS_LICENSE_TOKEN_FILE` variable; a new or replaced license takes effect without a restart. `ATLAS_LICENSE_TOKEN` still wins when both are set.
- The Docker Compose stack gains an `atlas-license` volume that holds the license installed from the portal, so an installation can be activated on the screen before sign-in and its license replaced, restored or removed in Settings → License, with no environment edit and no restart. A license set in `ATLAS_LICENSE_TOKEN` keeps working exactly as before and takes precedence over the volume.
- The first-run wizard now keeps the owner's answer to "Send certificate expiry notices to the owner's email" (checked by default), and the edge receives the owner's address for its certificate authority account once the owner exists. Installations configured through environment variables give the certificate authority no address.
- An installation set up in the first-run wizard no longer needs `PORTAL_APP_URL` or `PORTAL_TRACKING_DOMAIN`: links in emails lead to `https://<portal domain>` and partner links and postback addresses use the tracking and postback domains entered in the wizard. Values already set in the env files still win.
- An installation in setup mode now serves the first-run wizard API: the network name and time zone, the domains (each checked by fetching a one-time label through the domain itself), the certificate status and, over HTTPS on the portal domain only, the creation of the first network owner, which closes the wizard for good and is recorded in the activity log. The portal can publish its domains to the gateway and the edge through an `installation.json` file (`ATLAS_INSTALLATION_FILE`); domains set in the configuration always win over the wizard, and existing installations need no changes.
- A new installation without users now opens the first-run wizard in the browser: enter the setup code, name the network, add the portal and tracking domains (with DNS records to copy and a live check of each domain and its certificate), create the network owner over HTTPS on the portal domain, then activate the license and set up email or skip those steps. Any page of such an installation leads to the wizard, and once the owner exists the wizard is closed for good.
- `PORTAL_OWNER_EMAIL` and `PORTAL_OWNER_PASSWORD` are now optional: set both to have the first Network Owner created at startup as before, or leave both unset and the portal starts in setup mode, waiting for the first-run wizard to create the owner. The new `atlas-setup-code` command issues the one-time setup code that opens the wizard; only a hash of the code is stored, and a new code replaces the previous one.
- The edge of the Docker Compose distribution is now Caddy instead of nginx. In the new default `direct` mode it listens on ports 80 and 443 and obtains and renews TLS certificates for the portal and tracking domains itself, serves the first-run wizard by IP until setup is complete and answers 404 to IP addresses and unknown names afterwards; the `proxy` mode keeps the previous behaviour behind your own TLS proxy or load balancer. Domains entered in the wizard reach the edge without a restart, and the published routes are unchanged.
- The one-line installer asks no questions: it prepares the server, starts Atlas and saves a link with a one-time setup code to `/root/atlas-setup.txt`, and the network, domains, owner account and license are entered in the browser, in the first-run wizard. The same command works as cloud-init user data; `sudo atlas-setup-code` issues a new code if the link is lost. The installer no longer prints an owner password.
- The dashboard now opens in the network's timezone, labelled "network time", and remembers another timezone you choose in this browser. The filter row shows live traffic for the last 15 minutes next to how much is usual at this time, the activity chart draws clicks and conversions as two panels sharing one time axis with the weekday and CR in its tooltip, and the first tab is named in your language. Customize mode keeps widgets showing their data: each widget has a ⋯ menu to configure, move or remove it, and its title, date range, width and height are set in a side panel, where the date range is offered only to widgets that use it. The stats API adds `baseline_clicks` and `baseline_conversions` to the live counter, and `/api/me` returns `network_timezone`.
- The dashboard's first screen for the network owner and managers now opens with the period's traffic and a new "Network money" row — network revenue, partner payouts, margin and margin percentage, with currencies never added together — followed by the activity chart, the "Needs attention" summary, offers and partners. The summary now also flags network traffic that fell below half or rose above three times its weekly norm, offers whose conversion rate halved, partners who stopped sending traffic after a steady week and open fraud investigations; self-hosted owners get a reminder a month before the license ends. Changes against the previous period are shown as percentages only when the previous period had enough data (otherwise the previous value is shown), in percentage points for rates, and coloured by whether the change is good or bad. Transaction amounts carry their currency, and the stats API adds `transaction_amount_by_currency`. Existing dashboards keep their layout; press Reset in Customize to get the new set. On phones the period becomes a drop-down and wide tables show that they scroll.

### Fixes

- Browser password managers now save a new password together with the sign-in email on the invitation, password reset and forced password change screens. The email field on the invitation screens is read-only instead of disabled, so the browser no longer stores the password under an empty user name.
- The Flow dimension in Analytics now shows flow names instead of raw numbers, and a report can be narrowed to a single flow — the Flows list links straight into it. Rule errors in the Flows editor are shown in the portal's language and name the section and row they belong to, instead of an English sentence. A new filter now defaults to sending traffic to the fallback chain rather than silently discarding it, activating a flow whose every offer is stopped is refused, and the Flows screen gained paging, a mode filter and the same layout as the rest of the portal.
- In isolated mode (`ATLAS_LICENSE_ISOLATED=true`) the installation no longer contacts Atlas for anti-fraud reputation packages or telemetry. Packages already downloaded keep working.
- The public API contract now lists the `antifraud` value of `status_source` (and of `source` in a conversion's status history) together with the anti-fraud reason codes of `status_reason_code`. The API already returned these values, so a client that validated the enums strictly could fail on a real response. The codes are returned only to the network's own staff; publisher and advertiser keys keep receiving the outcome without the reason.
- The click passport in Analytics now reads "Sent to the fallback URL" in Russian, Spanish and Portuguese instead of an untranslated "Fallback". The build's translation check now also covers the Russian dictionary, so an English string left in the Russian interface fails the build.
- A fresh installation with `PORTAL_OWNER_EMAIL` and `PORTAL_OWNER_PASSWORD` set starts again: creating that first owner no longer fails with a database constraint error that kept the portal from starting. The seeded password still has to be replaced at the first sign-in and does not expire before it.
- The tracking gateway now recognises clicks from 54 cloud and hosting networks (AWS, Google Cloud, Azure, Hetzner, OVH, DigitalOcean and others) as datacenter traffic: such a click is marked as a bot, is not counted as unique, does not use caps or the traffic quota and is not paid per click. The list shipped before held only a test entry, so the datacenter signal never fired. Networks through which real people browse, such as iCloud Private Relay and Cloudflare WARP, are not on the list. Expect fewer unique and paid clicks from offers that received server traffic.
- `atlas-update-check`, the installer's signature check and the `-dry-run` help of `atlas-rotate-secrets` now speak English, like the rest of the operator tooling, and `atlas-update-check -help` prints its usage. The description of the anti-fraud blocked-clicks metric and one portal log message were translated as well.

### Operations

- The portal, the gateway and the edge are built with Go 1.27.1 and Node.js 24.21 LTS, with all Go and frontend dependencies updated to their latest releases; the bundled PostgreSQL, Redis and ClickHouse images move to their latest patch releases (18.6, 8.8.3, 26.6.8) and the edge to Caddy 2.11.
