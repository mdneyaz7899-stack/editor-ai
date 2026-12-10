# EDITOR AI — Flutter Android starter

यह शुरुआती चलने वाला प्रोजेक्ट है: Android ऐप वीडियो और optional reference वीडियो चुनता है, prompt backend को भेजता है, backend FFmpeg से वीडियो पर वास्तविक filter लगाता है और ऐप edited MP4 का preview दिखाता है।

## 1) ज़रूरी चीज़ें
- Flutter SDK और Android Studio
- Python 3.10+
- FFmpeg backend मशीन पर install
- Android emulator या फोन और backend एक-दूसरे तक पहुँच सकें

## 2) Backend चालू करें
```bash
cd backend
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```
FFmpeg install होना चाहिए। जाँचें: `http://localhost:8000/health`

## 3) Flutter ऐप चलाएँ
Project root में:
```bash
flutter pub get
flutter run
```
Android emulator में default URL `http://10.0.2.2:8000` host computer को point करता है।
Physical phone पर Settings में अपने computer का LAN IP डालें, जैसे `http://192.168.1.10:8000`। दोनों एक ही Wi-Fi पर हों और firewall port 8000 allow करे।

## 4) APK बनाएँ
```bash
flutter build apk --release
```
APK: `build/app/outputs/flutter-apk/app-release.apk`

## अभी क्या काम करता है?
- Source video upload
- Optional reference video upload (backend तक भेजा जाता है)
- Hindi/English prompt input
- FFmpeg से वास्तविक color/filter processing
- Edited MP4 download और in-app preview

## अभी क्या नहीं है?
यह production-ready Gemini-powered editor नहीं है। अभी reference video को AI से समझकर उसी के cuts, transitions, effects, timing या music को copy नहीं किया जाता। Backend में `choose_filter()` एक छोटा rule-based preset है। Gemini API key और multimodal analysis pipeline अभी जोड़नी होगी। ऐप में API key hard-code न करें; production में server-side secret रखें।

## Production से पहले
- Login, upload limits, user consent और privacy/retention controls
- Background job queue और progress polling
- Cloud object storage; बड़ी फाइलों के लिए resumable upload
- Gemini server-side video/reference analysis और structured edit decision list
- FFmpeg timeline renderer: trims, transitions, captions, audio mix, aspect ratio
- Export download/share और crash/error monitoring
- HTTPS, authentication, rate limits, malware/file validation
