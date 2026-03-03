# 🛡️ Security & Technical Specifications
This document outlines how Onipat operates, its technical architecture, and how we handle security vulnerabilities.

# ⚙️ How it Works (Core Mechanism)
Onipat operates entirely within the browser's sandbox. It uses the Chrome Extension Manifest V3 standards.
- Injection: When you trigger the scan, the extension uses chrome.scripting.executeScript to inject a lightweight `Scanner Function` into the DOM of your active tab.
- Extraction: The scanner identifies all <img> tags, background images in CSS, and picture sources. It extracts the absolute URLs (src).
- Proxy Fetching: To bypass CORS (Cross-Origin Resource Sharing) restrictions (which often block images from loading in the popup), Onipat sends a message to background.js. The background script fetches the image as a Blob and converts it to a Base64 DataURL to display in the popup.
- No Persistence: No image data is ever stored on any server. Everything happens in your RAM and is cleared when the popup is closed.

# 📊 Technical Specs
- Engine: Vanilla JavaScript (ES6+), HTML5, CSS3.
- Permissions:
> 1. activeTab: To read the current page's content.
> 2. scripting: To execute the scan.
> 3. downloads: To save images to your local machine.
> 4. Host Permissions: <all_urls> (Required to fetch images from various domains).
> 5. Architecture: Decoupled Popup-to-Background communication via chrome.runtime.sendMessage.

# ⚠️ Risks of Misuse
While Onipat is safe, using it incorrectly can lead to unintended results:
- Mass Downloading: Downloading hundreds of images at once may cause temporary browser lag or trigger "Rate Limiting" on certain websites.
- Copyright: Onipat is a tool for accessing images. Users are responsible for respecting the copyright and licenses of the images they download.

# 🐛 Reporting Vulnerabilities
We take security seriously. If you find a "leak" in the Onipat:
- **Do not** open a public Issue.
- Email your findings directly to: **nguyentrongphuc30012011@gmail.com**
- Include a Proof of Concept (PoC) so we can reproduce and fix it in the v3.9.x LTS branch.
For more info, please visit: [Security Policy](https://github.com/PhucPower300121/Onipat?tab=security-ov-file)