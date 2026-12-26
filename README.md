<h1 align="center">Sahayak</h1>

<p align="center"><b>A help desk for farmers and cooperative members that answers in their own language, by text or voice.</b><br>
It looks up laws and government schemes, names its sources, works out crop insurance premiums, and files complaints that can be tracked.</p>

<p align="center"><a href="https://sahayak.rough-cell-383c.workers.dev/welcome"><b>Live site</b></a> · <a href="https://sahayak.rough-cell-383c.workers.dev/track?ref=GRV-DE000004">Track a sample complaint</a> · <a href="docs/architecture.md">Architecture</a></p>

<p align="center"><img src="docs/images/welcome.png" width="820" alt="Sahayak home page: Ask in your own language. Get an answer you can act on."></p>

| | |
|---|---|
| **Languages** | Answers in 23, screens in 11, reads aloud in 12 |
| **Answers** | Searched from a set of 8 documents first, with the source named |
| **Actions** | Files a complaint, tracks it, and calculates crop insurance premiums |
| **Tests** | 324 automated checks, run on every change |
| **Stack** | TypeScript, Next.js 15, React 19, Convex, Vercel AI SDK, Cloudflare Workers |

Built on [openchat](https://github.com/murabcd/openchat), an open-source chat app. [What I added](#what-i-built-and-what-came-from-openchat) is listed below.

## How it works

```mermaid
flowchart LR
    U["Question,<br/>typed or spoken"] --> M["Language model<br/>picks a tool"]
    M --> K["Search the documents"]
    M --> G["File a complaint"]
    M --> P["Calculate a crop premium"]
    M --> W["Search the web"]
    K --> A["Answer in the user's<br/>language, read aloud if asked"]
    G --> A
    P --> A
    W --> A
```

**How a document search works:**

1. Each document (a PDF, a web page or pasted text) is cut into pieces of about 1,200 characters that end on a sentence.
2. Each piece is turned into an embedding and stored in Convex.
3. A question is matched by meaning first. Weak matches, with a score below 0.3, are thrown away.
4. Keyword search fills the gap when meaning finds too little.
5. The model gets the best pieces with their titles, so it can name its source. If nothing fits, it says so.

## Filing and tracking a complaint

The assistant turns a conversation into a complaint and gives back a reference number. Anyone with the number can check its status without signing in, and officers answer from their own console.

<p align="center"><img src="docs/images/track-grievance.png" width="440" alt="Tracking page with a Hindi complaint about a crop loan, marked in review"></p>
<p align="center"><sub>A real screenshot of the live site, showing sample data and not a real person's complaint.</sub></p>

## What I built and what came from openchat

| I built | From openchat |
|---|---|
| Document search: reading files, cutting, embedding and two kinds of search | The chat screen and streaming replies |
| Complaint filing, public tracking and the officer console | Sign-in |
| Crop insurance premium calculator | The document editor |
| Voice input and reading aloud | The basic loop that lets the model call tools |
| Screens in 11 languages | Personal memory |
| Hold-to-talk kiosk for a Raspberry Pi | |
| Usage limits, safety checks on web links, and the tests | |

Some code to start with: [`convex/kb.ts`](convex/kb.ts) (search), [`lib/kb/chunk.ts`](lib/kb/chunk.ts) (cutting text), [`hardware/pi/`](hardware/pi) (kiosk).

## What isn't proven yet

- **Answer quality hasn't been measured.** The tests check the code, not how often an answer is right.
- **The document set is small:** 8 documents in 49 pieces.
- **The kiosk hasn't been tried on a real Raspberry Pi.** Its code and wiring guide are ready.
- **Dashboard numbers in the demo are sample data.**

## Run it

You need Node.js, a free [Convex](https://www.convex.dev) project and a CallMissed API key.

```bash
git clone https://github.com/prasadxa/sahayak.git
cd sahayak
npm install
cp .env.example .env.local            # then fill it in, see below
npx convex dev --once                 # creates the database
npx convex env set ADMIN_EMAILS you@example.com
npx convex env set CALLMISSED_API_KEY your_key
npm run seed:kb                       # loads the documents
npm run dev                           # http://localhost:3000
npm test
```

Sign up with the email you put in `ADMIN_EMAILS` to open the officer dashboard at `/admin`. Give people the `officer` or `kiosk` role at `/admin/users`.

<details>
<summary><b>Environment settings</b></summary>

Copy `.env.example` to `.env.local`. You need:

- `CONVEX_DEPLOYMENT` and `NEXT_PUBLIC_CONVEX_URL`: `npx convex dev` gives you these.
- `CALLMISSED_API_KEY`: a key with the `llm`, `stt`, `tts` and `search` permissions. **Set it twice:** in `.env.local` for Next.js, and with `npx convex env set` for Convex.
- `NEXT_PUBLIC_SITE_URL`: `http://localhost:3000` on your own computer.

Optional:

- `AUTH_GOOGLE_ID` and `AUTH_GOOGLE_SECRET`: Google sign-in. Email and password work without them.
- `REDIS_URL`: lets an interrupted reply carry on.
- `CALLMISSED_MODEL_*` and `CALLMISSED_TTS_VOICE`: change the models or the voice. `.env.example` lists them.

</details>

<details>
<summary><b>Demo data</b></summary>

```bash
npm run seed:demo                     # your development database
npm run seed:demo -- --prod           # production database
npm run seed:demo -- --clear          # removes the demo rows (add --prod for production)
```

This adds a demo citizen, sample complaints from the last 45 days across 6 districts of Maharashtra (Hindi, Marathi and English), and about 120 sample questions. You can run it again without creating duplicates.

Demo rows are easy to spot, and `--clear` removes only those: complaint numbers start with `GRV-DE`, and they work on `/track`.

Health check: `GET /api/health` returns 200 when everything is up, and 503 when Convex can't be reached.

</details>

<details>
<summary><b>Raspberry Pi kiosk</b></summary>

[`hardware/pi/README.md`](hardware/pi/README.md) has the parts list (about ₹12,000 to ₹15,000), the wiring (TALK button on GPIO17, light on GPIO27) and a setup script. The Pi opens the browser full screen on `/kiosk`, signed in with a `kiosk` account.

</details>

<details>
<summary><b>Smart India Hackathon 2026, problem statement 26088</b></summary>

| Asked for | Where it is |
|---|---|
| Chat in many languages | Language menu, 23 languages |
| Cooperative laws and by-laws | Document search (`data/kb/`, managed at `/knowledge`) |
| Ministry of Cooperation schemes | Document search and web search |
| Crop insurance (PMFBY) and farm support | Document search and the premium calculator |
| Financial literacy | Document search |
| Complaints | `/grievances`, public `/track`, officers at `/admin/grievances` |
| Voice for rural users | Voice input, reading aloud, hold-to-talk kiosk |
| Mobile and web | Works on both, and installs as an app |
| Hardware | Raspberry Pi 4 kiosk with a TALK button and receipt printer (`/kiosk`) |

The walkthrough for judges is in [`docs/sih-demo-script.md`](docs/sih-demo-script.md).

</details>

## Credits

- [openchat](https://github.com/murabcd/openchat) by murabcd: the chat app this is built on
- [CallMissed](https://callmissed.com): the API for language models, speech and web search

Built by [Prasad Dhanade](https://github.com/prasadxa) as a prototype for Smart India Hackathon 2026.
