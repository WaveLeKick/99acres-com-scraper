[99acres Com Scraper](https://apify.com/easyapi/99acres-com-scraper?fpr=data)

Extract real estate listings and property data from 99acres.com, India's leading property portal. Get comprehensive information about properties for sale and rent across India.

## Features ✨

- Scrapes detailed property listings from 99acres.com search results
- Extracts comprehensive property information including:

- Property details (type, size, bedrooms, bathrooms, etc.)
- Price information and payment terms
- Location data with coordinates
- Amenities and project highlights
- Contact information
- Property verification status
- Important dates (posted, updated, expiry)
- Handles pagination automatically
- Supports proxy configuration
- Rate-limiting and anti-blocking measures built-in

## Use Cases 💡

- Real estate market analysis
- Property price monitoring
- Investment opportunity research
- Competition tracking
- Location-based property analysis
- Real estate trend analysis

## Input Parameters 📝

The actor accepts the following input parameters:

- `searchUrls` (Required): Array of 99acres.com search URLs to scrape
- `maxItems` (Optional): Maximum number of items to scrape (default: unlimited)
- `proxyConfiguration` (Optional): Proxy settings to use for scraping

## Output 📊

The actor outputs detailed property listings in JSON format, including:

- Property identification (ID, type, URL)
- Location details
- Area specifications
- Price information
- Property features and amenities
- Contact information
- Verification status
- Important dates
- Project highlights and tags

## Tips 💡

1. Use specific search URLs for better results
2. Configure proxy settings for reliable scraping
3. Set appropriate maxItems limit based on your needs
4. Check the expiry dates in results for data freshness

## Limitations ⚠️

- Respects 99acres.com's robots.txt and terms of service
- Rate limiting is implemented to prevent blocking
- Some property details may be limited for non-verified listings

## Support 🤝

For any questions or issues, please reach out through Apify's support channels.

### Input Example

A full explanation of an input example in JSON.

```
{
    "searchUrls": [
        "https://www.99acres.com/search/property/buy/haridwar?city=264&preference=S&area_unit=1&budget_min=0&res_com=R&isPreLeased=N"
    ],
    "maxItems": 30
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "searchUrl": "https://www.99acres.com/search/property/buy/haridwar?city=264&preference=S&area_unit=1&budget_min=0&res_com=R&isPreLeased=N",
        "propertyId": "77397831",
        "propertyType": "Residential Land",
        "propertyUrl": "https://www.99acres.com/residential-land-plot-for-sale-in-jwalapur-haridwar-111-sq-yard-r1-spid-T77397831",
        "location": {
            "latitude": 29.92528,
            "longitude": 78.10739
        },
        "area": {
            "min": null,
            "max": null,
            "unit": ""
        },
        "price": {
            "min": 1200000,
            "max": 1200000,
            "perUnit": 1200,
            "displayPrice": "12 L"
        },
        "propertyDetails": {
            "name": "",
            "description": "Welcome to hills station properties!\n\nHills station has launched its new project radha madhav vedic city in haridwar for nature lovers to build their homes in the queen of hills.\n\nEmbrace divine living near iskcon temple, jwalapur, haridwar!\n\nDiscover your perfect plot of land in the serene surroundings near iskcon temple, jwalapur, haridwar. Embrace tranquility and spirituality in this prime location.\n\nThe project is located in the holy city of haridwar in the bahadrabad area, very close to patanjali yogpeeth, a destination for yoga and meditation.\n\nThe project is 3.5 km from the main highway nh-58.\n\nLocation highlights:\n\n Proximity to iskcon temple: Experience daily spiritual bliss just a short walk away.\n\n Scenic beauty: Enjoy picturesque views of the holy ganges river and lush greenery.\n\n Peaceful environment: Escape the city hustle to a peaceful, rejuvenating atmosphere.\n\nPlot size availability and rates:\n\n Plot size is 1000 sq ft\n\n @ inr 1200 / sq ft- One side open 30 ft road (Minimum area -1000 sq ft)\n\n @ inr 1500 /sq ft two sides open on both 30 ft road (Minimum area- 2000 sq ft)\n\n @ inr 1500 /sq ft.- Double side open one 35 ft and other 30 ft road (Minimum area- 2000 sq ft)\n\n @ inr 1500/ sq ft.- Triple side open on one 35 ft and other 30 ft road (Minimum area 4000 sq ft)\n\nAmenities:\n\n 24/7 water supply and electricity.\n\n Personal water storage tank.\n\n 6 parks.\n\n Sports stadium.\n\n Iskcon temple.\n\n Single gated society.\n\n High-Standard security system\n\nDriving distance:-\n\n Patanjali yog peeth\n\n Har ki pauri - 14 km / 25 min\n\n Sidkul industrial area - 14 km / 25 min\n\n Haridwar - 13 km / 20 min\n\n Delhi - 210 km / 3 hr 50 min\n\n Dehradun - 60 km / 1 hr 19 min\n\n Jolly grant airport - 50 km / 60 min\n\n Bhooma nand hospital nearby - 7.3 km / 14 min\n\n Railway station - 12 km / 20 min\n\nPlot features:\n\n Various plot sizes: Choose from various plot sizes to suit your lifestyle and investment goals.\n\n Legal clarity: Clear and legally vetted titles ensure a secure purchase.\n\n Infrastructure ready: Well-Connected roads, water supply, and electricity for convenient living.\n\nWhy choose us?\n\n Prime investment opportunity: Witness the value of your investment grow in this esteemed locale, where serenity meets strategic location.\n\n Ideal for spiritual retreat: Immerse yourself in a sanctuary designed for peace seekers, offering a haven for spiritual contemplation and relaxation.\n\n Convenient access to amenities: Enjoy the ease of daily living with nearby access to educational institutions, healthcare facilities, and vibrant markets.\n\nAct now your dream plot awaits!\n\nThis is your chance to secure a plot where every day feels like a retreat, where the harmony of nature meets the convenience of modern living. Whether you envision a peaceful haven for your family or a wise investment opportunity, these plots offer both serenity and growth potential.\n\nDon't just imagine your dream lifestyle live near iskcon temple, jwalapur, haridwar. Embrace the essence of divine living.\n\nYou can secure your plot now and make your vision a reality.",
            "bedrooms": null,
            "bathrooms": "0",
            "furnishStatus": "0",
            "facing": 5,
            "ageOfProperty": "0",
            "totalFloors": "2"
        },
        "dates": {
            "registered": "22nd Feb, 2025",
            "posted": "2024-09-13T06:12:51.000Z",
            "updated": "2025-02-22T05:55:39.000Z",
            "expiry": "2025-03-10 00:00:00"
        },
        "contact": {
            "name": "Madhu Yadav",
            "companyName": "hillsstation.com "
        },
        "amenities": [
            "23",
            "24"
        ],
        "projectHighlights": [],
        "tags": {
            "primary": [
                "FEATURED"
            ],
            "secondary": [
                "CORNER PROPERTY",
                "NORTH-EAST FACING",
                "LOCAL AUTHORITY APPROVED",
                "IN GATED COMMUNITY",
                "READY TO MOVE",
                "RESALE"
            ],
            "offer": []
        },
        "verification": {
            "isVerified": false,
            "isSelfVerified": false,
            "isReraRegistered": false
        }
    },
    ...
]
```

## Related Actors

- 🏠 [Housing.com Scraper](https://apify.com/easyapi/housing-com-scraper) - Extract detailed property listings from Housing.com with comprehensive information about prices, configurations, and amenities.
- 🏠 [VRBO Property Listing Scraper](https://apify.com/easyapi/vrbo-property-listing-scraper) - Scrape vacation rental properties with detailed information about prices, amenities, and images.
- 🏠 [Realtor.com Scraper](https://apify.com/easyapi/realtor-com-scraper) - Extract comprehensive real estate listings including prices, property features, and location details.
- 🏠 [Rightmove Property Search Scraper](https://apify.com/easyapi/rightmove-property-search-scraper) - Scrape detailed property listings from UK's leading property website.
- 🏠 [Funda.nl Scraper](https://apify.com/easyapi/funda-nl-scraper) - Extract property listings with detailed real estate data from the Netherlands' market.
- 🏠 [Trulia Property Scraper](https://apify.com/easyapi/trulia-property-scraper) - Scrape real estate listings with comprehensive property details and agent information.
- 🏠 [Land.com Listing Scraper](https://apify.com/easyapi/land-com-listing-scraper) - Extract detailed land and property listings including prices, acreage, and broker details.
- 🏨 [Hotels.com Scraper](https://apify.com/easyapi/hotels-com-scraper) - Scrape detailed hotel listings including prices, ratings, and amenities.
- 🏨 [Booking Search Scraper](https://apify.com/easyapi/booking-search-scraper) - Extract comprehensive hotel information including ratings, photos, and sustainability data.
- 🏠 [Houzz Professional Scraper](https://apify.com/easyapi/houzz-professional-scraper) - Scrape professional designers' profiles with contact information and business details.
- 🏠 [PropertyFinder Agent Scraper](https://apify.com/easyapi/propertyfinder-agent-scraper) - Extract real estate agent profiles with contact details and property listings from UAE market.
- 🏠 [Realtor.com Agent Scraper](https://apify.com/easyapi/realtor-com-agent-scraper) - Scrape real estate agent profiles with their contact details and performance metrics.
- 🏨 [Hostelworld Scraper](https://apify.com/easyapi/hostelworld-scraper) - Extract detailed hostel information including prices, facilities, and location details.
- 🏢 [Bayut List Search Scraper](https://apify.com/easyapi/bayut-list-search-scraper) - Scrape property listings from UAE's leading real estate portal.
- 🏢 [Dubizzle List Search Scraper](https://apify.com/easyapi/dubizzle-list-search-scraper) - Extract property listings with detailed information from UAE's popular classifieds platform.