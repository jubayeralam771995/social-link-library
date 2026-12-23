MY LINK LIBRARY — SUPABASE CLOUD SYNC

এই সংস্করণে Email/Password Login এবং Supabase Cloud Sync যোগ করা হয়েছে।
আপনার Supabase Project URL ও Publishable Key app.js ফাইলে যুক্ত আছে।

ব্যবহার:
1. ZIP Extract করুন।
2. GitHub Repository-তে পুরোনো অ্যাপের ফাইলগুলো নতুন ফাইল দিয়ে Replace করুন।
3. Commit changes করুন এবং GitHub Pages deploy হওয়া পর্যন্ত অপেক্ষা করুন।
4. PC-তে ওয়েবসাইট খুলে Create account দিয়ে Email ও কমপক্ষে ৬ অক্ষরের Password দিন।
5. Email verification চালু থাকলে Inbox থেকে verify করুন, তারপর Login করুন।
6. PC-র পুরোনো IndexedDB লিংক Login করার পর Cloud-এ Sync হবে।
7. Mobile-এ একই URL খুলে একই Email/Password দিয়ে Login করুন।
8. Offline অবস্থায় লোকাল ডেটা কাজ করবে; অনলাইনে এলে Sync Now বা স্বয়ংক্রিয় Sync হবে।

গুরুত্বপূর্ণ:
- PC-র Backup JSON ফাইল আলাদা করে নিরাপদে রাখুন।
- Supabase Database Password বা sb_secret key কখনো app.js-এ দেবেন না।
- Publishable key frontend-এ রাখা স্বাভাবিক; নিরাপত্তা RLS policy-র উপর নির্ভর করে।
- একই সময়ে একাধিক ডিভাইসে একই রেকর্ড সম্পাদনা করলে সর্বশেষ updated timestamp অনুযায়ী পরিবর্তন বেছে নেওয়া হয়।
- এই সংস্করণে Sync ব্যবহার করতে ইন্টারনেট সংযোগ ও Supabase Auth account প্রয়োজন।
