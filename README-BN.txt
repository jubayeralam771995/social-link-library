MY LINK LIBRARY — PWA

ব্যবহার:
1. ZIP ফাইল Extract করুন।
2. PWA install করার জন্য HTTPS-এ হোস্ট করতে হবে (যেমন GitHub Pages / Netlify) অথবা localhost থেকে চালাতে হবে। শুধু index.html-এ double-click করলে Install ও Offline Service Worker কাজ করবে না।
3. Chrome-এ হোস্ট করা URL খুলুন → Install app / Add to Home Screen চাপুন।
4. প্রথমবার অনলাইনে খুলে অ্যাপ লোড হতে দিন। এরপর অ্যাপটি Offline-এও চলবে।

ডেটা কোথায় থাকবে:
- লিংক ও ক্যাটাগরি Chrome-এর IndexedDB-তে এই ডিভাইস/ব্রাউজারেই থাকে।
- এটি ফোনের সাধারণ File Manager-এ আলাদা ফাইল হিসেবে নিজে থেকে জমা হয় না।
- Chrome-এর site data clear করলে ডেটা মুছে যেতে পারে। তাই নিয়মিত Backup Export করে JSON ফাইল নিরাপদে রাখুন।
- অন্য ফোনে নিতে Backup Export করে নতুন ডিভাইসে Backup Import করুন।

ফিচার:
- Channel, Page, Group, Video, Post, Profile, Other
- Category ও Subcategory create/rename/delete
- Search, Category/Platform/Type filter, Favorite, sorting
- Notes, edit, permanent delete with confirmation
- Duplicate URL warning
- JSON backup export/import
- Light/Dark theme
- Offline-ready PWA

নোট:
- অ্যাপের ফাইলগুলো static web app। PWA install-এর জন্য HTTPS hosting প্রয়োজন।
- Category delete করলে ওই category-র সব saved link-ও confirmation-এর পর delete হয়।
- Added Date ও Tags ফিচার রাখা হয়নি, ব্যবহারকারীর অনুরোধ অনুযায়ী।
