IMRAN AI - Android Studio Project

এই ZIP-এ Android Studio-তে খোলার জন্য সম্পূর্ণ সোর্স প্রজেক্ট আছে।
এটি APK নয়; Android Studio দিয়ে Build করে APK বানাতে হবে।

প্রয়োজন:
- Android Studio (সাম্প্রতিক Stable)
- JDK 17
- ইন্টারনেট (প্রথম Gradle Sync-এ Gradle ও Android dependencies নামাতে হবে)

ব্যবহার:
1. ZIP Extract করুন।
2. Android Studio > Open নির্বাচন করে IMRAN_AI ফোল্ডার খুলুন।
3. Gradle Sync শেষ হওয়া পর্যন্ত অপেক্ষা করুন।
4. Run চাপলে ফোন/এমুলেটরে অ্যাপ চালু হবে।
5. APK বানাতে Build > Build Bundle(s) / APK(s) > Build APK(s)।

নোট:
- Gradle wrapper properties Gradle 8.9 নির্ধারণ করে।
- Android Studio-তে Gradle JDK হিসেবে JDK 17 নির্বাচন করুন।
- ভয়েস কমান্ডের জন্য ফোনে Google Speech Services/ভয়েস রিকগনিশন লাগতে পারে।
- এটি প্রাথমিক ডেমো। অনলাইন ChatGPT-ধরনের AI, অফলাইন LLM, সব ফোন-নিয়ন্ত্রণ বা Accessibility automation এখনো যুক্ত নেই।
- নিরাপত্তার কারণে API key এই অ্যাপে রাখা হয়নি।

মোবাইল থেকে Cloud Build (GitHub Actions):
1. GitHub অ্যাকাউন্ট খুলুন/সাইন ইন করুন: https://github.com
2. New repository তৈরি করুন (Public বা Private)।
3. এই ZIP Extract করে এর ভেতরের সব ফাইল repository-তে Upload files দিয়ে আপলোড ও Commit করুন।
4. Repository-এর Actions ট্যাবে যান।
5. Build IMRAN AI APK workflow নির্বাচন করে Run workflow চাপুন।
6. Build শেষ হলে workflow run-এর Artifacts অংশ থেকে IMRAN-AI-debug-APK ডাউনলোড করুন।
7. ZIP খুলে app-debug.apk ফোনে ইনস্টল করুন।

নোট: Cloud build চালাতে GitHub account ও ইন্টারনেট লাগবে। GitHub UI মোবাইল ব্রাউজারে একটু ছোট/কঠিন হতে পারে।
