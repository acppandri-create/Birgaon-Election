# Birgaon Nigam Chunav Police Management App

यह Android Studio source project है। यह मौजूदा Google Apps Script Web App को Android WebView में खोलता है; यह native/offline app नहीं है और इंटरनेट आवश्यक है।

## APK बनाने का आसान तरीका — GitHub Actions (Android Studio की जरूरत नहीं)

1. GitHub पर sign in करके **New repository** बनाएं। पुलिस/चुनाव संबंधी काम होने के कारण repository को **Private** रखें।
2. इस ZIP को अपने कंप्यूटर पर Extract करें। Extract किए गए `Birgaon_Nigam_Chunav_Police_Management_Android` फ़ोल्डर के अंदर की सभी फ़ाइलें और `.github` फ़ोल्डर repository के `main` branch में upload करें। ध्यान दें: `.github` फ़ोल्डर भी upload होना चाहिए।
3. GitHub repository में **Actions** टैब खोलें। पहली बार workflow को enable करने का विकल्प आए तो enable करें।
4. **Build Android APK** workflow चुनें और **Run workflow** दबाएं। `main` branch पर फ़ाइलें push करने पर भी build अपने-आप चलेगा।
5. Build पूरा होने पर workflow run खोलें। नीचे **Artifacts** में `Birgaon-Nigam-Police-Management-APK` डाउनलोड करें और ZIP extract करें। उसमें `app-debug.apk` मिलेगा।
6. APK फोन में भेजकर install करें। फोन में जरूरत पड़ने पर “Install unknown apps” की अनुमति दें।

## जरूरी बातें
- यह debug APK है, Play Store release/signing package नहीं।
- App मौजूदा वेब ऐप URL खोलता है; डेटा उसी Google Sheets / Apps Script backend में रहेगा।
- ऐप चलाने के लिए इंटरनेट जरूरी है।
- GitHub repository को Private रखें और APK केवल अधिकृत कर्मचारियों को दें। GitHub password, OTP या personal access token किसी के साथ साझा न करें।
- यह project मौजूदा Apps Script deployment या उसके admin credentials को नहीं बदलता।
