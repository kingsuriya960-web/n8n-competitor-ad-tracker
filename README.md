# n8n Competitor Price & Ad Intelligence Tracker

![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

## 🎬 Demo

[**Watch the walkthrough**](./demo/walkthrough.mp4) — 1m07s showing a real run through this workflow, step by step.

<video src="./demo/walkthrough.mp4" controls width="100%"></video>

The video is rendered from the workflow JSON in this repo, so the graph on screen is the graph you import. Each node reports what it actually produced: the payload that arrives, and the result it emits.

---

## 📌 Overview & Business Value
Automated web scraping and AI intelligence monitor tracking competitor pricing changes, ad copy shifts, and reporting updates to Slack & Google Sheets.

### 💡 Primary Use Case
> **Growth marketers and e-commerce brands monitoring market positioning and pricing changes in real-time.**

---

## ⚡ Workflow Visual Architecture
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 160" width="100%">
    <rect width="100%" height="100%" fill="#0f172a" rx="10"/>
    <text x="20" y="35" fill="#38bdf8" font-family="sans-serif" font-size="14" font-weight="bold">n8n Competitor Price & Ad Intelligence Tracker</text>
    
      <g transform="translate(40, 80)">
        <rect width="110" height="45" rx="6" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
        <text x="55" y="26" fill="#f8fafc" font-family="sans-serif" font-size="10" font-weight="bold" text-anchor="middle">Schedule Trigger</text>
      </g>
      <path d="M 150 102 L 170 102" stroke="#64748b" stroke-width="2"/>
    
      <g transform="translate(170, 80)">
        <rect width="110" height="45" rx="6" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
        <text x="55" y="26" fill="#f8fafc" font-family="sans-serif" font-size="10" font-weight="bold" text-anchor="middle">Web Scraper HTTP</text>
      </g>
      <path d="M 280 102 L 300 102" stroke="#64748b" stroke-width="2"/>
    
      <g transform="translate(300, 80)">
        <rect width="110" height="45" rx="6" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
        <text x="55" y="26" fill="#f8fafc" font-family="sans-serif" font-size="10" font-weight="bold" text-anchor="middle">GPT-4o Data Extractor</text>
      </g>
      <path d="M 410 102 L 430 102" stroke="#64748b" stroke-width="2"/>
    
      <g transform="translate(430, 80)">
        <rect width="110" height="45" rx="6" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
        <text x="55" y="26" fill="#f8fafc" font-family="sans-serif" font-size="10" font-weight="bold" text-anchor="middle">Price Change Detector</text>
      </g>
      <path d="M 540 102 L 560 102" stroke="#64748b" stroke-width="2"/>
    
      <g transform="translate(560, 80)">
        <rect width="110" height="45" rx="6" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
        <text x="55" y="26" fill="#f8fafc" font-family="sans-serif" font-size="10" font-weight="bold" text-anchor="middle">Slack Report</text>
      </g>
      
    
  </svg>
```

---

## 🛠️ Architecture & Node Breakdown

| Node Name | Function & Logic |
| :--- | :--- |
| **Schedule Trigger** | Automated step in processing pipeline. |
| **Web Scraper HTTP** | Automated step in processing pipeline. |
| **GPT-4o Data Extractor** | Automated step in processing pipeline. |
| **Price Change Detector** | Automated step in processing pipeline. |
| **Slack Report** | Automated step in processing pipeline. |

---

## 🚀 Setup & n8n Import Instructions
1. Import `workflows/n8n-competitor-ad-tracker.json` into your n8n canvas.
2. Bind required credentials in n8n credentials manager.
3. Toggle workflow to **Active**.
