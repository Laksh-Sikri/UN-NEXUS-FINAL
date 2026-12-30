# UN NEXUS AI

This edition includes the prebuilt React site and a single FastAPI server. It keeps the v1.4 startup fix for Groq and adds the country SDG data service and expanded India vs World analysis.

## Try the new features

1. Choose **SDG Tracker → Country indicators** and select India and Goal 3. Each measure carries a source, unit and observation year. Expand **Reported values** to see the observations behind a chart. A trend compares the two latest available observations, which may be several years apart. Saved observations are labelled. Select **Refresh** after a slow request to pick up results that finished in the background.
2. Select **Analyse goal with AI** once. The charts appear immediately, and the dashboard Groq model receives a summary of this goal’s observations and peer benchmarks. You can switch the focus measure without another AI call. The explanation covers the whole goal. It includes a caution, a policy idea and a research question. The figures remain visible if the AI service is unavailable. Check the source values before using the interpretation.

   The tracker compares against China, the United States and Brazil, substituting India when one of these is selected. It uses up to three saved series with the same source, indicator code and unit. The signed bars show peer minus selected country. Percentages are compared in percentage points. The range plot and median include only matching reporting years. When no years match, the chart shows the dates and approximate gaps without a median. Missing peers are omitted. Historical comparisons use the two most recent available observations. These peer comparisons are separate from the illustrative score charts.

   This release includes 81 saved peer series from the UN SDG Global Database and World Bank. Expand **Saved peer values** to see dates. The selected country can use refreshed observations. The dashboard uses the existing DASHBOARD_GROQ_API_KEY. For a temporary error or malformed response the server can try up to three times per click, subject to quota. It stops on rejected credentials or a rate limit. Successful explanations are reused for the same data.
3. In **India vs World**, pick countries and an indicator, then choose **Analyse with AI**. The first plot shows each peer minus India. The second shows up to three other measures on separate scales. The purple dot marks India. The teal mark is the median of peers with data. The band runs from the lowest to highest peer value. Each country has equal weight. The median excludes India. Dates can vary. Percentage gaps are in percentage points.
4. The graphs use provider observations and calculated values. The AI adds interpretation on request. Observation coverage varies across countries. The saved datasets include all 28 tracked measures for India across 17 goals. Other countries may have fewer saved measures. Missing values stay empty.

The app checks the UN SDG Global Database and World Bank for country measures and caches responses. It can use previously saved observations if sources are slow or unavailable. Groq explanations are cached for 30 minutes. The dashboard shares its limits across AI features. A quota error can interrupt explanations while leaving the data available.

## Update for existing Windows users

Stop the old server with Ctrl+C and extract this copy into a new folder. Copy the existing backend/.env file into the new backend folder. Start the new START.cmd. Keep the original project in case you need to go back. Your existing Research Assistant settings can stay as they are.

## Enable AI on Overview, SDG Tracker and India vs World

Open your private `backend/.env` and fill in the dashboard fields. Edit existing lines if they are already present. Keep `GROQ_API_KEY` and `SEARCH_API_KEY` for Research Assistant.

```dotenv
DASHBOARD_GROQ_API_KEY=replace_with_your_dashboard_key
DASHBOARD_GROQ_MODEL=openai/gpt-oss-20b
```

Save and restart using **START.cmd**. In **Overview**, look for **Global Intelligence Briefing**. **Groq AI** means the selected topic has generated text. **Sources only** means no usable AI text was available for that topic. Check the article links for context. **Saved news** shows dated archive material if live news is unavailable. The news feed elsewhere on the page may update before a cached briefing expires.

The six topics cover global developments, high-priority alerts, SDG links, India, questions to follow up on and possible policy responses. The selection includes up to 14 stories. Priority labels come from the Situation Room classifier. Topics may have no eligible stories. AI suggestions are unofficial and may contain errors.

When Overview opens it requests `GET /api/overview/briefing`. If a dashboard Groq key is configured and there is news to analyse, the server sends headlines, short excerpts where available, dates and SDG labels to Groq, including for saved news. One request covers the six topics. Successful briefings are cached locally for 30 minutes and refreshed while Overview is open. Automatic requests count against your Groq quota. The dashboard shares its own configured call limits with the other dashboard AI features. No additional search key is needed. If you leave the dashboard Groq key blank, Overview shows original sources only.

## Check version 1.4

Use the tab opened by START.cmd. Look for **v1.4** above Global Situation Room and AI Global Research Assistant. If you see an older version, close older server windows and use the address printed by this launcher.

