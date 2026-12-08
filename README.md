# B.I.C. — Built-In Companion

A JARVIS-style assistant you can run in your phone browser. It talks, listens, and answers with live internet data. It calls you "Sir" by default.

Files in this project:

- `index.html` — the whole app (look, voice, chat, live data)
- `manifest.json` — lets you install it to your home screen
- `sw.js` — makes the app open fast and work with a weak connection
- `icon.svg` — the app icon
- `README.md` — this guide

---

## 1. Put the files on GitHub

1. Sign in at https://github.com (create a free account if you need one).
2. Click the **+** at the top right, then **New repository**.
3. Name it `bic`. Set it to **Public**. Click **Create repository**.
4. Click **uploading an existing file**. Drag in `index.html`, `manifest.json`, `sw.js`, `icon.svg` and `README.md`.
5. Click **Commit changes**.

## 2. Turn on GitHub Pages

1. In your repository, click **Settings**.
2. In the left menu, click **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set **Branch** to `main` and the folder to `/ (root)`. Click **Save**.
5. Wait 1 to 2 minutes, then refresh the Pages page. It shows your live address:

   `https://YOUR-USERNAME.github.io/bic/`

Open that address in **Chrome on your Android phone**.

## 3. Install it on your phone

1. Open the address in Chrome.
2. Tap the **⋮** menu, then **Install app** (or **Add to Home screen**).
3. B.I.C. now opens like a normal app.

## 4. Get a free Tavily key (for real-time search)

Tavily gives live web search results. It has a free tier.

1. Go to https://tavily.com and sign up.
2. Open your dashboard and copy your API key. It starts with `tvly-`.
3. In B.I.C., tap **Settings**, paste the key into **Tavily key**, and tap **Save**.

The key is saved only in your phone's browser (localStorage). It is never added to the code.

Optional: add an **OpenAI key** the same way (https://platform.openai.com). It is a paid service. B.I.C. uses `gpt-4o-mini` to write clearer answers.

## 5. Use it

- Tap the big **🎤** button and speak. Tap it again to stop.
- Or type in the box and tap **Send**.
- Quick chips: **Hello**, **News**, **Weather Port Moresby**, **Bitcoin**, **Search**.
- Other commands: `what time is it`, `what's the date`, `tell me a joke`, `status`, `open youtube`, `open google`, `open maps`, `weather in Lae`.
- **Live Feed** tab: every live result with its time and source links.
- **Settings**: change what B.I.C. calls you, paste keys, turn voice replies on or off, turn on **hands-free listening** (it listens again after each answer).

Voice needs Chrome or Edge on a phone, opened over HTTPS (GitHub Pages is HTTPS). Inside Meta AI or any other in-app browser the mic is blocked. Typing still works there.

---

## WARNING: never push a real key to a public repo

- **Never** type a real key into `index.html` or any file in GitHub.
- Keep keys only in **Settings** inside the app.
- If you ever pasted a real key into a file on GitHub, do this straight away:
  1. Delete the key at tavily.com or platform.openai.com and make a new one.
  2. Remove the file or the line from the repository.
  3. Treat the old key as leaked. It is not safe anymore.

The code only has placeholders: `PASTE_YOUR_TAVILY_KEY_HERE` and `PASTE_YOUR_OPENAI_KEY_HERE`.

---

## Live data sources (all public, no login)

| Feature | Source |
|---|---|
| News | Hacker News front page (Algolia API) |
| Weather | Open-Meteo, default Port Moresby (-9.47, 147.15) |
| Bitcoin, Ethereum, Solana | CoinGecko public prices |
| Real-time search | Tavily (your key) |
| Chat answers | OpenAI gpt-4o-mini (your key, optional) |
| Fallback | Wikipedia summary, then DuckDuckGo instant answer |

B.I.C. only shows public live data. It does not use private accounts, hacked data, or paywall bypasses.

## Known limits

- Browsers may block direct calls to OpenAI. If that happens, B.I.C. falls back to Tavily's answer or Wikipedia. It tells you which source it used.
- CoinGecko's free service limits how often you can ask. Wait a minute if prices stop loading.
- The first time you install, some browsers want PNG icons (192 and 512 pixels). Open `icon.svg` in your browser, take a screenshot, or export it with a free tool such as https://realfavicongenerator.net, then add the PNG files to the repo and to `manifest.json`.
- Voice quality depends on the voices your phone has installed.

## Optional: make an Android APK

After your GitHub Pages address works, open https://www.pwabuilder.com, paste the address, and follow its steps to build an Android package. Keep the `index.html` file exactly as it is.
