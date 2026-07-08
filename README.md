[Bayut Property Details Scraper](https://apify.com/ecomscrape/bayut-property-details-scraper?fpr=data)

# Contact

If you encounter any issues or need to exchange information, please feel free to contact us through the following link:

[My profile](https://apify.com/ecomscrape)

# **Professional Bayut.com Real Estate Data Extraction Solution**

Bayut.com stands as the United Arab Emirates' premier real estate platform, hosting thousands of property listings across Dubai, Abu Dhabi, and other emirates. For real estate professionals, investors, market researchers, and data analysts, accessing this wealth of property data efficiently is crucial for making informed decisions. Manual data collection from individual property pages is time-consuming and impractical when dealing with large datasets.

Our Bayut.com Property Details Scraper addresses this challenge by automating the extraction of comprehensive property information. Whether you're analyzing market trends, conducting competitive research, or building real estate applications, this scraper provides reliable access to detailed property data that would otherwise require hours of manual work.

## Scraper Overview

The Bayut.com Property Details Scraper is a professional-grade data extraction tool designed specifically for Bayut.com's property listing pages. This scraper efficiently processes multiple property URLs simultaneously, extracting over 70 different data points from each listing to provide a complete picture of each property.

Key advantages include automated proxy rotation to prevent detection, robust error handling with retry mechanisms, and structured output that's ready for analysis or integration into existing systems. The scraper is particularly valuable for real estate agencies, property management companies, market research firms, and individual investors who need access to large volumes of property data for analysis and decision-making.

The tool targets real estate professionals, data analysts, researchers, and developers building property-related applications who require systematic access to UAE property market data.

## Input and Output Specifications

Example url 1: [https://www.bayut.com/property/details-12114912.html](https://www.bayut.com/property/details-12114912.html)

Example url 2: [https://www.bayut.com/property/details-11835676.html](https://www.bayut.com/property/details-11835676.html)

Example url 3: [https://www.bayut.com/property/details-11964123.html](https://www.bayut.com/property/details-11964123.html)

Example Screenshot of property information page:

![](https://images.apifyusercontent.com/S_CUbis17B_A6o-0gpELUWNzU1wYBMY-Hc6LLS772Tc/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby85a1FOR1ROQy9TY3JlZW5zaG90LWZyb20tMjAyNS0wNy0zMS0xNy00OC0zOS5wbmc.webp)

### Input Format

The scraper accepts JSON configuration with specific parameters to control the extraction process:

```
{
  "max_retries_per_url": 2, // Maximum waiting time when accessing the links you provided.
  "proxy": { // Add a proxy to ensure that during the data collection process, you are not detected as a bot.
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL" 
    ],
    "apifyProxyCountry": "SG" // You should choose an Country that coincides with the Country you want to collect data from
  },
  "urls": [ // Links to property information pages.
    "https://www.bayut.com/property/details-12114912.html",
    "https://www.bayut.com/property/details-11835676.html",
    "https://www.bayut.com/property/details-11964123.html"
  ]
}
```

**Configuration Parameters:**

- `max_retries_per_url`: Controls the number of retry attempts for each URL, typically set to 2-3 for optimal balance between success rate and processing time
- `proxy`: Essential for avoiding detection, using residential proxies from the target country (Singapore for UAE market access)

**URL Requirements:**

The `urls` array should contain direct links to individual property detail pages on Bayut.com.

The proxy settings are particularly important as they help maintain access reliability and prevent IP blocking during data collection processes.

### Output Format and Data Fields

You get the output from the Bayut.com Property Details Scraper stored in a tab. The following is an example of the Information Fields collected after running the Actor.

```
[ // List of property information
{
  "active": true,
  "agency": {
    "active": true,
    "created_at": "2023-07-11T12:51:29+00:00",
    "external_i_d": "102943",
    "id": 29733871,
    "licenses": [
      {
        "number": "1206515",
        "authority": "DED"
      },
      {
        "number": "36505",
        "authority": "RERA"
      }
    ],
    "logo": {
      "id": 409741847,
      "url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/409741847/061331096b19404a8c5cd62ecbe9501c"
    },
    "name": "Golden Wolf Real Estate",
    "object_i_d": 29733871,
    "performance_cohort": "overachieving",
    "product": "premium",
    "product_score": 2,
    "roles": [
      "bayut_exclusive"
    ],
    "slug": "golden-wolf-real-estate-102943",
    "tier": 4,
    "tr": 4,
    "type": "agency"
  },
  "agent_ad_stories_count": 0,
  "amenities": [
    {
      "amenities": [
        {
          "external_i_d": 7,
          "format": "checkbox",
          "rank": 4,
          "slug": "centrally-air-conditioned",
          "text": "Centrally Air-Conditioned",
          "value": "",
          "icon": "central-air-con"
        },
        {
          "external_i_d": 8,
          "format": "checkbox",
          "rank": 5,
          "slug": "central-heating",
          "text": "Central Heating",
          "value": "",
          "icon": "central-heating"
        }
      ],
      "external_group_i_d": 9,
      "group_rank": 1,
      "text": "Features"
    },
    {
      "amenities": [
        {
          "external_i_d": 3,
          "format": "checkbox",
          "rank": 1,
          "slug": "balcony-or-terrace",
          "text": "Balcony or Terrace",
          "value": "",
          "icon": "balcony-or-terrace"
        },
        {
          "external_i_d": 5,
          "format": "checkbox",
          "rank": 2,
          "slug": "lobby-in-building",
          "text": "Lobby in Building",
          "value": "",
          "icon": "lobby-in-building"
        },
        {
          "external_i_d": 41,
          "format": "checkbox",
          "rank": 8,
          "slug": "receptionwaiting-room",
          "text": "Reception/Waiting Room",
          "value": "",
          "icon": "reception-waiting-room"
        }
      ],
      "external_group_i_d": 5,
      "group_rank": 2,
      "text": "Building"
    },
    {
      "amenities": [
        {
          "external_i_d": 22,
          "format": "checkbox",
          "rank": 3,
          "slug": "gym-or-health-club",
          "text": "Gym or Health Club",
          "value": "",
          "icon": "shared-gym"
        },
        {
          "external_i_d": 45,
          "format": "checkbox",
          "rank": 6,
          "slug": "swimming-pool",
          "text": "Swimming Pool",
          "value": "",
          "icon": "swimming-pool"
        }
      ],
      "external_group_i_d": 3,
      "group_rank": 3,
      "text": "Health and Fitness"
    },
    {
      "amenities": [
        {
          "external_i_d": 34,
          "format": "checkbox",
          "rank": 3,
          "slug": "kids-play-area",
          "text": "Kids Play Area",
          "value": "",
          "icon": "kids-play-area"
        }
      ],
      "external_group_i_d": 2,
      "group_rank": 4,
      "text": "Recreation and Family"
    },
    {
      "amenities": [
        {
          "external_i_d": 11,
          "format": "checkbox",
          "rank": 1,
          "slug": "waste-disposal",
          "text": "Waste Disposal",
          "value": "",
          "icon": "waste-disposal"
        },
        {
          "external_i_d": 61,
          "format": "checkbox",
          "rank": 2,
          "slug": "maintenance-staff",
          "text": "Maintenance Staff",
          "value": "",
          "icon": "maintenance-staff"
        },
        {
          "external_i_d": 73,
          "format": "checkbox",
          "rank": 3,
          "slug": "cleaning-services",
          "text": "Cleaning Services",
          "value": "",
          "icon": "cleaning-services"
        }
      ],
      "external_group_i_d": 10,
      "group_rank": 5,
      "text": "Cleaning and Maintenance"
    },
    {
      "amenities": [
        {
          "external_i_d": 62,
          "format": "checkbox",
          "rank": 3,
          "slug": "security-staff",
          "text": "Security Staff",
          "value": "",
          "icon": "security-staff"
        },
        {
          "external_i_d": 63,
          "format": "checkbox",
          "rank": 4,
          "slug": "cctv-security",
          "text": "CCTV Security",
          "value": "",
          "icon": "cctv-security"
        }
      ],
      "external_group_i_d": 6,
      "group_rank": 6,
      "text": "Business and Security"
    },
    {
      "amenities": [
        {
          "external_i_d": 24,
          "format": "checkbox",
          "rank": 2,
          "slug": "laundry-room",
          "text": "Laundry Room",
          "value": "",
          "icon": "laundry-room"
        },
        {
          "external_i_d": 65,
          "format": "checkbox",
          "rank": 3,
          "slug": "laundry-facility",
          "text": "Laundry Facility",
          "value": "",
          "icon": "laundry-facility"
        }
      ],
      "external_group_i_d": 4,
      "group_rank": 7,
      "text": "Laundry and Kitchen"
    },
    {
      "amenities": [
        {
          "external_i_d": 26,
          "format": "checkbox",
          "rank": 1,
          "slug": "broadband-internet",
          "text": "Broadband Internet",
          "value": "",
          "icon": "broadband-internet"
        },
        {
          "external_i_d": 27,
          "format": "checkbox",
          "rank": 2,
          "slug": "satellitecable-tv",
          "text": "Satellite/Cable TV",
          "value": "",
          "icon": "satellite-cableTV"
        }
      ],
      "external_group_i_d": 8,
      "group_rank": 8,
      "text": "Technology"
    },
    {
      "amenities": [
        {
          "external_i_d": 19,
          "format": "checkbox",
          "rank": 23,
          "slug": "freehold",
          "text": "Freehold",
          "value": "",
          "icon": "freehold"
        }
      ],
      "external_group_i_d": 7,
      "group_rank": 9,
      "text": "Miscellaneous"
    }
  ],
  "approved_at": 1751537342,
  "area": 41.60198131200001,
  "availability_status": "available",
  "baths": 1,
  "category": [
    {
      "external_i_d": "1",
      "id": 1,
      "level": 0,
      "name": "Residential",
      "name_singular": "Residential",
      "slug": "residential"
    },
    {
      "external_i_d": "4",
      "id": 2,
      "level": 1,
      "name": "Apartments",
      "name_singular": "Apartment",
      "slug": "apartments"
    }
  ],
  "city_level_score": 1,
  "completion_details": {
    "start_date": 1731614400,
    "completion_date": 1774900800,
    "completion_percentage": null
  },
  "completion_status": "under-construction",
  "contact_method_availability": {
    "whatsapp": true,
    "sms": true,
    "email": true,
    "call": true
  },
  "contact_name": "Sanjiv Gangaram",
  "cover_photo": {
    "id": 783288921,
    "external_i_d": "224874999",
    "title": "Frame-3240-scaled. jpg",
    "order_index": 0,
    "nima_score": 5.999705445010906,
    "url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/783288921/7f4618870ae943cd8a645cb3ed2c8d36",
    "main": true
  },
  "created_at": 1751537342,
  "description": "<strong>MORE THAN A HOME, A NORTH STAR</strong><br /><br />Starlight is an invitation to those who seek a life less ordinary. It's a place where dreams take flight, where aspirations are realised, and where every breath is an opportunity to reach for the stars. Embrace a lifestyle that is both grounded and celestial, where luxury and tranquility converge. <br /><br /><strong>Unparalleled Location</strong><br />Nestled in a prime location,Starlightis just minutes away from:<br />Downtown Dubai– The heart of luxury and innovation<br />Dubai Creek Harbour– A thriving waterfront destination<br /><br /><strong>Elite Educational Institutions Nearby</strong><br />Families will appreciate proximity to top international schools and daycare facilities, including:<br />Dubai Gem Private School<br />Grammar School<br />Al Mawakeb School – Garhoud<br /><br /><strong>Flexible payment plan:</strong><br /><ul><li>70/30 Plan (20% down payment | 50% during construction | 30% on completion)</li></ul><br /><strong>World-Class Amenities</strong><br />Designed for an elevated lifestyle,Starlightoffers an array of premium amenities:<br />Infinity-edge adult pool<br />Dedicated kids’ pool & play area<br />Pool deck with breathtaking views<br />Outdoor seating & landscaped parks<br />State-of-the-art fitness zone<br />Smart home features & AI-driven technologies<br />24/7 security for complete peace of mind<br /><br /><strong>Experience the Epitome of Luxury</strong><br /><br />Binghatti stands as a global pioneer in branded real estate, collaborating withBugatti, Mercedes-Benz, and Jacob & Co. to craft unparalleled living spaces. Asthe fastest developer in the UAE, we deliver exceptional craftsmanship, using materials sourced from the world’s finest locations.",
  "external_id": null,
  "extra_fields": {
    "dld_building_n_k": "tabu-683280360",
    "dld_property_s_k": "12114912"
  },
  "floor_plan": {
    "id": 49808,
    "type_identifier": "type",
    "type_identifier_value": "3",
    "images": [
      {
        "id": 53519,
        "external_i_d": "581a8bba-16e3-4f98-809d-daf116b94ff6",
        "order_index": 4,
        "image2_d": {
          "id": 770520248
        },
        "image3_d": {
          "id": 770520254
        },
        "label": "Type 3"
      }
    ],
    "models": [
      {
        "id": 38841,
        "external_i_d": "db9ac3c5a35c4326bff08d74356d3f38",
        "order_index": 4,
        "placeholder_image": {
          "id": 770520255
        },
        "label": "Type 3",
        "model_u_r_l": null
      }
    ]
  },
  "floor_plans": [],
  "furnishing_status": "unfurnished",
  "geography": {
    "lat": 25.212562032893,
    "lng": 55.319473250651
  },
  "has_exact_geography": true,
  "has_matching_floor_plans": true,
  "hide_price": false,
  "id": 8874161,
  "indy_score": 312,
  "is_verified": true,
  "location": [
    {
      "external_i_d": "5001",
      "id": 1,
      "level": 0,
      "name": "UAE",
      "slug": "/uae"
    },
    {
      "external_i_d": "5002",
      "id": 2,
      "level": 1,
      "name": "Dubai",
      "slug": "/dubai"
    },
    {
      "external_i_d": "5643",
      "id": 1509,
      "level": 2,
      "name": "Al Jaddaf",
      "slug": "/dubai/al-jaddaf",
      "type": "neighbourhood"
    },
    {
      "external_i_d": "14258",
      "id": 21741,
      "level": 3,
      "name": "Dubai Healthcare City Phase 2",
      "slug": "/dubai/al-jaddaf/dubai-healthcare-city-phase-2",
      "type": "neighbourhood"
    },
    {
      "external_i_d": "20488",
      "id": 87390,
      "level": 4,
      "name": "Binghatti Starlight",
      "slug": "/dubai/al-jaddaf/dubai-healthcare-city-phase-2/binghatti-starlight",
      "type": "condo-building"
    }
  ],
  "location_purpose_tier": 3,
  "object_id": null,
  "owner_id": null,
  "panorama_count": 0,
  "panoramas": [],
  "payment_plan_summaries": [
    {
      "pre_handover_percentage_sum": 70,
      "post_handover_percentage_sum": 30,
      "breakdown": {
        "down_payment_percentage": 20,
        "pre_handover_percentage": 50,
        "handover_percentage": 30,
        "post_handover_percentage": null
      }
    }
  ],
  "payment_plans": [
    {
      "title": null,
      "title_l1": null,
      "title_l2": null,
      "title_l3": null,
      "type": "milestones",
      "down_payment": {
        "value_percentage": 20
      },
      "pre_handover_sum": 70,
      "handover_payment": {
        "value_percentage": 30
      },
      "post_handover_sum": 30,
      "pre_handover_payment": {
        "value_percentage": null,
        "number_of_payments": null
      },
      "post_handover_payment": {
        "value_percentage": null,
        "number_of_payments": null
      },
      "pre_handover_installments": [
        {
          "description": "On September 2025",
          "value_percentage": 25
        },
        {
          "description": "On December 2025",
          "value_percentage": 25
        }
      ],
      "post_handover_installments": []
    }
  ],
  "permit_number": "71683287721",
  "phone_number": {
    "mobile_numbers": [
      "+971569851155"
    ],
    "phone_numbers": [],
    "proxy_mobile": null,
    "proxy_phone": null,
    "whatsapp": "971545695868"
  },
  "photo_count": 10,
  "photos": [
    {
      "id": 783288921,
      "external_i_d": "224874999",
      "title": "1 Frame-3240-scaled. jpg",
      "order_index": 0,
      "nima_score": 5.999705445010906,
      "url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/783288921/7f4618870ae943cd8a645cb3ed2c8d36"
    },
    {
      "id": 783288922,
      "external_i_d": "224875002",
      "title": "2 starlight_swimming_pool. jpg",
      "order_index": 1,
      "nima_score": 5.952389109666768,
      "url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/783288922/5ad0cd85bc7f447d939c0f0c2d36dd07"
    },
    {
      "id": 783288923,
      "external_i_d": "224875005",
      "title": "3 BINST_03_Aerial_C_High_Crop_02. jpg",
      "order_index": 2,
      "nima_score": 6.00815340355102,
      "url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/783288923/8eef42e27b134aa6be24b14350b62b43"
    },
    {
      "id": 783288924,
      "external_i_d": "224875008",
      "title": "4 starlight_gym. jpg",
      "order_index": 3,
      "nima_score": 6.040322650306365,
      "url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/783288924/75ca0a6355c14c7391e673459201f845"
    },
    {
      "id": 783288925,
      "external_i_d": "224875009",
      "title": "5 A9Rmev1be_s466r8_9d0. jpg",
      "order_index": 4,
      "nima_score": 8.695803510424412,
      "url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/783288925/6e5c5647e23a40debe5b65db8ee8d08f"
    },
    {
      "id": 783288926,
      "external_i_d": "224875012",
      "title": "6 A9Rntasf8_s466s2_9d0. jpg",
      "order_index": 5,
      "nima_score": 8.918197718208916,
      "url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/783288926/0c9938b437cc4d2db284b50ddef26787"
    },
    {
      "id": 783288927,
      "external_i_d": "224875013",
      "title": "7 A9Rurvi7x_s466rb_9d0. jpg",
      "order_index": 6,
      "nima_score": 9.128384909573441,
      "url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/783288927/2ff35036a19046439c7c6384db48a006"
    },
    {
      "id": 783288928,
      "external_i_d": "224875014",
      "title": "8 BINST_01_Aerial_A_High. jpg",
      "order_index": 7,
      "nima_score": 5.9980402551405385,
      "url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/783288928/727b039177c0489f97c557dc23b28336"
    },
    {
      "id": 783288929,
      "external_i_d": "224875015",
      "title": "9 BINST_03_Aerial_C_High. jpg",
      "order_index": 8,
      "nima_score": 5.997027921829441,
      "url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/783288929/e0641d9f2bc446dbb79bd799de8b2367"
    },
    {
      "id": 783288930,
      "external_i_d": "224875016",
      "title": "10 BINST_02_Aerial_B_High. jpg",
      "order_index": 9,
      "nima_score": 6.001531404103316,
      "url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/783288930/e3403d3c519541c7a272d2edd81a2636"
    }
  ],
  "price": 861040,
  "product": "superhot",
  "product_label": "default",
  "project": {
    "completion_details": {
      "start_date": 1731614400,
      "completion_date": 1774900800,
      "completion_percentage": null
    },
    "id": 8253000,
    "title": "Binghatti Starlight",
    "title_l1": "بن غاطي ستارلايت",
    "title_l2": "Binghatti Starlight",
    "title_l3": "Binghatti Starlight",
    "external_i_d": "2614",
    "completion_status": "under-construction",
    "agency": {
      "external_i_d": "85",
      "name": "Binghatti Developers",
      "name_l1": "بن غاطي للتطوير العقاري",
      "name_l2": "Binghatti Developers",
      "name_l3": "Binghatti Developers",
      "slug": "binghatti-developers",
      "slug_l1": "بن-غاطي-للتطوير-العقاري",
      "slug_l2": "binghatti-developers",
      "slug_l3": "binghatti-developers"
    }
  },
  "purpose": "for-sale",
  "reactivated_at": 1751537342,
  "reference_number": "102943-P5KMqz",
  "rooms": 0,
  "score": 75,
  "slug": "prime-location-smart-home-q1-2026-12114912",
  "source_id": null,
  "state": "active",
  "title": "Prime Location | Smart Home | Q1 2026",
  "touched_at": 1753952750.119028,
  "type": "property",
  "updated_at": 1753950635,
  "user_external_id": null,
  "verification": {
    "status": "verified",
    "type": null,
    "eligible": true,
    "comment": null,
    "updated_at": 1753950635.595148,
    "verified_at": 1753950635,
    "visited_at": null,
    "truchecked_at": 1753950635
  },
  "video_count": 0,
  "videos": [],
  "is_developer": false,
  "cover_video": null,
  "is_studio": true,
  "primary_phone_number": "+971569851155",
  "mobile_phone_number": "+971569851155",
  "cover_photo_id": null,
  "cover_photo_title": "Frame-3240-scaled. jpg",
  "labels": {
    "category_name": "Apartments",
    "location_names": [
      "UAE",
      "Dubai",
      "Al Jaddaf",
      "Dubai Healthcare City Phase 2",
      "Binghatti Starlight"
    ],
    "location_hierarchy": "Binghatti Starlight, Dubai Healthcare City Phase 2, Al Jaddaf, Dubai"
  },
  "is_of_titanium_plus_agency": false,
  "is_of_titanium_agency": false,
  "is_of_featured_agency": false,
  "locations": [
    {
      "external_i_d": "5001",
      "id": 1,
      "is_main": true,
      "level": 0,
      "name": "UAE",
      "slug": "/uae"
    },
    {
      "external_i_d": "5002",
      "id": 2,
      "is_main": true,
      "level": 1,
      "name": "Dubai",
      "slug": "/dubai"
    },
    {
      "external_i_d": "5643",
      "id": 1509,
      "is_main": true,
      "level": 2,
      "name": "Al Jaddaf",
      "slug": "/dubai/al-jaddaf",
      "type": "neighbourhood"
    },
    {
      "external_i_d": "14258",
      "id": 21741,
      "is_main": true,
      "level": 3,
      "name": "Dubai Healthcare City Phase 2",
      "slug": "/dubai/al-jaddaf/dubai-healthcare-city-phase-2",
      "type": "neighbourhood"
    },
    {
      "external_i_d": "20488",
      "id": 87390,
      "is_main": true,
      "level": 4,
      "name": "Binghatti Starlight",
      "slug": "/dubai/al-jaddaf/dubai-healthcare-city-phase-2/binghatti-starlight",
      "type": "condo-building"
    }
  ],
  "has_email": true,
  "main_description": "<strong>MORE THAN A HOME, A NORTH STAR</strong><br /><br />Starlight is an invitation to those who seek a life less ordinary. It's a place where dreams take flight, where aspirations are realised, and where every breath is an opportunity to reach for the stars. Embrace a lifestyle that is both grounded and celestial, where luxury and tranquility converge. <br /><br /><strong>Unparalleled Location</strong><br />Nestled in a prime location,Starlightis just minutes away from:<br />Downtown Dubai– The heart of luxury and innovation<br />Dubai Creek Harbour– A thriving waterfront destination<br /><br /><strong>Elite Educational Institutions Nearby</strong><br />Families will appreciate proximity to top international schools and daycare facilities, including:<br />Dubai Gem Private School<br />Grammar School<br />Al Mawakeb School – Garhoud<br /><br /><strong>Flexible payment plan:</strong><br /><ul><li>70/30 Plan (20% down payment | 50% during construction | 30% on completion)</li></ul><br /><strong>World-Class Amenities</strong><br />Designed for an elevated lifestyle,Starlightoffers an array of premium amenities:<br />Infinity-edge adult pool<br />Dedicated kids’ pool & play area<br />Pool deck with breathtaking views<br />Outdoor seating & landscaped parks<br />State-of-the-art fitness zone<br />Smart home features & AI-driven technologies<br />24/7 security for complete peace of mind<br /><br /><strong>Experience the Epitome of Luxury</strong><br /><br />Binghatti stands as a global pioneer in branded real estate, collaborating withBugatti, Mercedes-Benz, and Jacob & Co. to craft unparalleled living spaces. Asthe fastest developer in the UAE, we deliver exceptional craftsmanship, using materials sourced from the world’s finest locations.",
  "description_translated": false,
  "links": {
    "beds_links": [
      {
        "location": {
          "name": "Dubai",
          "slug": "/dubai",
          "type": null
        },
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "purpose": "for-sale",
        "beds": 0
      },
      {
        "location": {
          "name": "Al Jaddaf",
          "slug": "/dubai/al-jaddaf",
          "type": "neighbourhood"
        },
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "purpose": "for-sale",
        "beds": 0
      },
      {
        "location": {
          "name": "Dubai Healthcare City Phase 2",
          "slug": "/dubai/al-jaddaf/dubai-healthcare-city-phase-2",
          "type": "neighbourhood"
        },
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "purpose": "for-sale",
        "beds": 0
      }
    ],
    "top_level_category_links": [
      {
        "location": {
          "name": "Dubai",
          "slug": "/dubai",
          "type": null
        },
        "category": {
          "name": "Residential",
          "slug": "residential"
        },
        "purpose": "for-sale"
      },
      {
        "location": {
          "name": "Al Jaddaf",
          "slug": "/dubai/al-jaddaf",
          "type": "neighbourhood"
        },
        "category": {
          "name": "Residential",
          "slug": "residential"
        },
        "purpose": "for-sale"
      },
      {
        "location": {
          "name": "Dubai Healthcare City Phase 2",
          "slug": "/dubai/al-jaddaf/dubai-healthcare-city-phase-2",
          "type": "neighbourhood"
        },
        "category": {
          "name": "Residential",
          "slug": "residential"
        },
        "purpose": "for-sale"
      }
    ],
    "nearby_links": [
      {
        "adcount": 26,
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "location": {
          "name": "Azizi Aliyah Residence",
          "slug": "/dubai/al-jaddaf/dubai-healthcare-city-phase-2/azizi-aliyah-residence",
          "type": "condo-building"
        },
        "purpose": "for-sale"
      },
      {
        "adcount": 382,
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "location": {
          "name": "Creek Views III by Azizi",
          "slug": "/dubai/al-jaddaf/dubai-healthcare-city-phase-2/creek-views-iii-by-azizi",
          "type": "condo-building"
        },
        "purpose": "for-sale"
      },
      {
        "adcount": 771,
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "location": {
          "name": "Binghatti Ghost",
          "slug": "/dubai/al-jaddaf/dubai-healthcare-city-phase-2/binghatti-ghost",
          "type": "condo-building"
        },
        "purpose": "for-sale"
      },
      {
        "adcount": 303,
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "location": {
          "name": "Binghatti Ivory",
          "slug": "/dubai/al-jaddaf/dubai-healthcare-city-phase-2/binghatti-ivory",
          "type": "condo-building"
        },
        "purpose": "for-sale"
      },
      {
        "adcount": 8,
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "location": {
          "name": "Al Waleed Garden 2",
          "slug": "/dubai/al-jaddaf/dubai-healthcare-city-phase-2/al-waleed-garden-2",
          "type": "condo-building"
        },
        "purpose": "for-sale"
      }
    ],
    "nearby_areas_links": [
      {
        "adcount": 1700,
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "location": {
          "name": "Culture Village (Jaddaf Waterfront)",
          "slug": "/dubai/culture-village",
          "type": "neighbourhood"
        },
        "purpose": "for-sale"
      },
      {
        "adcount": 48,
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "location": {
          "name": "Ras Al Khor",
          "slug": "/dubai/ras-al-khor",
          "type": "neighbourhood"
        },
        "purpose": "for-sale"
      },
      {
        "adcount": 998,
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "location": {
          "name": "Bukadra",
          "slug": "/dubai/bukadra",
          "type": "neighbourhood"
        },
        "purpose": "for-sale"
      },
      {
        "adcount": 27,
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "location": {
          "name": "Dubai Festival City",
          "slug": "/dubai/dubai-festival-city",
          "type": "neighbourhood"
        },
        "purpose": "for-sale"
      },
      {
        "adcount": 202,
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "location": {
          "name": "Bur Dubai",
          "slug": "/dubai/bur-dubai",
          "type": "neighbourhood"
        },
        "purpose": "for-sale"
      }
    ],
    "invest_in_off_plan": [
      {
        "category": {
          "name": "Residential",
          "slug": "residential"
        },
        "location": {
          "name": "Al Jaddaf",
          "slug": "/dubai/al-jaddaf",
          "type": "neighbourhood"
        },
        "purpose": "for-sale"
      },
      {
        "category": {
          "name": "Residential",
          "slug": "residential"
        },
        "location": {
          "name": "Dubai",
          "slug": "/dubai",
          "type": null
        },
        "purpose": "for-sale"
      },
      {
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "location": {
          "name": "Al Jaddaf",
          "slug": "/dubai/al-jaddaf",
          "type": "neighbourhood"
        },
        "purpose": "for-sale"
      },
      {
        "category": {
          "name": "Apartments",
          "slug": "apartments"
        },
        "location": {
          "name": "Dubai",
          "slug": "/dubai",
          "type": null
        },
        "purpose": "for-sale"
      }
    ]
  }
}, // ... Many other property details
]
```

The scraper extracts comprehensive property data organized into logical categories. Each property record contains over 70 data fields providing complete property information:

**Property Identification Fields:**

- **ID**: Unique property identifier in Bayut's system
- **External ID**: Property reference from external sources
- **Reference Number**: Agent's internal reference code
- **Slug**: URL-friendly property identifier
- **Object ID**: Database object reference

**Basic Property Information:**

- **Title**: Property headline as displayed on listing
- **Description**: Detailed property description from agent
- **Main Description**: Primary marketing description
- **Description Translated**: Multi-language support for descriptions
- **Category**: Property classification (residential, commercial)
- **Type**: Specific property type (villa, apartment, office)
- **Purpose**: Listing purpose (sale, rent)

**Property Specifications:**

- **Area**: Property size in square feet or square meters
- **Rooms**: Number of bedrooms
- **Baths**: Number of bathrooms
- **Is Studio**: Boolean indicating studio apartment
- **Furnishing Status**: Furnished, semi-furnished, or unfurnished
- **Completion Status**: Construction completion status
- **Completion Details**: Specific completion information

**Location Data:**

- **Location**: Detailed address and area information
- **Geography**: Precise geographical coordinates
- **Has Exact Geography**: Accuracy indicator for location data
- **Locations**: Hierarchical location breakdown
- **City Level Score**: Location desirability ranking

**Pricing Information:**

- **Price**: Listed property price
- **Hide Price**: Indicator if price is hidden
- **Payment Plans**: Available payment options
- **Payment Plan Summaries**: Condensed payment information

**Visual Content:**

- **Photos**: Array of property images
- **Photo Count**: Total number of images
- **Cover Photo**: Primary listing image
- **Cover Photo ID**: Unique identifier for main image
- **Videos**: Property video content
- **Video Count**: Number of videos available
- **Panoramas**: 360-degree view content
- **Floor Plans**: Property layout images
- **Has Matching Floor Plans**: Floor plan availability indicator

**Agent and Agency Information:**

- **Agency**: Real estate agency details
- **Agent Ad Stories Count**: Agent's listing count
- **Contact Name**: Primary contact person
- **Phone Number**: Contact phone number
- **Primary Phone Number**: Main contact number
- **Mobile Phone Number**: Mobile contact option
- **Contact Method Availability**: Available contact methods
- **Is Developer**: Indicates if listing is from developer
- **Owner ID**: Property owner identifier
- **User External ID**: External user reference

**Property Features:**

- **Amenities**: Available facilities and features
- **Extra Fields**: Additional property specifications
- **Labels**: Property tags and categories
- **Product**: Listing product type
- **Product Label**: Marketing label for product

**Quality and Verification:**

- **Score**: Property listing quality score
- **Indy Score**: Independent rating metric
- **Verified**: Verification status
- **Verification**: Detailed verification information
- **City Level Score**: Location quality rating

**Administrative Data:**

- **Created At**: Initial listing date
- **Updated At**: Last modification timestamp
- **Touched At**: Last interaction timestamp
- **Approved At**: Listing approval date
- **Reactivated At**: Reactivation timestamp if applicable
- **Active**: Current listing status
- **State**: Property state/condition
- **Availability Status**: Current availability

## Usage Guide

**Step 1: Prepare Your Input**

Collect the Bayut.com property detail URLs you want to scrape. Ensure each URL is a direct link to an individual property page. Organize these URLs in the JSON input format with appropriate proxy settings for your target region.

**Step 2: Configure Proxy Settings**

Use residential proxies from Singapore or UAE for optimal access to Bayut.com. The proxy configuration helps avoid detection and ensures consistent data extraction. Set the retry count based on your accuracy requirements versus processing speed needs.

**Step 3: Execute the Scraper**

Run the scraper with your configured input. The tool will process each URL sequentially, applying retry logic for failed requests. Monitor the progress and check for any URLs that consistently fail extraction.

**Step 4: Process the Output**

The extracted data is returned in structured JSON format, ready for analysis or database import. Each property record contains all available fields, though some may be null if the information isn't available on the source page.

**Best Practices:**

- Batch URLs in reasonable quantities (50-100 per run) for optimal performance
- Use appropriate delays between requests to respect the website's resources
- Regularly update your proxy configuration to maintain access reliability
- Validate extracted data for completeness and accuracy before use

**Common Issues and Solutions:**

- If extraction fails, check that URLs are direct property detail links
- Proxy issues can often be resolved by changing the country setting
- Missing data fields typically indicate the information isn't available on the source page
- Rate limiting can be addressed by reducing concurrent requests or increasing delays

## Benefits and Applications

This Bayut.com scraper delivers significant time savings compared to manual data collection, transforming hours of copy-paste work into minutes of automated extraction. The structured output format enables immediate analysis and integration into existing workflows, databases, or applications.

**Practical Applications:**

Real estate agencies can monitor competitor pricing and property features, while investors use the data for market analysis and investment decision-making. Property management companies leverage the extracted information for portfolio analysis, and researchers access comprehensive datasets for market studies and trend analysis.

**Business Value:**

The scraper enables data-driven decision making in the UAE real estate market by providing access to current market pricing, property features, and availability information. This comprehensive data access supports competitive analysis, market research, and automated property matching for clients.

## Conclusion

The Bayut.com Property Details Scraper provides professional-grade access to UAE's largest real estate database, extracting comprehensive property information efficiently and reliably. With over 70 data fields per property and robust handling of various property types, this tool serves as an essential resource for anyone working with UAE real estate data.

Ready to streamline your property data collection? Start extracting valuable insights from Bayut.com's extensive property database today.

# Related Actors

- [**Bayut.com Property Search Scraper**](https://apify.com/ecomscrape/bayut-property-search-scraper): A specialized data extraction tool engineered to harvest detailed property information from Bayut's dominant Dutch real estate marketplace.

# Your feedback

We are always working to improve Actors' performance. So, if you have any technical feedback about Bayut.com Property Details Scraper or simply found a bug, please create an issue on the Actor's Issues tab in Apify Console.