# 🚩 সম্প্রীতি খেলাঘর আসর — অফিসিয়াল ওয়েবসাইট

**কেন্দ্রীয় খেলাঘর আসর-এর অন্তর্ভুক্ত ঢাকা মহানগর দক্ষিণ শাখা**

মুক্তিযুদ্ধের চেতনায় নতুন প্রজন্ম গড়ে তোলো — শিশু-কিশোরদের সুস্থ দেহ ও মন গঠনে নিবেদিত স্বেচ্ছাসেবী, অসাম্প্রদায়িক সংগঠন।

---

## 📁 ফাইল কাঠামো

```
sampriti-khelaghor/
├── index.html          ← মূল ওয়েবসাইট (প্রচ্ছদ)
├── admin.html          ← অ্যাডমিন প্যানেল
├── css/style.css       ← সম্পূর্ণ ডিজাইন (Nikosh ফন্টসহ)
├── js/
│   ├── firebase-config.js  ← ⚠️ আপনার Firebase তথ্য এখানে বসাবেন
│   ├── main.js             ← সাইটের লজিক (কাউন্টার, ফরম, কুইজ ইত্যাদি)
│   └── admin.js            ← অ্যাডমিন প্যানেলের লজিক
├── assets/
│   ├── logo.jpg            ← সংগঠনের লোগো
│   ├── fonts/Nikosh.ttf    ← বাংলা ফন্ট (বান্ডেলড)
│   └── img/                ← ওয়েবসাইটের ছবি (৭টি)
├── firestore.rules     ← Firebase ডেটাবেজ সিকিউরিটি রুলস
└── README.md           ← এই ফাইল
```

---

## ✨ যা যা আছে

| ফিচার | বিবরণ |
|---|---|
| 🎨 সম্পূর্ণ বাংলা ডিজাইন | Nikosh + BN Avro ফন্ট, মোবাইল-ফ্রেন্ডলি |
| 👀 ভিজিটর কাউন্টার | Firebase Firestore-এ লাইভ কাউন্ট (অফলাইন ফলব্যাকসহ) |
| 📝 সদস্য নিবন্ধন ফরম | লাইভ ডিজিটাল আইডি কার্ড প্রিভিউ |
| 📖 "আমন্ত্রণ" সাময়িকী | লেখা জমা ফরম (editor.amontronbd@gmail.com) |
| 💬 মতামত সিস্টেম | ভিজিটরদের মন্তব্য লাইভ দেখা যায় |
| 📢 নোটিশ বোর্ড | অ্যাডমিন প্যানেল থেকে নোটিশ যোগ/মুছা যায় |
| 🧠 কুইজ কর্নার | শিশুদের জন্য ইন্টারেক্টিভ কুইজ |
| ⏳ কাউন্টডাউন | ২১শে ফেব্রুয়ারি সহ উপলক্ষের কাউন্টডাউন |
| 🖼️ চিত্রশালা | ফিল্টার ও লাইটবক্সসহ |
| 🛠️ অ্যাডমিন প্যানেল | লগইন, আবেদন দেখা, CSV ডাউনলোড, নোটিশ ম্যানেজ |
| 🌐 সোশ্যাল লিংক | ইউটিউব, ফেসবুক পেইজ/গ্রুপ, হোয়াটসঅ্যাপ |

---

## 👀 দ্রুত দেখার উপায়

**`sampriti-khelaghor-website.html`** — এই একটি ফাইলেই পুরো ওয়েবসাইট (ছবি, ফন্ট, আইকন সব ভেতরেই)।
যেকোনো ব্রাউজারে ডাবল-ক্লিক করলেই সাইট দেখা যাবে, ইন্টারনেট ছাড়াও চলবে।
GitHub-এ আপলোড করবেন **`sampriti-khelaghor` ফোল্ডারের ভেতরের ফাইলগুলো** (নিচের কাঠামো অনুযায়ী)।

---

## 🚀 ধাপ ১: GitHub-এ ওয়েবসাইট আপলোড (GitHub Pages)

1. আপনার GitHub সংগঠনে যান: `github.com/sampritikhelaghorasor-op`
2. **New Repository** তৈরি করুন — নাম দিন: `website` (বা যেকোনো নাম)
3. এই ফোল্ডারের **সব ফাইল** আপলোড করুন (Git জানলে `git push` করুন):

```bash
cd sampriti-khelaghor
git init
git add .
git commit -m "সম্প্রীতি খেলাঘর আসর ওয়েবসাইট"
git branch -M main
git remote add origin https://github.com/sampritikhelaghorasor-op/website.git
git push -u origin main
```

4. রিপোজিটরির **Settings → Pages** এ যান
5. **Source: Deploy from a branch** → Branch: `main` / `/ (root)` → **Save**
6. কিছুক্ষণ পর সাইট লাইভ হবে:
   👉 `https://sampritikhelaghorasor-op.github.io/website/`

