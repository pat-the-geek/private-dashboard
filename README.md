# A private dashboard

Your sites' audience, your App Store figures, your apps' versions and your Mastodon accounts,
on one page made for a phone — **served on your own private network, never on the internet**.

Nothing is hard-coded: everything comes from `config.json`. Every section is optional, and a
missing one simply removes its part of the page.

> **In a hurry?** One file does all of it:
> ```bash
> python3 scripts/faire-installeur.py          # builds the installer
> python3 installeur-tableau-de-bord.py        # shows what it would do
> python3 installeur-tableau-de-bord.py --installer --vers ~/my-dashboard
> ```
> It writes the files, redraws the icon with your initials, produces the figures, starts the
> container, opens access to your private network and sets the morning task. Without
> `--installer` it only shows. `--sans-tache` leaves your crontab alone.
>
> ⛔ The installer is **not** committed: it is rebuilt from the sources, so there are never
> two copies of the page and the generator.

The rest of this file describes the same thing step by step, for anyone who wants to
understand it, or to install only part of it.

---

## What the page shows

One page, read from top to bottom. A section with nothing to say does not appear: a partial
configuration gives a shorter page, not a page full of holes.

### At a glance

The summary, in tiles. Each gives a figure, its seven-day trend and its distance from the
average — in green or red, so that a bad day is seen rather than read.

- **per site**: yesterday's human visitors, with the last seven days as a curve;
- **Installs**: first downloads on the last day Apple has published;
- **Last purchase**: how many days since you sold anything — past a week, the tile says so;
- **Revenue**: the total since the start, per currency;
- **Exits to the App Store**: clicks on your `/go/` links;
- **per downloaded file**: human downloads since it went online, and how many copies are in
  use, for an app you hand out from your own site.

Below them, **alerts**: a version that is ready but never submitted, an indexing robot that
crawls the site without ever opening the page you are watching, an address that answered an
error **to a human** — and, first of all, a line telling you the figures are more than a day
old. That one matters more than it looks: a dashboard rebuilt every morning shows yesterday's
numbers perfectly well when the task has failed, and says nothing. Offline, it shows the last
copy it kept. The age says which.

### Site audience

Per site: pages read, visitors over seven days, humans, robots and scanners since the start;
human visitors day by day as bars; the most-read pages; the devices; and **where they come
from** — direct, search, a social network, another site, a campaign, as the classifier names
them. The site's name is a link — it is usually the first thing you want to open.

Two addresses serving the same page (`/page` and `/page.html`, a directory and its
`index.html`) are counted **together**, under the spelling the log carries most often. A
**hand-off page** — the one an app opens to pass something over, named in `imports.chemin` —
is set aside from the ranking: it is not a read, and left in it crushed everything else.

### What answers wrong

Page addresses that answered **4xx or 5xx**, with the code, how many times, and how many of
those reached a human. Scanner probes are counted apart, in one number: a scanner asks for
anything, and per-address it would bury the rest.

The distinction is the whole point. An address only robots still ask for is a **leftover in
an index** — it leaves on its own once the engine has read the 410. One a **human** reaches is
a **dead link**, and the table says which page it was followed from.

⛔ Without this section the dashboard only ever saw `200`. Six addresses withdrawn from one of
our sites stayed weeks in a search engine's index, and we learned it by querying the engine:
the log had been watching them go by all along.

### Downloads

For an app you distribute from your own site, outside any store: no store report will ever
count it, and the server log is the only witness. Per declared file, the downloads **by a
human** and **in all**, since the file went online, then day by day.

- One address counts **once a day**: a resumed download, or one cut in ranges (`206`), writes
  several lines for a single file.
- A **`304` counts**. A CDN that keeps the file asks your server whether it changed, then serves
  it from its cache: the visitor still got it. Counting only the `200`s missed half of them.
- Indexing engines and robots are left out, and so are the addresses your classifier excludes
  (yours, at home): your own tests never count. « In all » keeps `curl` and the addresses not
  yet classified.

**Copies in use** (optional): if the app looks for an update by reading a file on your site,
name that file and the start of the user-agent the app sends. The dashboard then shows, day
by day, how many addresses the app read it from, and which versions over the last seven days.
It shows the **busiest day of the last seven, never a sum**: a temporary IPv6 address changes
every day, and the same computer would count seven times in a week. The page that displays
the version may read the same file — the user-agent prefix is what keeps visitors out.

