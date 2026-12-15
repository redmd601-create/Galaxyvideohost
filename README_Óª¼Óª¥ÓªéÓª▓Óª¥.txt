==== মিডিয়া হোস্ট (GitHub + Vercel) — সেটআপ গাইড ====

ফাইলগুলো GitHub এ থাকবে না। ছবি/ভিডিও জমা হবে Vercel Blob এ, GitHub এ থাকবে শুধু ওয়েবসাইটের কোড।

ধাপ ১: ZIP আনজিপ করুন (GitHub এর ওয়েবে আপলোডে ZIP আনজিপ হয় না)।
ধাপ ২: github.com এ নতুন Repository বানান → "uploading an existing file" → আনজিপ করা সব ফাইল/ফোল্ডার
        (api, public, package.json, vercel.json) টেনে ছেড়ে দিন → Commit করুন।
        (ফোনে সমস্যা হলে ব্রাউজারে "Desktop site" চালু করুন)
ধাপ ৩: vercel.com → Add New → Project → GitHub থেকে ওই Repository Import করুন।
        Framework Preset = Other (কিছু বদলাবেন না) → Deploy।
ধাপ ৪: Vercel প্রজেক্ট → Storage → Create → Blob → Access = PUBLIC বাছাই করুন → প্রজেক্টে Connect করুন।
        (এতে BLOB_READ_WRITE_TOKEN নিজে থেকে যুক্ত হয়ে যাবে)
ধাপ ৫: Settings → Environment Variables এ যোগ করুন:
        ADMIN_PASSWORD = আপনার পাসওয়ার্ড          (বাধ্যতামূলক)
        SESSION_SECRET = যেকোনো লম্বা এলোমেলো লেখা  (ভালো, ঐচ্ছিক)
        API_KEY        = অ্যাপের জন্য গোপন কী      (ঐচ্ছিক)
        PUBLIC_FEED    = true                      (ঐচ্ছিক: ফিড সবার জন্য খোলা)
ধাপ ৬: Deployments → সর্বশেষটায় Redeploy। তারপর সাইট খুলে পাসওয়ার্ড দিয়ে লগইন করে আপলোড করুন।

লিংক:
  • মূল লিংক (প্লে + ডাউনলোড দুটোই): https://xxxx.public.blob.vercel-storage.com/নাম.mp4
    — সরাসরি Vercel CDN থেকে আসে, Range সাপোর্ট আছে (যতটুকু লোড ততটুকু প্লে, সিক চলে),
      কোনো ব্রাউজার-চেক নেই, তাই অ্যাপের সার্ভার/ডাউনলোডারও ধরতে পারার কথা।
  • শেয়ার পেজ  : /watch/নাম.mp4   (Facebook/Telegram/WhatsApp ভিডিও চিনে প্রিভিউ দেয়)
  • এম্বেড      : /embed/নাম.mp4   (iframe)      • oEmbed: /api/oembed
  • তথ্য JSON   : /info/নাম.mp4
  • ফিড         : /feed/json   /feed/rss   /feed/m3u   (?type=video&limit=50)
  • ডিলিট লিংক  : গোপন লিংক, কনফার্ম পেজ আসে
  • ওয়েবসাইটে SDK: <script src="https://সাইট.vercel.app/player.js"></script>
                    <video data-mediahost="নাম.mp4" controls></video>

অ্যাপের API (হেডারে X-API-Key):
  GET  /api/list        POST /api/delete  {"name":"নাম.mp4"}

সতর্কতা:
  • ফ্রি Vercel Blob আনলিমিটেড নয়। আমার দেখা ডকুমেন্টেশন অনুযায়ী Hobby প্ল্যানে মোটামুটি ১ GB স্টোরেজ ও ১০ GB ট্রান্সফার/মাস,
    সীমা শেষ হলে আর সার্ভ হয় না। সঠিক সীমা Vercel ড্যাশবোর্ডের Usage পেজে দেখুন।
  • Vercel Hobby শুধু ব্যক্তিগত/অব্যবসায়িক কাজের জন্য।
  • বেশি জায়গা লাগলে Cloudflare R2 (প্রায় ১০ GB ফ্রি, ট্রান্সফার ফ্রি) যোগ করা যায়।
  • আপলোডে ফাইলের নাম ইংরেজি অক্ষরে বদলে যায় (বাংলা নাম থাকে না) এবং শেষে এলোমেলো কোড যুক্ত হয়।
  • ব্রাউজার আপলোডের জন্য ইন্টারনেট থেকে esm.sh লাইব্রেরি লোড হয় (কোনো সেটআপ লাগে না)।
