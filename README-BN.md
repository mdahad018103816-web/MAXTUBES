# MAXTUBE — Fresh Android project

এই প্রজেক্টটি Android Studio ছাড়াই GitHub Actions দিয়ে APK বানানোর জন্য।

## GitHub-এ আপলোড
1. পুরোনো repository-র ফাইলগুলো সরিয়ে এই ZIP-এর ভেতরের ফাইলগুলো repository-র root-এ আপলোড করুন।
2. `.github/workflows/main.yml` ফাইলটিও অবশ্যই আপলোড হবে।
3. Actions ট্যাব খুলে `Build MAXTUBE APK` workflow চালান।
4. সফল হলে `MAXTUBE-debug-apk` artifact ডাউনলোড করে ZIP extract করুন।
5. `app-debug.apk` ইনস্টল করুন।

এটি UI prototype। বাস্তব ভিডিও আপলোড/স্ট্রিমিং, সার্ভার, অ্যাকাউন্ট ও ডেটাবেস এখনো যুক্ত নেই।