### App icons

Wherever an app is named — the sales table, the installs table, the countries, the listings,
the version history — its **icon is shown beside the name**, at a size that fits where it sits
(18 px in a row, 20 in a sub-heading, 24 in a card title).

The generator fetches each icon **once** from Apple's public lookup, by the app identifier
already in your configuration, and keeps it under `icones/`. Nothing is asked of Apple when
the page is opened: a private dashboard should not tell a third party who reads it, and when.
Icons are re-fetched after 30 days.

- ⛔ **The extension is read from the bytes, not from the address.** Apple's `artworkUrl512`
  ends in `.png` and serves a **JPEG**. Served as `image/png` behind the `nosniff` header this
  dashboard sets, the browser refuses to draw it — and a missing image is not noticed.
- **The address carries a fingerprint** (`?v=…`). The service worker serves images
  **cache-first**, counting on an address that changes with the content; at a fixed address a
  re-fetched icon would stay the old one forever.
- ⭐ **In the installs table, on a phone, the icon replaces the name** and the header stands
  up again. A square 18 px icon names the column better than a name laid on its side, and
  without the height it cost — the header went from 121 px to 38. The other headers stay
  rotated: they have no image to replace them.
- **An app without an icon is not a failure**: the line keeps its name alone, as before. If
  Apple cannot be reached the dashboard is built all the same, and says which icon is missing.

### Agents & web tools

