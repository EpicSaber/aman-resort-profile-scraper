[Aman Resort Profile Scraper](https://apify.com/getdataforme/aman-resort-profile-scraper?fpr=data)

## Introduction

The Aman Resort Profile Scraper is a powerful Apify Actor designed to extract comprehensive profile data from Aman Resorts' official website (aman.com). It efficiently scrapes detailed information about each resort, including descriptions, locations, accommodations, images, and contact details, enabling users to gather rich insights for research, analysis, or integration into travel platforms. This tool ensures high-quality, structured data output, making it ideal for professionals needing accurate and up-to-date resort information without manual effort.

## Features

- **Comprehensive Data Extraction**: Captures key resort details such as name, location, description, accommodation options, full address, images, and contact information.
- **High Reliability**: Built on CheerioCrawler for fast, efficient scraping with robust error handling to manage website changes or temporary issues.
- **Scalable Input**: Accepts multiple start URLs, allowing batch processing of multiple resorts in a single run.
- **Rich Media Support**: Extracts extensive image galleries, including various sizes and formats for visual content.
- **Structured JSON Output**: Delivers clean, machine-readable data perfect for downstream processing or database integration.
- **Performance Optimized**: Handles large-scale extractions with minimal resource usage, supporting up to hundreds of resorts per run.
- **Customizable and Extensible**: Easily adaptable for specific needs, with options for custom outputs via support channels.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| startUrls | array | Yes | An array of URLs pointing to Aman resort pages to start scraping from. Each URL should be a valid resort profile page on aman.com. | `[{"url": "https://www.aman.com/resorts/amanbagh"}]` |

## Example Usage

### Input

```
{
  "startUrls": [
    {
      "url": "https://www.aman.com/resorts/amanbagh"
    }
  ]
}
```

### Output

```
[
  {
    "resort_name": "Amanbagh",
    "resort_location": "Rajasthan, India",
    "resort_description": "With its ancient forts and tiger-inhabited wilds, Rajasthan is renowned for its\u00a0beauty, nowhere more concentrated than\u00a0in the\u00a0Aravalli Hills in the garden oasis that is\u00a0Amanbagh.\u00a0Once the\u00a0staging area for\u00a0royal\u00a0tiger hunts,\u00a0today\u00a0the rose-hued cupolas and vaulted entrances of\u00a0the resort's\u00a0Mughal-inspired structures\u00a0soar from the greenery\u00a0\u2013 utterly peaceful and consummately private.",
    "accommodation": "Beneath soaring domed ceilings, Suites and Pavilions are light-filled sanctuaries each with a private terrace or courtyard, and some offerings private swimming pools.",
    "resort_fullLocation": "Amanbagh Resort\nAjabgarh\nVillage Alwar 301027\nRajasthan\nIndia",
    "allImages": [
      "https://www.aman.com/sites/default/files/styles/carousel_cards_slim_plus/public/2024-01/amankora-bhutan-bumthang-lodge.jpg?itok=-L-Q3Eme",
      // ... (truncated for brevity; full list includes numerous image URLs)
    ],
    "contact": {
      "tel": "+91 1465 223 333",
      "reservations": "+91 9828 166 737",
      "whatsapp": "+94 77 774 3500"
    },
    "resort_website": null,
    "url": "https://www.aman.com/resorts/amanbagh",
    "crawledAt": "2026-03-10T05:36:15.803Z"
  }
]
```

## Use Cases

- **Market Research**: Analyze resort offerings, pricing, and amenities to identify trends in luxury hospitality.
- **Competitive Intelligence**: Compare Aman resorts with competitors by extracting detailed profiles for benchmarking.
- **Content Aggregation**: Build travel databases or apps by collecting resort data for user-facing platforms.
- **Price Monitoring**: Track accommodation details and contact info for dynamic pricing strategies.
- **Academic Research**: Study tourism patterns or cultural heritage through structured resort data.
- **Business Automation**: Integrate scraped data into CRM systems or marketing tools for personalized campaigns.

## Installation and Usage

1. Search for "Aman Resort Profile Scraper" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters by providing an array of start URLs for the resorts you want to scrape.
4. Click "Start" to begin extraction.
5. Monitor progress in the log and wait for completion.
6. Export results in your preferred format (JSON, CSV, Excel) from the dataset.

## Output Format

The Actor outputs a JSON array of objects, each representing a scraped resort profile. Key fields include:

- `resort_name`: The name of the resort (e.g., "Amanbagh").
- `resort_location`: Geographic location (e.g., "Rajasthan, India").
- `resort_description`: Detailed textual description of the resort.
- `accommodation`: Information about room types and features.
- `resort_fullLocation`: Complete address.
- `allImages`: Array of image URLs in various sizes.
- `contact`: Object with phone numbers for general inquiries, reservations, and WhatsApp.
- `resort_website`: Additional website link (if available).
- `url`: Original scraped URL.
- `crawledAt`: Timestamp of the scrape.

Data is structured for easy parsing and integration into applications.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!