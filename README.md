# Sentinel - AI-Powered Digital Content Manipulation Detector

**Sentinel** is an advanced browser extension designed to detect manipulative digital content in real-time. By leveraging the power of AI (via the Groq API running Llama models, and fallback heuristics), Sentinel scans web pages and text to calculate an **EMS (Emotional Manipulation Score)**, identifying fear-mongering, false urgency, scrapegoating, and other manipulative tactics designed to bypass critical thinking.

## Features

- **Real-time Page Analysis**: Instantly scan open web pages to detect manipulation.
- **EMS (Emotional Manipulation Score) System**: Grades content across two axes: Emotional Intensity and Factual Integrity.
- **Emotion Detection & Explanation**: Highlights whether the text is inducing Fear, Anger, or Aspirational behavior.
- **Counter-Narrative Generation**: Re-frames the provocative content into a calm, factual version.
- **Highlighting Tactics**: Color-codes manipulative phrases right inside the DOM.

## Project Structure

This project is organized into modular folders to keep logic, styling, and structural files neat.

```text
Sentinel-main/
│
├── html/
│   ├── popup.html       # the UI shown when the extension icon is clicked
│   ├── dashboard.html   # standalone dashboard
│   └── sidebar.html     # sidebar UI (if supported)
│
├── css/
│   ├── styles.css       # global styling
│   ├── popup.css        # popup UI styling
│   ├── dashboard.css    # dashboard styling
│   └── sidebar.css      # sidebar styling
│
├── js/
│   ├── background.js    # service worker carrying out API calls and background logic
│   ├── content.js       # script injected into active web pages to interact with the DOM
│   ├── popup.js         # logic for popup UI interactions
│   ├── dashboard.js     # logic for dashboard UI interactions
│   ├── api.js           # API utility containing fallback detection mechanisms
│   └── config.js        # API Key configuration
│
├── icons/               # stores extension icons (ensure this folder contains icons of sizes 16x16, 48x48, 128x128)
│
├── manifest.json        # specifies all extension metadata, permissions, and bindings
└── README.md            # project documentation
```

## Setup & Installation

Since this is a lightweight frontend Chrome Extension with no dependencies (no `npm` or `node_modules` required), setup is fast and straight to the point:

1. **Obtain API Credentials**: Ensure you have obtained a valid Groq API key to take full advantage of Llama-powered AI assessments.
2. **Configure Your Key**:
   - Open `js/config.js` (or `config.js` depending on root path references).
   - Insert your API Key: `GROQ_API_KEY: "your_api_key_here"`.
3. **Load the Extension into Chrome**:
   - Open Google Chrome and go to `chrome://extensions/`.
   - Enable **Developer mode** via the toggle switch in the top right corner.
   - Click the **"Load unpacked"** button in the top left.
   - Select the `Sentinel-main` folder.
   - The extension should now appear in your browser toolbar!

## Usage

1. Navigate to any website containing textual content (e.g., news articles, opinion pieces).
2. Click the Sentinel extension icon in your Chrome toolbar.
3. Click "Analyze Page" to evaluate the content.
4. Review the generated **EMS score**, the exact **manipulative tactics** used, and view the boldified highlights mapped precisely over the website's text!

## Support & Privacy

- Sentinel operates almost entirely locally and accesses host permissions explicitly just to query the AI inference endpoint (`api.groq.com`). 
- User browsing history is not tracked or permanently stored.
# sentinel-v2