What an agent finds on your site: a web app it can drive, and the
[WebMCP](https://github.com/webmachinelearning/webmcp) tools a page declares.

**A WebMCP lives in the browser.** Its tools act on the page already loaded, so their calls
never reach your server. The log can therefore say only two things, and this section keeps
them apart — confusing them is how you end up reading a use where there was only a visit:

- **Times offered** — the module file was loaded, so the tools were put in front of someone.
  An ordinary visit does that, including a visitor who will never know the tools are there.
- **Tool calls** — a file that *only* a tool call asks for was fetched. There, a tool really
  served. Declare it under `appels`; leave it out when no such file exists.

**It is the gap between the two that informs, never either one alone.** Measured here on
24 December 2026: the directory offered its tools **238 times for 4 calls**. The second figure
alone would read as silence, the first alone as a success.

⚠️ **When calls cannot be seen at all, the card says so.** The web reader's sixteen tools read
the document already loaded: not one of their calls leaves a trace. Its `muet` sentence is
printed on the card, because showing only « 98 times offered » would be a lie by omission.

- **Tool calls are a floor.** A browser that kept the file in its cache calls without being
  counted.
- **The number of tools is counted in the module** (`source`), never written in the
  configuration: a figure written by hand goes stale at the first tool added, and nobody
  re-reads a number that looks right.
- Totals run **from the first day seen**, not over the window: these are counted in tens over
  months, and thirty days would read zero. The day-by-day bars stay inside the window.
- Robots, indexing engines and the addresses your classifier excludes — yours, at home — are
  left out of every figure. Without that last rule the section shows your own tests and
  nothing else: on the day it was written, 21 of the 25 calls in the log were a `curl` or a
  headless Chrome from the author's own connection.

### To the App Store

Clicks on your `/go/` links, **humans on one side, the total on the other**.

⚠️ Both figures are shown together on purpose. The raw total looks like interest when it is
made of robots following every redirect: read alone, it lies.

**From page to install** closes the chain, over the same days: pages read → human exits →
first downloads. ⚠️ It is *not* an attribution — App Store search brings most installs, and
the card says so. The exit is simply the only link between a page and a download that a site
owner can actually see.

### App Store

The day a version went on sale is **marked on the installs chart** (▲), read from the
`Version` column of the reports — no API needed. It answers the question the whole
measurement exists for: did that release sell anything? And it shows, at a glance, the
mistake of announcing three things on one day — three causes, no attribution possible.

**Where it installs** gives the countries of the first downloads, per app: that is what
decides which languages a listing deserves.

Since the start: installs, purchases, revenue per currency, then a table per app (installs,
re-downloads, updates, purchases). Then installs day by day over the chosen depth, the last
seven days in plain figures, and the devices your apps are installed on.

### Products · Version history

The state of each App Store Connect listing: the version on sale, the one in preparation and
its status, the TestFlight beta groups and their number of testers. Then the version history,
on sale and upcoming, with their dates.

### Mastodon · Indexing

Per account: followers, posts published, latest posts. And, per site and per crawler, the
number of hits over the period — with, if you have named one, the watched page and how many
times the crawler went there.

### On the phone

The ↻ button at the top right re-reads the figures; the page also does it by itself when you
come back to it. A **service worker** (`sw.js`) keeps the last copy: with the network gone —
a VPN dropped on the phone, which is how we found out — the page opens on the figures of the
last successful read instead of an error, and says how old they are. The page and the
stylesheet always come from the network first, so they can never arrive from two different
eras. With the optional recomputation service on the host (`127.0.0.1:8091`, relayed by
`nginx.conf` at `/recalculer`), ↻ redoes the figures first, then re-reads them. Added to the home screen, it opens full screen, with no address bar.

---

## Four parts, and a menu

Eleven sections in a row means ten seconds of thumb before reaching the figure you came for.
The page is therefore split, and the ☰ button picks a part:

| Part | What it holds |
|---|---|
| **Overview** | the glance tiles, and the machine's own health |
| **Audience** | visitors, what answers wrong, what people take away, indexing, Mastodon |
| **App Store** | exits, funnel, sales, products, version history |
| **Shares** | the sharing section, when its service is installed |

The menu offers **only the parts that have something to show**: a partial configuration gives
a shorter menu, never an empty screen. With a single part, the button disappears altogether.
The chosen part lands in the address (`#audience`), so a reload — or a shortcut on the home
screen — comes back to it.

### Back to top

A part can run several screens. The round button at the bottom right returns to the top — and
to the menu — in one tap. It is **always there**, not revealed by scrolling: a button that
appears only once you have scrolled is a button nobody knows exists.

It is drawn as glass: what passes underneath shows through, the rim catches the light, and a
shadow lifts it off the page. Where `backdrop-filter` is not supported, it falls back to a
plain surface rather than an unreadable transparent disc.

Changing part also returns to the top: going from a long part to a short one would otherwise
leave the screen in the middle of the second, and it would look empty.

### Top margin for a case

⚠️ **A folding phone's case covers the top of its outer screen**, and iOS does not tell pages
about it: the safe area does not cover this. The title and the first card slide underneath.
The menu therefore carries a **Top margin for a case** setting, 0 to 40 points.

Four points are enough with Apple's own case — the same value the companion app settled on.
It is **per device**, kept in that browser: the case belongs to that phone, not to a
configuration every screen shares. It stays at 0 everywhere else, and nothing moves.

## How the figures are counted

These rules matter more than the figures themselves: two sources that contradict each other
are worth nothing.

| | |
|---|---|
| **A visitor's address** | the **last** quoted field of the log line, never the first — behind a proxy, the first one is the proxy's |
| **A page view** | a 200 response on a page URL (`/`, `.html`, or no extension), outside `/api/`, `/data/` and `/go/`, from an address classed human |
| **A day** | midnight to midnight in the chosen time zone, not in UTC. The conversion follows daylight saving: a fixed offset would get the week the clocks change wrong |
| **Apps** | grouped by **Apple Identifier**, never by title — an app renamed along the way would be counted twice |
| **Installs** | first downloads only. Re-downloads and updates are counted separately |
| **In-app purchases** | attached to their app by the **SKU**, which the row carries in `Parent Identifier` — not by the identifier, which is the purchase's own |
| **Revenue** | summed **per currency**, never across currencies. `appstore.monnaie` puts the one you read every day first: ordered by the plain number, a weak currency leads — 1 759 CLP, worth a franc and a half, stood in large type in front of 17.58 CHF |
| **Versions** | all platforms together: Apple's reports do not tell them apart |
| **Something that answers wrong** | a 4xx or 5xx on a page URL. Scanners counted apart; a code from a robot and one from a human are never mixed |
| **Two spellings of one page** | counted together (`/p` and `/p.html`, a directory and its `index.html`), displayed under the spelling seen most often |
| **The App Store window** | `jours_appstore`, independent of the log window: the sales reports go back to the first day on sale, where a log gets rotated |

---

## 1. The configuration

```bash
cp tableau-de-bord/config.exemple.json tableau-de-bord/config.json
```

| Key | What it does |
|---|---|
| `titre`, `marque`, `accent` | the name shown, the two halves of the wordmark, the colour |
| `jours` | the depth of the charts (30 by default) |
| `jours_appstore` | **optional** — the depth of the App Store series alone. The reports are kept on disk and go back far further than any log: cutting them to the log's window threw away history already in hand |
| `fuseau` | **optional** — the time zone that cuts the days, in IANA form (`Europe/Paris`, `America/Montreal`). Absent, the machine's own |
| `sites[].journaux` | a file pattern, for example `~/sites/my-site/logs/access-*.log` |
| `sites[].classement` | **optional** — a script that writes a CSV `ip,type,provenance,user_agent` |
| `sites[].page_surveillee` | **optional** — a page you want to know whether indexing robots visit; the dashboard warns you when a crawler ignores it |
| `sites[].telechargements[]` | **optional** — files handed out from the site: `nom`, `chemin` (`/download/my-app.dmg`), and `mises_a_jour` with the `chemin` the app reads for updates and the `agent` prefix it sends (`MyApp/`) |
| `appstore.env` | a file carrying `ASC_VENTES_KEY_ID`, `ASC_VENTES_ISSUER_ID` and `ASC_VENDOR` |
| `appstore.rapports` | the directory holding Apple's daily reports (`ventes-YYYY-MM-DD.tsv`) |
| `appstore.apps[]` | `id` (Apple Identifier), `nom`, `sku` |
| `mastodon[]` | `compte` and `instance`; a local `fichier` if you already mirror one |
| `technique` | **optional** — what the machine says about itself: see below |

### The log format

The script expects the common nginx format, **with the real address as the last field**:

```
log_format … '$remote_addr - … [$time_local] "$request" $status … "$http_referer" "$http_user_agent" "$http_x_forwarded_for"';
```

⚠️ Behind a proxy (Cloudflare, a load balancer), `$remote_addr` is the proxy's. It is
`$http_x_forwarded_for`, last, that carries the visitor's address — and that is the one the
script reads. Without that field, all your visitors collapse into a single address.

### Humans or robots

With a `classement` script, the dashboard runs it and reads its verdict. The script is called
with one argument — the CSV to write — from its own project root, and must produce:

```
ip,type,provenance,user_agent
203.0.113.7,human,direct,Mozilla/5.0 …
198.51.100.9,robot,crawl,Googlebot/2.1 …
```

Only rows whose `type` is `human` count as visitors (`humain` is accepted as well, for
scripts written before this was in English).

Without such a script, a fallback classifier recognises a robot by what it says about itself
(`bot`, `crawl`, `spider`, `curl`…).

⚠️ **That fallback is coarse**: a robot disguised as a browser will pass for a reader, and so
will a rented server's address. For figures you can rely on, supply a real classifier.

### What the machine says about itself

A dashboard that only counts readers says nothing when the machine beneath it stops. The
optional `technique` section answers *is it still running*, rather than *how many*:

| Key | What it reads |
|---|---|
| `docker` | a Compose project directory → each container's state, uptime and **restart count** |
| `disques[]` | `nom` and `chemin` → space left, as a gauge |
| `fraicheur[]` | `nom`, `fichier`, `heures` → how old the file is against the age you allow |
| `sondes[]` | `nom`, `url` → one GET, its status code and how long it took |
| `maj_moteur` | `flux`, `app` → is the installed container engine the newest published? |

⭐ **`fraicheur` is the one that earns its place.** A scheduled task that fails in silence
leaves no trace anyone reads; it shows up here, because a file stops getting younger. Point
it at whatever your tasks write — a collected feed, a daily report, the sales reports. A
path may contain a wildcard, and the most recent match is taken.

A restart count that climbs is the other symptom nobody watches: the service answers, so
everything looks fine, while it dies and comes back several times an hour.

The engine's own uptime is read too, next to the machine's. An engine younger than the
machine restarted on its own — to install an update of its application, for instance — which
takes every container down and brings it back in seconds, saying nothing. You would otherwise
meet it later as a memory figure that halved overnight.

⭐ **`maj_moteur` is for a machine told not to update itself.** Turning off automatic updates
stops the restarts, and also stops anything telling you a version is out: a server quietly
falls months behind. Point `flux` at the update feed the engine's own updater reads and `app`
at the bundle holding the installed version, and the comparison is made once a day. It is the
only figure here that reaches the outside world — left out, no request is made and nothing is
claimed.

Anything wrong is repeated at the top of the page, under **At a glance** — buried at the
bottom, a dead container is not seen. A new engine version is placed **above** even those:
nothing else announces it.

### The App Store Connect key

A key with the **Sales** role is enough: it reads the sales reports, the versions and the beta
groups. It cannot read builds, nor create analytics reports.

⛔ The `.p8` never leaves the machine: it signs a one-hour token, nothing more. It is looked
for **next to** the environment file, named `AuthKey_<KEY_ID>.p8`.

`ventes-appstore.py` can also be run on its own, to download Apple's reports. It does not read
`config.json`: give it the same path through the `ASC_VENTES_ENV` variable, otherwise it will
look in `~/.appstore/ventes.env`.

---

## 2. Serving the page

An nginx that never leaves the machine:

```yaml
tableau:
  image: nginx:alpine
  ports:
    - "127.0.0.1:8090:80"        # ⛔ 127.0.0.1, never 0.0.0.0
  volumes:
    - ./tableau-de-bord:/usr/share/nginx/html:ro
    - ./tableau-de-bord/nginx.conf:/etc/nginx/conf.d/default.conf:ro
  restart: unless-stopped
```

⚠️ `nginx.conf` is mounted **as a single file**: the mount follows the inode. After editing
it, `docker compose up -d` is not enough — you need `--force-recreate --no-deps tableau`.

---

## 3. Opening it to your private network, and to it alone

With [Tailscale](https://tailscale.com):

```bash
tailscale serve --bg --https=443 http://127.0.0.1:8090
tailscale serve status        # must say “(tailnet only)”
```

⛔ **Never `tailscale funnel`**: it would publish these figures on the internet.

Three checks beat one promise:

```bash
dig +short your-machine.your-tailnet.ts.net @1.1.1.1   # must answer NOTHING
tailscale funnel status                                 # “tailnet only”
lsof -nP -iTCP -sTCP:LISTEN | grep 8090                 # 127.0.0.1 only
```

On iPhone: open the address in Safari, then **Share → Add to Home Screen**.

⚠️ `titre`, `marque` and `accent` dress the page on every load. **The home-screen icon is an
image**: the installer redraws it with your initials if Pillow is present
(`pip3 install pillow`), otherwise it keeps the shipped “AB · cd” — no setting changes it
afterwards. `icone.svg` shows how it is built.

---

## 4. Refreshing every morning

```bash
python3 scripts/tableau-de-bord.py
```

As a scheduled task, at whatever hour suits you. ⚠️ If you go through GitHub Actions, know
that its `cron` only understands UTC and ignores daylight saving: fire at **both** possible
hours and do the work only when the local hour is the right one.

`tableau-de-bord/donnees.json` **must not be committed**: it holds audience and sales figures.

---

## 5. Shares, if you hand documents out (optional)

A document you share expires. Reopening it — new identifier, new key, new link — is a
two-second job that nobody does if it means opening a terminal. The **Shares** section does
it in a click, and it appears only when the service behind it answers.

```json
"partages": {
  "documents": [
    { "id": "report", "nom": "Quarterly report",
      "fichier": "~/documents/report.md",
      "mode": "confidentiel", "expire": 30,
      "description": "One sentence for the preview card." }
  ]
}
```

- `fichier` is the source document **on the machine that runs the service** — not on your
  laptop. A relative path is read from the repository root, `~/…` from the home directory, and
  `$PARTAGES_SOURCES/…` from the uploads folder below. ⭐ Prefer the last form for a document
  on an external disk: the volume name is one machine's business, and this file is versioned.
- `mode` is `vitrine` (the page shows the code) or `confidentiel` (only the presentation
  link obtains one), `expire` a number of days.
- `description` is optional: left out, the first paragraph of the document is used.
- `type` is `markdown` or `fichier`. Left out, the extension decides. Both are opened the same
  way — through the QR code, by the companion app, which decrypts on the device. A file is
  **saved** rather than displayed, and its name travels inside the encrypted payload rather
  than on the public page.
- `langue` (`fr` or `en`) is the language the **page** opens in. ⭐ It is the language of the
  *document*, and it wins over whatever the reader last picked elsewhere on the site: an
  English frame around a French document serves nobody. The FR/EN buttons still work, and
  applying this default writes nothing — only a click is remembered.

**Open right now** lists what is live: title, identifier, mode, the day it was opened and the
day it closes. Shares opened before this list carried titles show their identifier alone.

**Copy link** puts the share's public address on the clipboard, so it can be sent without being
retyped. It needs `base` in the configuration — the public address of the site that serves the
shares — because that address cannot live in the page itself.

⚠️ For a **confidential** share, the public link shows the card and nothing else. What opens the
document is the presentation link, and it **cannot be rebuilt**: only the fingerprint of its
secret is kept, never the secret. Shown once when the share was opened; lost, the share has to
be closed and reopened. The list says so under each confidential entry.

Run the service on the host, and relay it like the recomputation one (both are already in
`nginx.conf`):

```
python3 scripts/partage-tableau-de-bord.py --port 8092
```

### Adding a document from the page

The section also takes a **Markdown file picked from the device you are reading on**: it is
written to the host — by default `~/Developer/partages-sources/`, created by the service when
it starts, set `PARTAGES_SOURCES` to move it — shared straight away, and kept in the list for next time. *Remove from list*
takes it out of the list; the file itself stays, because a misplaced click should not delete
something you uploaded by hand.

`PARTAGES_SOURCES` **can** point at an external disk — it is the one folder of the four worth
moving there, since a share expires and is removed while a source document stays. Keys and the
published folder are better left on the internal disk: a few hundred bytes for the first, and
the second is where the web server reads from.

⛔ **On macOS, read this before you try.** A background agent touching `/Volumes` triggers a
*Removable Volumes* consent request for the interpreter. With nobody at that machine's screen
to answer it, the call blocks **in the kernel**: the process lives, nothing listens on the
port, and the log stays empty — a silent outage, which is worse than an error. The same call
answers instantly from an SSH session, because the shell there already has full disk access, so
a quick test will not reveal it. To use an external disk, grant the interpreter itself access
in System Settings → Privacy & Security first, and weigh what that means: every script run
with that interpreter gains it, and the setting has been known to reset on an OS upgrade.

- ⛔ **A folder under `/Volumes` is not written blind.** If the service starts before the disk
  is mounted — the normal order at login — then creating the folder would make a *real*
  directory on the internal disk; the disk, arriving afterwards, mounts as `/Volumes/<name> 1`,
  and uploads land in the decoy with nothing to show it. The service therefore refuses to
  write until the volume is a genuine mount point, and says so with a 503.
- **A folder that does not answer within 3 seconds is given up on**, and the reason is logged
  and returned. The service starts, serves, and says what is missing.
- The registry keeps an uploaded document as `$PARTAGES_SOURCES/<name>`, so moving the folder
  later does not invalidate it.

- The content travels as **text in the JSON body**, not as multipart: a Markdown file is text,
  and a hand-written multipart parser would be the most fragile part of this service.
- ⛔ **The filename from the browser is never used as a filename.** It is a string chosen by
  whoever uploads — `../../.ssh/authorized_keys` is one. Only the extension is kept, after
  being checked, and the name is rebuilt from the title plus a random suffix.
- `.md`, `.markdown` or `.txt`, 2 MB at most. The relayed location raises nginx's own 1 MB
  cap, which would otherwise refuse a longer document before this service ever saw it.

⭐ **A share opened here is online at once**, without a deployment: the web server reads the
published folder live. The folder is not committed, and that is the point — an ephemeral
document has no business leaving its ciphertext in a repository's history for good.

⛔ **The presentation link is shown once and stored nowhere**: not in the page, not in the
browser, not in the service's log, which keeps only the identifier and the title. A secret
in a log file outlives the share it opens.

## What the dashboard cannot do

- **Install sources** (App Store search, browse, web referrer): they need the Analytics API,
  so a key with the **Admin** role and a report request filed in advance. They are not here.
- **Search terms** typed in the App Store: Apple only gives those to Apple Search Ads.
- **Build numbers**: out of reach of a Sales key.

---

## Licence

MIT — see `LICENSE`. Use it, change it, ship it; it comes with no warranty.
