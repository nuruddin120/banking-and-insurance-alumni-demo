# Banking & Insurance — Alumni Society

Department of Banking & Insurance-এর জন্য একটি স্ট্যাটিক অ্যালামনাই ওয়েবসাইট।
সম্পূর্ণ সাইটটি একটিমাত্র `index.html` ফাইলে আছে — কোনো build, ফ্রেমওয়ার্ক বা dependency লাগে না।

---

## ফাইলগুলো

| ফাইল | কাজ |
|------|------|
| `index.html` | পুরো ওয়েবসাইট (HTML + CSS + JS, সব একসাথে) |
| `vercel.json` | স্ট্যাটিক সাইটের কনফিগ (clean URLs) |
| `.gitignore` | Git-এ যা push হবে না |

---

## GitHub-এর মাধ্যমে Vercel-এ ডেপ্লয় (সবচেয়ে সহজ উপায়)

### ধাপ ১ — GitHub-এ রিপো তৈরি
1. [github.com](https://github.com) → **New repository**
2. একটি নাম দিন, যেমন `bi-alumni`
3. **Create repository** ক্লিক করুন (README যোগ করবেন না)

### ধাপ ২ — ফাইল আপলোড
সহজ উপায় (টার্মিনাল ছাড়া): নতুন রিপোর পেজে **"uploading an existing file"** লিংকে ক্লিক করে এই ফোল্ডারের সব ফাইল (`index.html`, `vercel.json`, `.gitignore`) টেনে ছেড়ে দিন → **Commit changes**।

অথবা টার্মিনাল দিয়ে:
```bash
git init
git add .
git commit -m "Initial commit: B&I alumni site"
git branch -M main
git remote add origin https://github.com/<your-username>/bi-alumni.git
git push -u origin main
```

### ধাপ ৩ — Vercel-এ কানেক্ট
1. [vercel.com](https://vercel.com) → GitHub দিয়ে সাইন ইন
2. **Add New → Project**
3. আপনার `bi-alumni` রিপো **Import** করুন
4. Framework Preset: **Other** (অটো ডিটেক্ট হবে), Build Command ও Output ফাঁকা রাখুন
5. **Deploy** ক্লিক করুন

কয়েক সেকেন্ডের মধ্যে একটি লাইভ লিংক পাবেন, যেমন:
`https://bi-alumni.vercel.app`

> এরপর থেকে GitHub-এ যেকোনো পরিবর্তন push করলেই Vercel নিজে থেকে আবার ডেপ্লয় করবে।

---

## কাস্টম ডোমেইন (ঐচ্ছিক)
Vercel প্রজেক্ট → **Settings → Domains** → আপনার ডোমেইন যোগ করে DNS সেট করুন।

---

## যা বদলাতে হবে (গুরুত্বপূর্ণ)
সাইটের সব তথ্য এখন **নমুনা (placeholder)** — `index.html` খুলে এডিট করুন:
- ইউনিভার্সিটি/ডিপার্টমেন্টের নাম ও প্রতিষ্ঠার সাল (`Established 1989`, footer)
- লোগো/সিল (`<svg class="seal">` — এখন "B&I" লেখা)
- পরিসংখ্যান, ইভেন্ট, অ্যালামনাই স্পটলাইট ও ডিরেক্টরির ডেটা (`const DATA = [...]`)
- যোগাযোগের ইমেইল (`alumni@banking-insurance.example.edu`)

> ফর্ম ও নিউজলেটার এখন শুধু ফ্রন্টএন্ড ডেমো — আসল submission-এর জন্য একটি ব্যাকএন্ড বা ফর্ম সার্ভিস (যেমন Formspree) যুক্ত করতে হবে।
