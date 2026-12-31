<div align="center">

# ভোটার অনুসন্ধান

### ভোটার অনুসন্ধান – Voter Search & Print

**ভোটার রেকর্ড খোঁজা, বাংলা PDF থেকে তথ্য তোলা, ডকুমেন্ট তৈরি, প্রিন্ট আর নিরাপদ ব্যাকআপ — সবকিছু নিজের ফোনেই।**

**নির্মাতা:** মোঃ শাকিল

</div>

---

## Download

**সর্বশেষ version: 1.0.0** — [Release v1.0.0 থেকে APK নামান](https://github.com/jubayerhossaingalaxy/ward-6-voter-releases/releases/tag/v1.0.0)

| Version | তারিখ | নোট |
|---|---|---|
| 1.0.0 | ২০২৭-০১-০১ | প্রথম public release |

## Install

1. উপরের link থেকে `voter-onusondhan-1.0.0.apk` নামান।
2. ফাইলে tap করে install করুন। Android "unknown app" সতর্কতা দিলে Settings থেকে এই source-কে অনুমতি দিন।
3. App খুলে **Gmail/Google account দিয়ে login** করুন।

## Login

- Login শুধুমাত্র **Gmail/Google Sign-In** দিয়ে — app-এর আলাদা password নেই, guest/demo mode নেই।
- নতুন user-এর ক্ষেত্রে registration request যাবে; admin approve করে role দিলে তবেই access পাওয়া যাবে।

## অ্যাপটি কী করে

- **ভোটার অনুসন্ধান:** এলাকা (পদুঘর, উলাক, বাড়ীখালী) অনুযায়ী ভোটার রেকর্ড দ্রুত খোঁজা
- **বাংলা PDF/OCR:** বাংলা PDF থেকে তথ্য তুলে রেকর্ডে যোগ করা
- **ডকুমেন্ট ও প্রিন্ট:** ভোটার তথ্য, তালিকা ও রসিদ বাংলা হরফে তৈরি ও প্রিন্ট (thermal 58/80mm, A4, label)
- **নিরাপদ ব্যাকআপ:** এনক্রিপ্ট করা ব্যাকআপ ও রিস্টোর
- **Role-based access:** SUPER_ADMIN, ADMIN, MANAGER, DATA_ENTRY, VIEWER

## গোপনীয়তা

Voter-এর আসল data, PDF, document ও backup **ফোনের ভেতরেই থাকে** — cloud-এ ওঠে না।
Firebase-এ শুধু login/verify-এর তথ্য থাকে (user, role, registration request, audit log)।

---

*এই repo-তে শুধু release APK/AAB ও এই README থাকে; source code এখানে নেই।*
