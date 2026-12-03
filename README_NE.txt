# SAGAR AI VIDEO STUDIO

## मोबाइलबाट चलाउने
1. ZIP extract गर्नुहोस्।
2. Replit मा नयाँ **Node.js** project खोल्नुहोस्।
3. यी सबै files upload गर्नुहोस् (`public` folder सहित)।
4. Shell मा `npm install` चलाउनुहोस्।
5. `npm start` चलाउनुहोस् र देखिएको web preview खोल्नुहोस्।

## महत्वपूर्ण
यो project मा mobile-first frontend र Express backend तयार छ। `/api/status` ले backend जाँच गर्छ र `/api/video` ले request validate गर्छ। **अहिले वास्तविक AI video generation जोडिएको छैन।** त्यसका लागि छुट्टै AI video provider/model, API access र provider-specific adapter चाहिन्छ। 1080p/4K विकल्प UI मा छन्; वास्तविक output resolution model ले समर्थन गरेकोमा निर्भर हुन्छ।

API keys कहिल्यै `public/` भित्र वा frontend JavaScript मा नराख्नुहोस्। Server-side environment secrets प्रयोग गर्नुहोस्। अरूको आवाज/फोटो प्रयोग गर्दा अनुमति लिनुहोस्।
