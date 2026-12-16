# Mock Location (टीचिंग डेमो)

हल्का, विज्ञापन-मुक्त और पूरी तरह ऑफ़लाइन ऐप। इसमें INTERNET की परमिशन नहीं है।
यह सिखाने के लिए है कि Android में Mock Location कैसे काम करती है।

## GitHub पर APK बनाने के कदम

1. GitHub पर नई रिपॉज़िटरी बनाएँ और इस ज़िप की सारी फ़ाइलें अपलोड करें।
   - ध्यान दें: `.github/workflows/build.yml` फ़ोल्डर कभी-कभी (छिपा फ़ोल्डर होने से) अपलोड में छूट जाता है।
     छूटे तो GitHub में **Add file → Create new file** से नाम `.github/workflows/build.yml` लिखकर कोड पेस्ट कर दें।
2. अपलोड (commit) करते ही **Actions** टैब में "Build APK" अपने-आप चलेगा (लगभग 3-5 मिनट)।
   अपने-आप न चले तो Actions → Build APK → **Run workflow**।
3. बिल्ड पूरा होने पर उस रन के पेज में सबसे नीचे **Artifacts** से `MockLocation-debug-apk` डाउनलोड करें।
   ज़िप खोलकर `app-debug.apk` फ़ोन में इंस्टॉल करें।

## फ़ोन में एक बार की सेटिंग

1. Settings → About phone → **Build number** पर 7 बार टैप (Developer Options चालू होंगे)।
2. Settings → Developer options → **Select mock location app** → *Mock Location* चुनें।
3. ऐप खोलें। लोकेशन और नोटिफ़िकेशन की अनुमति दें। (ऐप खोलते ही ज़रूरत हो तो अलर्ट अपने-आप दिखेगा।)

## फ़ाइलों की सूची

| फ़ाइल | काम |
|---|---|
| `.github/workflows/build.yml` | GitHub Actions: APK बनाना |
| `settings.gradle`, `build.gradle`, `gradle.properties` | Gradle कॉन्फ़िग |
| `app/build.gradle` | ऐप कॉन्फ़िग (minSdk 26, targetSdk 34) |
| `app/src/main/AndroidManifest.xml` | परमिशन (INTERNET नहीं) और सर्विस |
| `app/src/debug/AndroidManifest.xml` | सिर्फ़ debug में `ACCESS_MOCK_LOCATION` |
| `.../MainActivity.kt` | स्क्रीन, Smart Paste, Saved Locations, Developer Options अलर्ट |
| `.../MockLocationService.kt` | Foreground Service, नकली प्रोवाइडर, GPS Drift |
| `.../CoordParser.kt` | Smart Paste का पार्सर |
| `.../LocationStore.kt` | SharedPreferences में 10 लोकेशन |
| `.../Util.kt` | फ़ॉर्मेट और mock-app जाँच |
| `app/src/main/res/...` | layout, strings, theme |
