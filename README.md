<p align="center"><img src="assets/readme/hero.png" width="100%" alt="Thenwise Hub: the reading room for your team's memory. A laptop screenshot of the cabinet, with project drawers and the newest cards, and a phone screenshot of one card, stamped decided, mounted with photo corners on ruled index-card paper."></p>

<p align="center">
  <a href="https://github.com/dheerajponnaganti/thenwise-hub/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/dheerajponnaganti/thenwise-hub?label=version&color=1E1C19"></a>
  <a href="https://github.com/dheerajponnaganti/thenwise-hub/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/dheerajponnaganti/thenwise-hub/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <img alt="Needs thenwise 0.1.12 or later; 0.2.0 for tools and stops" src="https://img.shields.io/badge/thenwise-%E2%89%A5%200.1.12-23466B">
  <img alt="Works on phones" src="https://img.shields.io/badge/works%20on-phones-B8381F">
  <a href="LICENSE"><img alt="Licence MIT" src="https://img.shields.io/badge/licence-MIT-5F594F"></a>
  <br>
  <a href="https://github.com/dheerajponnaganti/thenwise/discussions"><img alt="Questions welcome" src="https://img.shields.io/badge/questions-discussions-5F594F"></a>
  <a href="CONTRIBUTING.md"><img alt="Pull requests welcome" src="https://img.shields.io/badge/PRs-welcome-1E1C19"></a>
</p>

<h3 align="center">Your team's decisions, dead ends, findings and shared chats, filed like a library.<br>Open it in any browser. Nothing else to host.</h3>

<br>

**Thenwise Hub is the web console for Thenwise Teams.** It shows everything your team shares, notes and project chats, as a card catalog in any browser, on a laptop or a phone. Run it in three lines:

```sh
npm ci && npm run build
thenwise team serve --dir ./team-data --console ./dist
thenwise team invite alice --dir ./team-data   # prints the first member's token
```