> 💡 সাইটটি সরাসরি `sampritikhelaghorasor-op.github.io` লিংকে চাইলে রিপোরির নাম ঠিক `sampritikhelaghorasor-op.github.io` রাখুন।

---

## 🔥 ধাপ ২: Firebase সেটআপ (ব্যাকএন্ড)

আপনার Firebase প্রজেক্ট: `sampriti-khelaghor-asor`

### ২.১ ওয়েব অ্যাপ যুক্ত করুন
1. [Firebase Console](https://console.firebase.google.com/project/sampriti-khelaghor-asor/overview) এ যান
2. ⚙️ **Project Settings → General → Your apps** → **</> Web** আইকনে ক্লিক করুন
3. অ্যাপের নাম দিন (যেমন: `website`) → **Register**
4. যে কোড দেখাবে সেখানের `firebaseConfig` এর মানগুলো কপি করুন

### ২.২ কনফিগ বসান
`js/firebase-config.js` ফাইলে গিয়ে নিচের জায়গাগুলো বদলান:

```js
window.SKA_FIREBASE_CONFIG = {
    apiKey: "AIzaSy...আপনার-আসল-কী...",
    authDomain: "sampriti-khelaghor-asor.firebaseapp.com",
    projectId: "sampriti-khelaghor-asor",
    storageBucket: "sampriti-khelaghor-asor.appspot.com",
    messagingSenderId: "1234567890",
    appId: "1:1234567890:web:abcdef..."   ← আসল appId বসান
};
```

### ২.৩ Firestore ডেটাবেজ চালু করুন
1. Console → **Firestore Database → Create database**
2. **Production mode** নির্বাচন করুন → লোকেশন: `asia-south1` (মুম্বাই — বাংলাদেশের নিকটতম)
3. **Rules** ট্যাবে গিয়ে `firestore.rules` ফাইলের সব কোড পেস্ট করে **Publish** করুন

### ২.৪ অ্যাডমিন ইউজার তৈরি করুন
1. Console → **Authentication → Get started → Email/Password → Enable → Save**
2. **Users → Add user** → অ্যাডমিন ইমেইল ও পাসওয়ার্ড দিয়ে তৈরি করুন

**সেটাই!** এবার `admin.html` এ গিয়ে সেই ইমেইল-পাসওয়ার্ড দিয়ে লগইন করলেই সব আবেদন দেখা যাবে।

---

## 🛠️ সহজে যা বদলাতে পারেন

| যা বদলাবেন | কোথায় |
|---|---|
| কমিটির নাম/পদবী | `index.html` → `id="committee"` সেকশন |
| সময়সূচী | `index.html` → `id="schedule"` সেকশন |
| নোটিশ | অ্যাডমিন প্যানেল → নোটিশ বোর্ড (কোড ছোঁয়ার দরকার নেই) |
| ছবি | `assets/img/` ফোল্ডারে নতুন ছবি দিন (একই নামে রাখলে স্বয়ংক্রিয় বদলে যাবে) |
| লোগো | `assets/logo.jpg` ফাইলটি বদলান |
| ফন্ট | `assets/fonts/` ফোল্ডারে BN Avro TTF দিলে সেটাও কাজ করবে |
| সোশ্যাল লিংক | `index.html`-এ `href` বদলান |

---

## 📱 সোশ্যাল মিডিয়া

- 📘 ফেসবুক পেইজ: https://www.facebook.com/share/19s8X4Sxzu/
- 👥 ফেসবুক গ্রুপ: https://www.facebook.com/share/g/1981W7HeGY/
- 💬 হোয়াটসঅ্যাপ গ্রুপ: https://chat.whatsapp.com/ESvFp8FE8Ma8izI768Hae9
- ▶️ ইউটিউব: https://www.youtube.com/channel/UCo91sKB7chMRhCUHDpCrESQ
- ✉️ ইমেইল: sampritikhelaghorasor@gmail.com
- 📖 সাময়িকী "আমন্ত্রণ": editor.amontronbd@gmail.com

---

## ⚙️ প্রযুক্তি

- **ফ্রন্টএন্ড:** HTML5, CSS3, Vanilla JavaScript (কোনো বিল্ড প্রসেস লাগে না)
- **ফন্ট:** Nikosh (বান্ডেলড) + BN Avro (local) + Hind Siliguri (Google Fonts fallback)
- **ব্যাকএন্ড:** Firebase Firestore (ডেটাবেজ) + Firebase Auth (অ্যাডমিন লগইন)
- **হোস্টিং:** GitHub Pages (সম্পূর্ণ ফ্রি)
- **আইকন:** Font Awesome 6

> Firebase সংযুক্ত না করলেও সাইট পুরোপুরি চলবে — তখন তথ্য ব্রাউজারে সংরক্ষিত হবে এবং অ্যাডমিন প্যানেল ডেমো মোডে কাজ করবে।

---

সম্প্রীতি খেলাঘর আসর — মিডিয়া সেল 🕊️
**পাড়ায় পাড়ায় খেলাঘর হোক!**
