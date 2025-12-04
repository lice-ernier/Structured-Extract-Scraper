# Structured Extract Scraper
>This scraper uses AI to pull structured data from any webpage based on natural language descriptions. Instead of writing selectors or worrying about DOM details, you simply describe the information you want and the scraper handles the parsing. It produces clean, validated JSON and works across complex, dynamic pages with ease.

<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>

<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Structured Extract Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
The Structured Extract Scraper combines browser automation with multiple LLM providers to intelligently extract structured data from websites. It’s ideal for analysts, developers, and automation workflows where writing custom parsing logic is either slow or limiting. By generating schemas automatically and validating outputs, it ensures extracted data remains consistent and reliable.

### Why It’s Powerful
- Lets you define extraction goals in plain language instead of CSS selectors.  
- Uses AI models to understand content and structure your results.  
- Handles dynamic pages using full browser rendering.  
- Validates extracted results using automatically generated schemas.  
- Runs efficiently thanks to the Bun runtime.

---
## Features
| Feature | Description |
|---------|-------------|
| Multi-LLM Extraction | Supports OpenAI, Anthropic, and Google AI models for flexible parsing options. |
| Smart Schema Generation | Auto-creates Zod schemas based on your natural language instructions. |
| High-Performance Runtime | Runs on Bun for significantly faster execution times. |
| Browser Rendering | Uses Playwright to handle dynamic or JavaScript-heavy pages. |
| Structured JSON Output | Ensures validated, structured data ready for downstream use. |
| Standby Mode | Provides an HTTP server interface for repeated, programmatic extraction tasks. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|-------------------|
| description | Natural language description of what data should be extracted. |
| schema | AI-generated schema describing expected output structure. |
| result | Final extracted JSON object that conforms to the schema. |
| modelUsed | The AI model used for extraction. |
| url | Webpage URL from which data was extracted. |
| metadata | Additional internal extraction information. |

---
## Example Output
    
    [
      {
        "description": "Extract product name, price, and rating from the page",
        "schema": {
          "productName": "string",
          "price": "string",
          "rating": "number"
        },
        "result": {
          "productName": "UltraClean Air Purifier",
          "price": "$129.99",
          "rating": 4.7
        },
        "modelUsed": "OpenAI-GPT",
        "url": "https://example.com/product/air-purifier",
        "metadata": {
          "timestamp": "2024-03-20T12:44:11Z"
        }
      }
    ]

---
## Directory Structure Tree
    
    Structured Extract/
    ├── src/
    │   ├── main.js
    │   ├── extractor/
    │   │   ├── llm_client.js
    │   │   ├── schema_builder.js
    │   │   └── ai_parser.js
    │   ├── browser/
    │   │   ├── playwright_driver.js
    │   │   └── page_renderer.js
    │   ├── utils/
    │   │   ├── validation.js
    │   │   └── logger.js
    │   └── config/
    │       └── settings.example.json
    ├── server/
    │   └── standby_server.js
    ├── data/
    │   ├── sample_prompt.json
    │   └── sample_output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Data analysts** extract specific product details, metadata, or structured information without building parsers.  
- **Developers** integrate AI-powered extraction into automation pipelines or internal tools.  
- **Market researchers** pull consistent datasets from multiple competing sites using natural language prompts.  
- **Content teams** convert messy web pages into structured data for analysis or republishing.  
- **API builders** use Standby Mode to turn the scraper into an extraction microservice.  

---
## FAQs

**Do I need to write selectors?**  
No—just describe what you want in plain language and the scraper handles the rest.

**Which AI models are supported?**  
OpenAI, Anthropic, and Google AI models.

**Does it work on JavaScript-heavy websites?**  
Yes, Playwright browser automation renders complex pages before extraction.

**How is output validated?**  
Zod schemas are generated dynamically and used to confirm extract accuracy.

---
### Performance Benchmarks and Results

**Primary Metric:**  
Completes extraction tasks within seconds thanks to Bun’s fast startup and execution performance.

**Reliability Metric:**  
Maintains strong accuracy by validating all extracted results against AI-generated schemas.

**Efficiency Metric:**  
Lightweight runtime minimizes resource usage even during repeated extraction calls.

**Quality Metric:**  
Produces clean, highly structured JSON outputs suitable for analytics, APIs, and automation pipelines.


---


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
         </p>

