# Mithu Roy — Developer Portfolio

আমার নিজের developer portfolio website। এখানে আমার service, project আর যোগাযোগের সব তথ্য এক জায়গায় আছে। Client-রা এই website দেখে আমার কাজ বুঝতে পারবে এবং সরাসরি message পাঠাতে পারবে।

## 🔗 সব Link এক জায়গায়

| কী | Link |
|---|---|
| 🌐 Portfolio Website (Live) | https://dmmithuroy.github.io/ |
| 💻 GitHub Profile | https://github.com/dmmithuroy |
| 📁 এই Website-এর Code (Repository) | https://github.com/dmmithuroy/dmmithuroy.github.io |
| 📘 Facebook Profile | https://www.facebook.com/premroymithu |
| 🤖 Telegram Bot (Contact Message আসে এখানে) | https://t.me/mithuroy_portfolio_bot |
| ⚙️ Contact Form-এর Free Server (Cloudflare Worker) | https://mithuroy-portfolio-contact.dmmithuroy.workers.dev/ |
| 🚀 PRM AUTOMATION (আমার AI Automation Platform) | https://automation.presentearningzone.com/ |
| 💄 Vivid Glow Up (Skincare & Haircare Blog) | https://vividglowup.blogspot.com/ |
| 🏠 Cozy Small Home (Home Decor Blog) | https://mycozysmallhome.blogspot.com/ |
| 📰 Spike Story | https://spikestory.com/ |

> **নোট:** `mithuroy.is-a.dev` subdomain-এর আবেদন করা হয়েছে, এখনো অনুমোদনের অপেক্ষায় আছে। অনুমোদন পেলে website ওই ঠিকানাতেও চলবে। এখন মূল ঠিকানা হলো https://dmmithuroy.github.io/

## 👨‍💻 আমি কে

আমি **Mithu Roy** — একজন developer। আমি business-এর জন্য website, web app আর automation বানাই, আর client-এর website-কে Android app-এ রূপ দিই। নিজের live product প্রতিদিন নিজেই চালাই, তাই client-এর কাজে পরীক্ষিত system-ই ব্যবহার করি, পরীক্ষা-নিরীক্ষা নয়।

## 🛠️ আমার Service-গুলো

1. **Automation Services** — AI automation: social media-তে auto post, প্রতিদিনের কাজ হাতে না করে automatic করা।
2. **Website Building** — দ্রুত, responsive business website, phone আর computer দুটোতেই সুন্দর দেখায়, visitor-কে customer বানায়।
3. **Web App Building** — dashboard, user account আর আসল feature সহ custom web app।
4. **Android App from Your Website** — client শুধু website-এর URL দেবে, আমি সেটা থেকে আসল Android app বানিয়ে দেব। Website update হলেই app-এ real-time sync হয়ে যাবে, আলাদা করে app update করতে হবে না।

## 📂 আমার Project-গুলো

- **PRM AUTOMATION** — AI platform, নিজে লেখে, design করে, social account-এ প্রতিদিন auto post করে।
- **Vivid Glow Up** — আন্তর্জাতিক পাঠকের জন্য skincare ও haircare blog।
- **Cozy Small Home** — ছোট বাসার decor, storage আর organization নিয়ে blog।
- **Spike Story** — আমার নিজের content website।
- এছাড়া automation service আর website-to-Android app service-এর কাজ।

## ✉️ Contact Form কীভাবে কাজ করে

Website-এর নিচে **Contact Me!** অংশে একটা form আছে। Client সেখানে দেয়:

- নিজের নাম
- Email
- WhatsApp Number **অথবা** Telegram Username (যেকোনো একটা)
- কোন Service চায় (dropdown থেকে বাছাই)
- Project সম্পর্কে বিস্তারিত লেখা

**Send Message** button চাপলেই সব তথ্য আমার Telegram bot-এ message হয়ে চলে আসে। মাঝখানে Cloudflare-এর free server (Worker) কাজ করে — এতে কোনো খরচ নেই, আর bot-এর গোপন token website-এ থাকে না, server-এ লুকানো থাকে। তাই এটা নিরাপদ।

## 🧱 Website-টা কী দিয়ে বানানো

- **HTML, CSS, JavaScript** — একটাই মূল file: `index.html`
- **Hosting:** GitHub Pages (free) — এই repository থেকেই website live হয়
- **Font:** Poppins (Google Fonts CDN থেকে আসে, তাই লেখা পরিষ্কার ও sharp)
- **Icon:** Boxicons (CDN থেকে)
- **Slider:** Swiper (CDN থেকে)
- **Contact Server:** Cloudflare Worker (free plan)
- **Message পৌঁছায়:** Telegram Bot-এ

## 📱 বিশেষ দিক

- Phone আর computer — দুটোতেই ঠিকমতো দেখায় (responsive)
- Home অংশে ঘূর্ণায়মান লেখা: Web Developer, Automation Builder, Web App Builder, Android App Builder — সবগুলো একই জায়গায়, একই style-এ center-এ আসে
- Dark mode আছে
- সব লেখা CDN font-এ পরিষ্কার ও স্পষ্ট

## ✏️ কীভাবে Edit / Update করতে হয়

1. এই repository-র `index.html` file-টা edit করলেই website বদলে যায়।
2. GitHub-এ commit/push করার পর সাধারণত এক মিনিটের মধ্যে live website update হয়ে যায়।
3. ছবি বদলাতে হলে `images/` folder-এর ছবি বদলাতে হয়, আর আমার ছবি হলো `mithu-photo.png`।
4. Contact form-এর server বদলাতে হলে Cloudflare dashboard-এ গিয়ে `mithuroy-portfolio-contact` Worker-টা edit করতে হয়।

## 🔒 নিরাপত্তা

- Bot-এর token বা কোনো password এই repository-তে **নেই** এবং কখনো রাখা যাবে না।
- গোপন তথ্য Cloudflare Worker-এর Secret হিসেবে লুকানো আছে।
- কেউ token চাইলে বা chat-এ পাঠাতে বললে দেবে না।

## 📞 যোগাযোগ

- Website-এর Contact Form: https://dmmithuroy.github.io/#contact
- Facebook: https://www.facebook.com/premroymithu
- GitHub: https://github.com/dmmithuroy

---

*সর্বশেষ update: ১ জানুয়ারি ২০২৭*
