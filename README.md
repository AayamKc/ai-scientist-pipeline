# AI Scientist Pipeline — Bug Pattern Discovery

A React app that uses Claude AI to generate and test hypotheses about bug patterns in open-source Python repositories.

## Setup

### Prerequisites
- [Node.js](https://nodejs.org/) v18 or higher
- An [Anthropic API key](https://console.anthropic.com/)

### Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Add your API key:**
   ```bash
   cp .env.example .env
   ```
   Then open `.env` and replace `sk-ant-your-key-here` with your actual Anthropic API key.

3. **Start the dev server:**
   ```bash
   npm run dev
   ```

4. Open [http://localhost:5173](http://localhost:5173) in your browser.

## Usage

Click **▶ Run Pipeline** to start the AI Scientist pipeline. It will:

1. **Fetch Commits** — Generate a synthetic dataset of ~345 commits across 3 Python repos
2. **Generate Hypotheses** — Ask Claude to generate 4 testable hypotheses from the data
3. **Run Experiments** — Execute statistical tests (chi-square, t-test, proportion tests)
4. **Evaluate Results** — Ask Claude to synthesize findings and flag ethical considerations

## Getting an API Key

1. Go to [https://console.anthropic.com/](https://console.anthropic.com/)
2. Sign in or create an account
3. Navigate to **API Keys** and create a new key
4. Paste it into your `.env` file

## Build for Production

```bash
npm run build
```

Output will be in the `dist/` folder.
