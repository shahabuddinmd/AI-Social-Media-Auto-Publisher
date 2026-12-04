# 🚀 AI-Powered Social Media Auto-Publisher (n8n Workflow)

An end-to-end automated content creation and publishing system built with **n8n** and **Google Gemini AI**. This workflow takes a simple topic input, performs real-time web research, generates audience-engaging copy, creates a matching AI visual, and automatically publishes the post directly to Facebook without manual effort.

## ✨ Key Features
- **Automated Web Research:** Uses the Tavily Search API to gather up-to-date facts and context on any given topic.
- **Multi-Agent Architecture:** Separates copywriting and image-prompt generation into specialized AI agents for higher output quality.
- **Smart Copywriting:** Powered by Google Gemini to write structured, engaging social media captions.
- **Dynamic Visual Generation:** Automatically generates custom images tailored to match the post content.
- **Direct Social Publishing:** Merges text and binary image assets to publish native posts via the Meta Graph API.

## ⚙️ Workflow Pipeline
1. **Form Trigger:** Captures the target topic or keyword from the user.
2. **Research & Copy Agent:** Searches live web data via Tavily and drafts the post caption.
3. **Visual Prompt Agent:** Analyzes the caption to craft a detailed image generation prompt.
4. **Image Generator:** Creates the visual asset and outputs it as a binary file.
5. **Data Merger:** Combines the generated text and image into a unified payload.
6. **Facebook Graph API:** Publishes the final post directly to the connected Facebook Page.

## 🛠️ Tech Stack
- **Automation Engine:** n8n
- **LLM & Vision:** Google Gemini API
- **Web Search:** Tavily AI Search API
- **Publishing Integration:** Meta (Facebook) Graph API

## 🚀 Quick Setup
1. Download the workflow `.json` file from this repository and import it into your **n8n** instance.
2. Add your API credentials for **Google Gemini**, **Tavily Search**, and **Meta Graph API**.
3. Ensure binary data passthrough is enabled in the data-merging node.
4. Activate the workflow and submit a topic via the trigger form.

### 👨‍💻 Built By
**MD SHAHABUDDIN**  
*AI Automation & Custom AI Agent Specialist*  
[GitHub](https://github.com/shahabuddinmd) | [LinkedIn](https://www.linkedin.com/in/shahabuddin-md)
