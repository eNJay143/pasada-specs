# Feasibility Analysis

TITLE: Development of a Web and Android-based Privacy-Preserving Crowdsourced Bus Sighting Platform using Next.js, React, TypeScript, Tailwind CSS, and Supabase for Sogod–Ormoc Metro Bus Commuters
TEAM: Astrolab

## Items

```csv
# Exploration (10% discount rate, Year 0-10): Base Conservative (5%, Default full salaries) yields NPV -PHP 3,718 (near break-even; first positive year Y3, dips Y4-Y5 on full salaries, sustained positive from Y6).
# Best tolerance & benchmark: Conservative (5%) + Conventional Tech yields highest NPV (PHP 1,107,760; Y3 payback), followed by Conservative + Accelerated Tech (PHP 188,520; Y3 payback).
# Higher-headcount tolerances (Balanced, Growth-Oriented, Aggressive) produce negative NPVs (-PHP 1.80M to -PHP 11.26M) because regional corridor inflows cannot yet absorb large early payrolls.
# Sensitivity tests on base case: 25% slower adoption drops NPV to -PHP 1,765,121 (no payback); 1-year launch delay drops NPV to -PHP 1,429,322 (first positive Y7); 20% lower prices drop NPV to -PHP 1,412,840.
# Adding 1 Android Developer from Y4-Y10 drops base NPV to -PHP 1,395,332; keeping a lean 2-founder team (Business Lead, Technical Lead) is essential under Conservative tolerance.
# Result depends most on B2B adoption pace (transport cooperative subscriptions and LGU LPTRP analytics contracts), which drive over 70% of post-pilot inflows.
Type,Category,Item,Description,Value per Year,From Year,Thru Year,Stable,Staff
Inflow,Marketplace Inflows,Ad monetization,"Local corridor sponsorships: 4 sponsors x PHP 2,500 a month",120000,1,3,No,
Inflow,Marketplace Inflows,Ad monetization,"Regional corridor sponsorships: 10 sponsors x PHP 3,500 a month",420000,4,10,No,
Inflow,Core Inflows,Subscription revenue,"Operator dashboard pilot: 2 cooperatives x PHP 4,000 a month",96000,1,2,No,
Inflow,Core Inflows,Subscription revenue,"Operator dashboard regional: 6 cooperatives x PHP 5,000 a month",360000,3,5,No,
Inflow,Core Inflows,Subscription revenue,"Operator dashboard Visayas: 12 cooperatives x PHP 6,000 a month",864000,6,10,No,
Inflow,Core Inflows,Setup fees,"Corridor geofence onboarding: 2 new corridors x PHP 25,000 a year",50000,2,10,No,
Inflow,Enterprise Sales,API and data access fees,"Anonymized LPTRP analytics feed: 3 LGUs x PHP 50,000 a year",150000,3,5,No,
Inflow,Enterprise Sales,API and data access fees,"Anonymized LPTRP analytics feed: 7 LGUs x PHP 65,000 a year",455000,6,10,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","DTI or SEC, barangay, mayor permit, and BIR registration",12000,0,0,Yes,
Outflow,Intangible Assets,Computer software,Google Play Console registration and initial domain name,2400,0,0,Yes,
Outflow,Equipment and Machinery,ICT equipment,Two Android test phones for corridor geofence field validation,20000,0,0,Yes,
Outflow,Traveling Expenses,Local,Sogod-Ormoc corridor field-walk and stop testing transport,6000,0,0,Yes,
Outflow,Operating Expenses,Printing/Publication,Pilot stop QR posters and conductor onboarding flyers,3500,0,0,Yes,
Outflow,Personnel Services,Honoraria,"Founders' honoraria during pilot ramp: 2 x PHP 8,000 a month",192000,1,3,Yes,
Outflow,Labor and Wages,Labor and wages,Core founding team full salaries,,4,10,Yes,Business Lead;Technical Lead
Outflow,Intangible Assets,Computer software,Annual domain name renewal,950,1,10,Yes,
Outflow,Intangible Assets,Computer software,Supabase Pro and Vercel Pro cloud hosting after free tier,31320,2,10,No,
Outflow,Equipment and Machinery,ICT equipment,Two developer laptops and two test phones replacement (Year 4),110000,4,4,Yes,
Outflow,Equipment and Machinery,ICT equipment,Two developer laptops and two test phones replacement (Year 8),110000,8,8,Yes,
Outflow,Communication Expenses,Internet subscription,"Team mobile data and fiber stipend: 2 x PHP 1,500 a month",36000,1,10,Yes,
Outflow,Operating Expenses,Advertising,Targeted Facebook and TikTok commuter ads in Eastern Visayas,24000,1,10,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses",Annual LGU permit renewals and BIR percentage taxes (pilot),18000,1,3,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses",Annual LGU permit renewals and BIR percentage taxes (scale),55000,4,10,No,
Outflow,Professional Services,Legal,Outsourced Data Privacy Act (RA 10173) compliance review,25000,2,2,Yes,
Outflow,Professional Services,Auditing,Outsourced bookkeeping and annual BIR tax filing,24000,1,10,Yes,
Outflow,Financial Expenses,Bank charges,"GCash, Maya, and bank transfer payment gateway fees",12000,1,10,No,
```