[Thenwise](https://github.com/dheerajponnaganti/thenwise) gives Claude Code, Copilot CLI, Codex, Antigravity and Cursor one memory, and Thenwise Teams lets a team share the parts that matter, whichever tool each person uses. The Hub is where people read it.

Every shared note becomes an index card with a call number, a date stamp and its full circulation history. Every shared chat becomes a bound volume you read leaf by leaf. Each project is a drawer. Search runs across the whole cabinet. Admins sit at the librarian's desk, approve new cards, and keep the shelves tidy.

## A walk through the reading room

<p align="center"><img src="assets/readme/tour.png" width="100%" alt="Three mounted screenshots. Number 1: a card with its stamps, sources and circulation history. Number 2: search for cache, with filters for kind, project, owner and date, and the match highlighted. Number 3: the pending queue, with one card waiting for Approve or Refuse."></p>

- **The cabinet.** Every project is a drawer, pinned cards wait under Start here, and the newest cards sit on top. Latest volumes shows the newest shared chats, each with the tool it was written in.
- **Cards with a past.** Stamp a card decided, abandoned, retired or superseded. Footnoted sources point back to the commit or the chat. Any old revision opens in place, and an editor can bring it back.
- **Search the whole catalog.** Full text across every card, with each match highlighted and filters for kind, project, owner and date. Superseded cards step aside until you ask for them.
- **A drawer per project.** Each one has its cards, a timeline, and the chats teammates shared.
- **Shared chats, shelved as volumes.** Open one and read every turn as a leaf, dead ends stamped in their own words. A chat the tool cut off at a usage limit is stamped STOPPED, so half-done work shows. A question an agent left for the next one is an OPEN QUESTION slip until a later turn answers it. Search reaches into every volume.
- **Your shares, in your hands.** My shares lists what you share. Pause a project, take a volume back, or unshare it all in one stamp.
- **No silent overwrites.** When two people edit the same card, the Hub shows both versions and lets you keep theirs or take yours.
- **The librarian's desk.** Turn on the review queue and a new share reaches nobody until an admin approves it. Invite people with a link, set roles, rotate a token, read the activity log, keep a sharing ledger of every shared project, set how long chats are kept, and export everything as a zip.

## Volumes and leaves

<p align="center"><img src="assets/readme/stacks.png" width="100%" alt="The stacks: the checkout drawer's Chats tab with three volumes from kofi, theo and maya; a volume open as leaves, with a turn stamped ABANDONED; the same volume on a phone."></p>

A shared chat is a bound volume on its project's shelf. Open the project drawer and read the Chats tab: the owner's slip, the date and the first prompt on the spine. Open a volume and it turns into leaves, one card per turn, with dead ends stamped ABANDONED and the files and commits it touched as footnotes. Everyone can read a volume. Nobody can edit one.

## By day and after dark

<p align="center"><img src="assets/readme/day-night.png" width="100%" alt="The same card twice. By day, the reading room: paper, ink and one red. After dark, the night archive. The Hub follows the system theme, or you pick one."></p>

The reading room by day, the night archive after dark. The Hub follows your system, or you choose. Every screen works on a phone, from a card to the review queue.

## Where it fits

<p align="center"><img src="assets/readme/fit.png" width="100%" alt="Three laptops, one running Claude Code, one Copilot CLI and one Codex, each with Thenwise, share and sync with one team server. The same server serves the Hub on the same origin to any browser, on a laptop or a phone. Chats stay home unless you share a project."></p>

The Hub is a static site. The Thenwise team server serves it beside the API on the same origin, so there is one process to run and nothing else to host. Chats stay home unless you share a project. Raw transcripts never travel. The Hub shows the notes people chose to share and the chats of the projects they share.

## Run it

Build the Hub, then let the team server serve it:

```sh
npm ci
npm run build
thenwise team serve --dir ./team-data --console ./dist
thenwise team invite alice --dir ./team-data   # prints a token for the first member, the owner
```

Open `http://127.0.0.1:<port>` and paste the token, or open an invite link. Admins make invite links on the Members screen.

Any static host works too: build with the server's address, `VITE_THENWISE_API=https://api.example.com npm run build`, and list the Hub's origin on the server with `--allow-origin` (thenwise 0.1.23 or later). For a server on the internet, the [Docker kit in thenwise](https://github.com/dheerajponnaganti/thenwise/tree/main/docker) runs the server, the Hub and Caddy with automatic certificates.

## Develop

```sh
npm run dev          # Vite on :5173, proxies /v1 to a server on :4170
npm test             # unit tests (Vitest)
npm run e2e          # builds, starts a real thenwise server, runs Playwright
npm run gen:types    # regenerates src/api/types.ts from api/openapi.json
```

`api/openapi.json` is a copy of the spec from thenwise (Teams API 1.1). `npm run build` fails when `src/api/types.ts` no longer matches it.

The end-to-end tests need a clone of [thenwise](https://github.com/dheerajponnaganti/thenwise). Set `THENWISE_SRC` to its folder. Install the browser once with `npx playwright install chromium`.

`/catalog` shows every component in both themes.

## Compatibility

Thenwise Hub 0.x needs `thenwise >= 0.1.12` (Teams API v1). The chat screens need `thenwise >= 0.1.17` (Teams API 1.1) and stay away on an older server. A Hub on another host needs `thenwise >= 0.1.23`. Members and Settings follow the role rules of `thenwise >= 0.3.2`: only the owner acts on admins and changes team settings. The Hub has its own version numbers.

## Join the reading room

The Hub gets better with every reader who says what they need. Pick your way in.

- **Ask a question** in [Thenwise Discussions](https://github.com/dheerajponnaganti/thenwise/discussions), one place for Thenwise, Teams and the Hub.
- **Report a bug** with the [bug form](https://github.com/dheerajponnaganti/thenwise-hub/issues/new?template=bug.yml). A screenshot and the device help most.
- **Suggest an idea** with the [idea form](https://github.com/dheerajponnaganti/thenwise-hub/issues/new?template=idea.yml).
- **Open it on your phone** and tell us where a screen stumbles.
- **Send a pull request.** [CONTRIBUTING.md](CONTRIBUTING.md) has the setup, the tests and the house rules.
- **Star the repo**, so the next team finds it.

Found a security problem? Report it privately, as [SECURITY.md](SECURITY.md) describes.

## Licence

MIT. The fonts (Newsreader, Source Sans 3, Courier Prime) are under the SIL Open Font Licence. The licence files are in `src/fonts/`.

---

<p align="center"><b>Thenwise Hub</b>: the reading room for your team's memory.</p>
