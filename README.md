[Booking Com Stays Scraper](https://apify.com/nifty.codes/booking-com-stays-scraper?fpr=data)

This actor extracts Stays in Search from Booking.com. It captures property listings from search result pages, map views, and deal sections. The data includes pricing, location details, and property ratings.

## Data Fields

| Field Name | Description | Example |
| --- | --- | --- |
| Property Name | The name of the hotel or stay | Grand Plaza Hotel |
| Property Type | Category of the accommodation | Hotel |
| Address | Physical street address | 123 Main St |
| City | City location | London |
| Country Code | Two-letter country code | GB |
| All Photos | List of image URLs | ["[https://example.com/1.jpg](https://example.com/1.jpg)"] |
| Total Score | Numerical rating score | 8.5 |
| Reviews Count | Number of guest reviews | 1240 |
| Score Text | Qualitative rating label | Very Good |
| Secondary Score | Alternative rating metric | 9.0 |
| Secondary Score Text | Label for secondary score | Location |
| Star Rating | Official star classification | 4 |
| Star Rating Caption | Text description of stars | 4-star hotel |
| Is Closed | If the property is inactive | false |
| Display Location | Formatted location string | Westminster, London |
| Main Distance | Distance from center | 0.5 miles from center |
| Is Centrally Located | Boolean for central status | true |
| Is Within Best Location Score Area | High location score flag | true |
| Is Preferred | Preferred partner status | true |
| Host Trader Label | Professional host label | Professional |
| Is Sold Out | Availability status | false |
| Is Newly Opened | Recent opening flag | false |
| Is Sustainable | Sustainability badge | true |
| Final Price | Current price shown | 150.00 |
| Original Price | Price before discounts | 200.00 |
| Taxes and Fees | Included tax amount | 25.00 |
| Total Price | Final checkout price | 175.00 |
| Price Before Discount | Base price | 200.00 |
| Excluded Charges | Fees not in total | 5.00 |
| URL | Direct link to property | [https://www.booking.com/hotel/gb/example.html](https://www.booking.com/hotel/gb/example.html) |

## Input

- `urls`: Array of Booking.com search result or map view URLs.
- `maxItems`: Maximum number of properties to extract per URL. Default is 100.

## Example Input

```
{
  "urls": ["https://www.booking.com/searchresults.html?ss=London"],
  "maxItems": 50
}
```

## Example Output

```
[
  {
    "propertyName": "The Savoy",
    "propertyType": "Hotel",
    "address": "Strand",
    "city": "London",
    "countryCode": "GB",
    "allPhotos": ["https://cf.bstatic.com/xdata/images/hotel/max1024x768/1.jpg"],
    "totalScore": 9.4,
    "reviewsCount": 3500,
    "scoreText": "Superb",
    "secondaryScore": 9.8,
    "secondaryScoreText": "Location",
    "starRating": 5,
    "starRatingCaption": "5-star hotel",
    "isClosed": false,
    "displayLocation": "Westminster Borough, London",
    "mainDistance": "0.2 miles from center",
    "isCentrally Located": true,
    "isWithinBestLocationScoreArea": true,
    "isPreferred": true,
    "hostTraderLabel": "Professional",
    "isSoldOut": false,
    "isNewlyOpened": false,
    "isSustainable": true,
    "finalPrice": 450.00,
    "originalPrice": 500.00,
    "taxesAndFees": 90.00,
    "totalPrice": 540.00,
    "priceBeforeDiscount": 500.00,
    "excludedCharges": 0.00,
    "url": "https://www.booking.com/hotel/gb/the-savoy.html"
  },
  {
    "propertyName": "CitizenM Tower of London",
    "propertyType": "Hotel",
    "address": "40 Trinity Square",
    "city": "London",
    "countryCode": "GB",
    "allPhotos": ["https://cf.bstatic.com/xdata/images/hotel/max1024x768/2.jpg"],
    "totalScore": 9.1,
    "reviewsCount": 8200,
    "scoreText": "Superb",
    "secondaryScore": 9.5,
    "secondaryScoreText": "Cleanliness",
    "starRating": 4,
    "starRatingCaption": "4-star hotel",
    "isClosed": false,
    "displayLocation": "City of London, London",
    "mainDistance": "2.1 miles from center",
    "isCentrally Located": false,
    "isWithinBestLocationScoreArea": true,
    "isPreferred": false,
    "hostTraderLabel": "Professional",
    "isSoldOut": false,
    "isNewlyOpened": false,
    "isSustainable": true,
    "finalPrice": 180.00,
    "originalPrice": 180.00,
    "taxesAndFees": 36.00,
    "totalPrice": 216.00,
    "priceBeforeDiscount": 180.00,
    "excludedCharges": 0.00,
    "url": "https://www.booking.com/hotel/gb/citizenm-tower-of-london.html"
  }
]
```

### Want more from Booking.com?

This actor only covers **Stays in Search**. The full **Booking.com Scraper** browser extension also includes **Stay Details, Stay Availability, Stay Rooms, Stay Reviews, Flights in a List, Flight Details** with unlimited personal use, real-time scraping with your logged-in sessions, CSV/Excel/JSON export, field customization, and scheduled monitoring.

**[Get the Booking.com Scraper extension](https://nifty.codes/e/booking-scraper)**

## Disclaimer

This tool extracts publicly available data. Users are responsible for compliance with applicable terms of service.