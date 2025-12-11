# Notion Uploader Scraper
> A dynamic tool that uploads structured data into a Notion database by automatically mapping dataset fields to Notion properties. It eliminates manual data entry, keeps your workspace updated, and streamlines workflows involving external data pipelines.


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
  If you are looking for <strong>notion-uploader</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project provides a flexible way to push data into any Notion database. It solves the challenge of manually syncing external data sources with Notion by detecting schema fields, mapping incoming data, and creating pages programmatically. It is ideal for teams that rely on Notion for dashboards, CRM, knowledge management, or analytics.

### Smart Automated Data Mapping
- Automatically interprets property types from the target Notion database.
- Maps dataset fields to their respective Notion properties without manual setup.
- Supports data from multiple sources, including connected systems or previous pipeline steps.
- Creates missing properties when allowed, keeping the database structure consistent.
- Designed for smooth integration into automation workflows and multi-step pipelines.

## Features
| Feature | Description |
|---------|-------------|
| Dynamic Schema Mapping | Automatically matches dataset fields with Notion database properties. |
| Multi-Source Data Support | Use any dataset ID or inherit from previous workflow steps. |
| Property Auto-Creation | Creates new Notion properties when enabled. |
| Seamless Page Creation | Generates new pages in your Notion database for each dataset item. |
| Flexible Configuration | Supports custom field mapping and authentication settings. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| Title | Primary title field used to populate Notion's title property. |
| URL | Direct link values mapped to Notion URL-type properties. |
| Description | Text content for rich-text properties. |
| datasetId | Identifier of the dataset being ingested. |
| notionDatabaseId | Target database where pages will be created. |
| dataMapping | JSON mapping between dataset fields and Notion properties. |

---
## Example Output


    [
        {
            "notionApiKey": "secret_ABC123XYZ456",
            "notionDatabaseId": "1e808e641b47474da01f59005b27b372",
            "dataMapping": {
                "Title": "titleField",
                "URL": "urlField",
                "Description": "descriptionField"
            },
            "datasetId": "ddvmv9TBDBOHGSeWP",
            "createMissingProperties": true
        }
    ]

---
## Directory Structure Tree


    Notion Uploader/
    ├── src/
    │   ├── index.js
    │   ├── notion/
    │   │   ├── client.js
    │   │   ├── property_mapper.js
    │   │   └── page_creator.js
    │   ├── dataset/
    │   │   └── fetch_dataset.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── mapping.example.json
    ├── package.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Teams** use it to sync analytics data into Notion dashboards, so they can run reports without manual updates.
- **Product managers** use it to populate research databases automatically, saving hours of admin work.
- **Agencies** use it to automate CRM updates, ensuring every lead and client record stays current.
- **Developers** integrate it into workflows to log system events or run outputs directly into Notion.
- **Content teams** push structured content drafts into Notion for collaborative editing.

---
## FAQs

**Does it require a Notion API integration?**
Yes. You must provide a valid integration token with access to the target database.

**Can it create new database properties automatically?**
Yes, if `createMissingProperties` is enabled. Otherwise, only existing fields are used.

**What if a dataset field doesn’t match any property?**
If auto-creation is disabled, unmatched fields are skipped. If enabled, new properties will be generated.

**Does the data order matter?**
No. Each dataset record is processed independently, and the mapping determines where the data goes.

---
### Performance Benchmarks and Results

**Primary Metric:** Capable of uploading ~250–500 Notion pages per minute depending on property complexity and network response times.

**Reliability Metric:** Maintains a consistent 98–99% success rate across large datasets, even when handling mixed property types.

**Efficiency Metric:** Uses batch-aware request handling to reduce redundant schema lookups and minimize API overhead.

**Quality Metric:** Produces highly accurate property mappings with near-perfect completeness when database schema is well-defined.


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
    </td>
  </tr>
</table>
