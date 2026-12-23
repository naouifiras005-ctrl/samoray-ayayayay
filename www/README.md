# Escape From Lehmaz (GitHub → APK)

## هيكل الملفات
- `www/index.html`: واجهة اللعبة (طابع 1996، لغات AR/EN/FR، قائمة انتظار، انترو إجباري، فواصل طوابق، نزول من الطابق 3 إلى 1، صوتيات داخلية بدون إعدادات صوت للاعب).
- `www/assets/audio/`: ملفات الصوت (`01_data_select.wav`, `02_hill_zone.wav`, `05_death_chase.wav`) — يمكنك استبدالها بملفاتك الأصلية مع الحفاظ على نفس الأسماء أو تحديث `AUDIO_SLOTS`.
- `www/assets/images/start_bg.png`: صورة خلفية البداية.
- `capacitor.config.json` & `package.json`: إعدادات تغليف التطبيق عبر Capacitor.
- `.github/workflows/build-apk.yml`: بناء APK تلقائياً عبر GitHub Actions.

## خطوات الرفع والحصول على APK من GitHub
1. أنشئ مستودعاً جديداً على GitHub (مثلاً `lehmaz-horror-apk`).
2. ارفع جميع محتويات هذا المجلد إلى الفرع `main` (أو عبر Git CLI).
3. ادخل إلى تبويب **Actions** في المستودع، وشغّل Workflow **Build Android APK** (أو سيبدأ تلقائياً عند الرفع).
4. بعد انتهاء البناء، حمّل `app-debug.apk` من قسم **Artifacts**.
