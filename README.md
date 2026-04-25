# ExamAI — দৈনিক পরীক্ষা প্ল্যাটফর্ম

BCS ও ব্যাংক জব প্রস্তুতির জন্য দৈনিক MCQ পরীক্ষা প্ল্যাটফর্ম।

---

## 🚀 Deploy করার ধাপ (১৫ মিনিট)

### ধাপ ১ — GitHub এ আপলোড

1. **github.com** এ যান → Sign Up (বিনামূল্যে)
2. **New Repository** → নাম: `exam-platform` → Public → Create
3. **"uploading an existing file"** ক্লিক করুন
4. এই সব ফাইল আপলোড করুন → **Commit changes**

### ধাপ ২ — Supabase সেটআপ

1. **supabase.com** → Sign Up → New Project
   - নাম: `exam-platform`
   - Region: Southeast Asia (Singapore)
2. **SQL Editor** → `database/schema.sql` ফাইলের কোড পেস্ট → **Run**
3. **Storage** → New Bucket → নাম: `reading-materials` → Public: ✅ ON
4. **Settings → API** থেকে কপি করুন:
   - `Project URL`
   - `anon public key`

### ধাপ ৩ — Vercel Deploy

1. **vercel.com** → Sign Up with GitHub (বিনামূল্যে)
2. **Add New Project** → আপনার `exam-platform` repo সিলেক্ট
3. **Environment Variables** যোগ করুন:
   ```
   NEXT_PUBLIC_SUPABASE_URL      = আপনার Supabase URL
   NEXT_PUBLIC_SUPABASE_ANON_KEY = আপনার anon key
   ANTHROPIC_API_KEY             = আপনার Anthropic API key
   ADMIN_SECRET_KEY              = আপনার পছন্দের পাসওয়ার্ড
   ```
4. **Deploy** চাপুন → ৩ মিনিটে লাইভ!

### ধাপ ৪ — Anthropic API Key

1. **platform.anthropic.com** → Sign Up
2. **API Keys** → Create Key → কপি করুন
3. Vercel Environment Variables এ যোগ করুন

---

## 📱 URL সমূহ

| পেজ | URL |
|-----|-----|
| পরীক্ষার্থী | `yourdomain.vercel.app/student` |
| অ্যাডমিন প্যানেল | `yourdomain.vercel.app/admin` |

---

## 📁 প্রজেক্ট স্ট্রাকচার

```
exam-platform/
├── src/
│   ├── app/
│   │   ├── layout.js          ← মূল layout
│   │   ├── page.js            ← /student এ redirect
│   │   ├── student/page.js    ← পরীক্ষার্থীর UI
│   │   ├── admin/page.js      ← অ্যাডমিন প্যানেল
│   │   └── api/
│   │       └── ai-generate/   ← AI প্রশ্ন তৈরির API
│   ├── components/
│   │   ├── AdminPanel.jsx     ← অ্যাডমিন প্যানেল কম্পোনেন্ট
│   │   └── StudentApp.jsx     ← স্টুডেন্ট অ্যাপ কম্পোনেন্ট
│   └── lib/
│       └── supabase.js        ← Database helper functions
├── database/
│   └── schema.sql             ← সম্পূর্ণ ডেটাবেজ স্কিমা
├── public/
│   ├── manifest.json          ← PWA manifest
│   ├── icon-192.png           ← App icon
│   └── icon-512.png           ← App icon
├── .env.local.example         ← Environment variables template
├── next.config.js
└── package.json
```

---

## ✨ ফিচার সমূহ

### পরীক্ষার্থী (Student)
- ✅ দৈনিক পরীক্ষা (রাত ১০টা — ১১টা)
- ✅ বিষয় পছন্দ করে পরীক্ষা দেওয়া
- ✅ পরীক্ষা শেষে ব্যাখ্যাসহ রিভিউ
- ✅ লিডারবোর্ড (লাইভ কাউন্টডাউন সহ)
- ✅ Archaic (পূর্বের সব পরীক্ষা)
- ✅ সাম্প্রতিক মাসিক পরীক্ষা
- ✅ Reading Material (PDF)

### অ্যাডমিন
- ✅ পরীক্ষা তৈরি ও পরিচালনা
- ✅ প্রশ্নব্যাংক (ম্যানুয়াল + AI)
- ✅ সিলেবাস ম্যানেজমেন্ট
- ✅ Reading Material আপলোড
- ✅ সাম্প্রতিক মাসিক পরীক্ষা
- ✅ পরীক্ষার্থী ও রেজাল্ট ম্যানেজমেন্ট
- ✅ সাবস্ক্রিপশন ম্যানেজমেন্ট

---

## 💰 সাবস্ক্রিপশন প্ল্যান

| প্ল্যান | মূল্য |
|---------|-------|
| মাসিক | ১৯৯ টাকা |
| ৩ মাসিক | ৪৯৯ টাকা |
| বার্ষিক | ১৪৯৯ টাকা |

---

## 🆘 সাহায্য দরকার?

কোনো সমস্যা হলে Claude AI কে জিজ্ঞেস করুন।
