🌐 Language: **English** | [中文](README.zh.md)

# GitHub Contribution Graph Simulator

> **Live Demo**: [https://kyshipit.github.io/gh-painter/](https://kyshipit.github.io/gh-painter/)

An educational, open-source web tool designed to study and visually simulate the GitHub contribution graph. 

## Disclaimer

- **This project is created for educational and research purposes only.**

- The primary goal of this tool is to help developers understand the underlying mechanics of how GitHub calculates and displays contribution heatmaps (e.g., how `AuthorDate`, `CommitDate`, timezones, and empty commits are processed). 

- **We do not encourage or endorse the use of this tool for fabricating a fake resume, misleading employers, or artificially inflating a developer's reputation.**

- By using this tool, you agree that you are solely responsible for its usage. We openly invite GitHub Security and Engineering teams to review this project and patch any underlying vulnerabilities in their contribution calculation logic if they deem it necessary.

## Why Fake Commits Fail

Many developers try to generate fake contribution graphs using simple scripts like `git commit --date="..."`. However, they usually fail to show up on the public graph for others. This tool addresses three main failure points:

1. **Empty Commits (`--allow-empty`):** GitHub's public API aggressively filters out commits with zero file diffs.
2. **Timezone Shift:** Specifying a date without a time (or defaulting to `00:00:00`) might shift the contribution block to the previous or next day due to UTC offset calculations.
3. **Dual Timestamps:** Git maintains both `AuthorDate` and `CommitDate`. If they are not synchronized, GitHub's public caching system might ignore the historical date.

## Features

- **Zero-Config Web App**: No installation required. Just visit the [Live Demo](https://kyshipit.github.io/gh-painter/) to use it directly in your browser.
- **Visual Interface:** A clickable 7x53 grid to easily paint and visualize your contribution graph.
- **Real Data Fetching:** Fetch your actual GitHub contribution graph by simply entering your username for a specific year. *(Note: This relies on the `corsproxy.io` CORS proxy, which requires a free API key).*
- **API Key Local Memory:** You only need to enter your `corsproxy.io` API key once. The browser will remember it in local storage for your next visit.
- **Right-Click to Clear:** Left-click to cycle commit intensity (0-4), and right-click to instantly clear a specific cell for quick edits.
- **Accurate Month Alignment:** Real-time rendering of month labels that perfectly align and center with the spanned weeks.
- **Smart Script Generation:** Generates highly optimized Bash scripts using native functions and `for` loops, keeping the output concise and readable.
- **Timezone Safe:** Hardcodes `T12:00:00` to the generated dates to safely bypass UTC boundary issues across different platforms.
- **Real Diffs:** Generates scripts that modify a dummy `activity.txt` file, ensuring the commits are counted as "real" contributions by GitHub's public API.
- **Auto Dark/Light Mode:** The user interface automatically adapts to your operating system's color scheme (GitHub Light/Dark themes).
- **One-Click Clear:** Easily reset the entire graph with the "Clear Graph" button to start fresh.

<div align="center">
  <img src="assets/preview-dark.png" width="48%" alt="Dark Mode" />
  <img src="assets/preview-light.png" width="48%" alt="Light Mode" />
</div>

## How to Use

**Option 1: Use Online (Recommended)**
1. **Quickest Way**: Open the [Live Demo](https://kyshipit.github.io/gh-painter/) directly, enter your API Key, and start using it.
2. Left-click to cycle commit intensity (0-4), and right-click to clear a cell.
3. Click the **"Generate Git Commit Commands"** button and copy the generated Bash script.

**Option 2: Run Locally**
If you want to download the source code and run it locally:
1. Clone this repository or download the source files (`index.html`, `style.css`, `app.js`).
2. Open `index.html` in any modern web browser (No local server or Node.js required).
3. Select the target year from the dropdown.
4. **Get an API Key**: Go to [corsproxy.io](https://corsproxy.io/), register for a free account, and copy your API Key.
5. **Fetch Real Data**: Enter your GitHub username and the API Key in the top input fields, then click **"Fetch Real Data"** to automatically load your real contributions. *(Alternatively, you can skip this and manually paint the grid).*
6. **Manual Adjustments**: **Left-click** on the grid to cycle commit intensity (0 to 4), or **right-click** to quickly clear a cell.
7. Click the **"Generate Git Commit Commands"** button.
8. Click **"Copy to Clipboard"** to copy the generated Bash script.
9. Create a new file named `script.sh` in your local Git repository, paste the copied code, and save it.
10. Run the script in your local Git terminal and push:

```bash
bash script.sh
git push origin main
```

## Contributing

Contributions, issues, and feature requests are welcome! If you find a bug or have an idea to improve the tool, feel free to open an Issue or submit a Pull Request.

## License

This project is [MIT](./LICENSE) licensed.