The website includes 30 saved UN News headlines with source links and a directory of 197 countries. It shows saved headlines while waiting for live news and if the events API fails or returns an empty list. Choose **Saved headlines** to keep the dated archive on screen. **View all 30 articles** clears filters and jumps to the list. The archive has 13 articles matched to 11 countries. A country can show zero matches while the global list has stories.

For research using Groq GPT-OSS, the app requests a structured report. If validation fails, it retries with a shorter report using the same evidence. If the second report also fails validation and usable evidence is available, **Retrieved sources only** shows linked passages that may include search snippets. Check the original pages for context. Live research still needs working provider credentials and available quota.

### Situation Room update

When the combined UN News and GDELT feed has no usable stories, the backend requests [UN Meetings Coverage and Press Releases](https://press.un.org/en/rss.xml) separately. These are labelled UN Press. BBC World and Al Jazeera also serve as backup feeds. If live services are unavailable, the app uses the last saved feed or a saved index of 30 [UN News](https://news.un.org/en/) headlines through 20 December 2026 with original links and publication dates. The interface marks that list as saved. It is a fixed archive. Refresh events checks live services again subject to their cooldowns. Some articles lack a precise location and appear only in the list.

### Troubleshooting the feeds

Click **Refresh events** in Situation Room. The app first tries the UN News global feed. If that link returns HTTP 404, 410 or no usable stories, it checks three official UN News topic feeds covering peace and security, humanitarian aid and health. These feeds cover a subset of UN News. They can also be unavailable. Articles keep their source links and publication dates. GDELT has a separate cooldown when rate-limited.

Open [feed status](http://127.0.0.1:8000/api/events/status) after requesting events. Use the port shown in your terminal. For UN News, activeFeeds shows all for the main feed or the names of the available topic feeds. cooldownRemainingSeconds is the local time left to wait before another attempt for a source. When it reaches zero, click Refresh events.

### Troubleshooting Groq

Open [research status](http://127.0.0.1:8000/api/research/status) on the new server to see the effective limits. On Groq, the defaults are four sources, two planned search queries, 5,000 characters of evidence and 1,600 output tokens for the final report. Existing environment settings win. To test these defaults, remove any custom overrides for those values from the new backend/.env file and restart. Keep your keys in the file.

On HTTP 429 the app avoids automatic repeat calls to Groq for that request. If Groq supplies a retry delay in seconds, the app displays it. A smaller request cannot restore an exhausted quota. The local API rate limit is separate from your provider limits. To test with minimal usage, select Quick answer and ask “Explain photosynthesis in one sentence.” If it works, use Research with sources for a question about an SDG, then check the cited links.

## Start on Windows

1. Use **Extract All**. Open the extracted **UN-NEXUS** folder. Keep its files together.
2. Install Python 3.10 or newer with pip if needed. Python 3.12 is a good choice. The first run needs internet to download the Python packages.
3. Double-click **START.cmd**. To bring over your existing API settings, select your two original project ZIPs together and drag them onto **START.cmd** instead. Use only your own trusted copies. You can also do this after your first run, with the server stopped.
4. Wait for the browser to open. Leave the command window running. The usual address is [http://127.0.0.1:8000](http://127.0.0.1:8000). If the port is busy, use the address printed in the window.
5. Open **Research Assistant** and type **hello** in Auto. Open **Settings** to check the providers. Press **Ctrl+C** in the command window to stop.

Node.js is only needed for editing and rebuilding the site. On macOS or Linux, run `python3 start.py` from this folder with pip and venv available.

## Connect live research

The launcher creates `backend/.env` from the example. On first launch it offers to import settings if it finds **UN-NEXUS-AI (4).zip** and/or **UN-NEXUS-AI folder (5).zip** beside the launcher or one folder above it. Enter **Y** for your own trusted archives. An earlier **backend.zip** is also supported. The importer reads selected fields from the archived backend configuration and preserves existing credentials.

For manual setup, open `backend/.env` in a text editor. Set `GROQ_API_KEY` to your Groq key and `SEARCH_API_KEY` to your Tavily key. Keep `AI_PROVIDER=groq` and `SEARCH_PROVIDER=tavily`. Restart after saving. For Anthropic, set `AI_PROVIDER=anthropic`, `ANTHROPIC_API_KEY` and an available `ANTHROPIC_MODEL`.

| Mode | How it answers |
| --- | --- |
| Auto | Answers greetings, selected definitions and capital lookups locally. Routes other simple questions to short AI answers when configured. Sends research questions through the evidence pipeline. |
| Quick answer | Uses a built-in reply when possible. Otherwise uses the configured AI model without web search or citations. |
| Research with sources | Uses AI and Tavily to plan searches, retrieve pages and build a cited report. Reports gaps if the evidence is insufficient. |

For a live test choose **Research with sources** and ask “What do UN reports say about progress on clean water access in India?” Settings checks which credentials are present. Only a successful provider request confirms that your keys, model access and quota work.

Dashboard AI is separate. Optional `LLM_PROVIDER` (gemini or openai), `LLM_API_KEY` and `LLM_MODEL` enable dashboard insights. `DASHBOARD_GROQ_API_KEY` and `DASHBOARD_GROQ_MODEL` configure the Overview briefing, SDG goal analysis, India vs World interpretation and the Groq fallback for other dashboard insights. `REST_COUNTRIES_API_KEY` enables background directory refresh. Data panels and rule-based labels work without these keys.

**Privacy** Keep the original archives, your local `backend/.env` and private caches out of shared copies and Git. Use the clean downloadable ZIP when sharing. The server listens on your own computer. Online features send requests to configured services and may use paid quota. Chat history is stored in this browser, server conversation context is in memory and dashboard AI results can be cached in SQLite.

## What is included

- **Overview** displays news, mapped events, server status and dated global trends.
- **Situation Room** displays country details, an interactive map, a regional view and articles from available UN News and GDELT feeds. Articles without a reliable location can appear without a pin. The site includes local country outlines. Online map tiles and feeds need a network connection.
- **Research Assistant** supports follow-ups, sources, evidence labels and a short-answer mode.
- **SDG Tracker** links country measures to relevant goals. Some measures are proxies. The separate **Sample score charts** view contains illustrative scores. Use the country measures for sourced values.
- **India vs World** compares two to five countries on up to 16 World Bank indicators. Check reporting years, which can differ between countries.
- **Settings** displays research configuration, indicator source links, retrieval dates and feed status.

The included directory covers 197 entries. World Bank indicator snapshots contain the latest available observations when downloaded and up to 12 global observations per series. Individual reporting years can be much earlier than retrieval dates. Missing observations remain missing.

## Maintenance from Windows Command Prompt

Run these commands from the folder containing START.cmd. Stop the server before changing settings or data.

| Command | Purpose |
| --- | --- |
| `START.cmd --check` | Check the local site and greeting, and report research configuration. |
| `START.cmd --import` | Look for the original ZIPs again. To replace a key, edit the local .env file directly. |
| `START.cmd --update-data` | Refresh the World Bank snapshot, preserving the previous series when a download fails. Run START.cmd again afterwards. |
| `START.cmd --no-browser` | Print the address and leave browser opening to you. |

If the terminal reports an installation error, check Python and internet access and run the launcher again. If the browser shows an older copy, stop the old server and use the newly printed address. If an external feed fails, check **Settings** and retry later. A local health check can pass while an external provider is unavailable.

For development, use [backend/README.md](backend/README.md) and [frontend/README.md](frontend/README.md). API documentation is available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) using the active port.


## Contributors

UN-NEXUS AI was collaboratively developed by a team of three developers, combining Artificial Intelligence, Full-Stack Development, and Global Data Analytics.

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/Laksh-Sikri">
        <img src="https://github.com/Laksh-Sikri.png" width="100"/>
        <br/>
        <b>Laksh Sikri</b>
      </a>
      <br/>
      <b>Co-Developer</b>
      <br/>
      Frontend Development
      <br/>
      AI Research Assistant
      <br/>
      India v/s World Ananlytics
      <br/>
      System Integration
    </td>
    <td align="center">
      <a href="https://github.com/Ananya171207">
        <img src="https://github.com/Ananya171207.png" width="100"/>
        <br/>
        <b>Ananya Kathpalia</b>
      </a>
      <br/>
      <b>Co-Developer</b>
      <br/>
      UI/UX Design
      <br/>
      Global Situation Room
      <br/>
      India vs World Analytics
      <br/>
      System Integration
    </td>
    <td align="center">
      <a href="https://github.com/vedantmaan07">
        <img src="https://github.com/vedantmaan07.png" width="100"/>
        <br/>
        <b>Vedant Maan</b>
      </a>
      <br/>
      <b>Co-Developer</b>
      <br/>
      SDG Tracker Development
      <br/>
      System Integration
    </td>
  </tr>
</table>

## Data and attribution

Sources include [World Bank Open Data](https://data.worldbank.org/), [REST Countries](https://restcountries.com/), [UN News](https://news.un.org/), [GDELT](https://www.gdeltproject.org/), [Natural Earth](https://www.naturalearthdata.com/) via world-atlas and [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). See Settings and the article or research links for individual sources. See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) for packaged frontend dependencies.
