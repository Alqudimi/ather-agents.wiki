# CI/CD والنشر

عند فتح pull request يشغّل المشروع اختبارات Python وBash، ويفحص manifest وملفات الموقع. ينتج سير النشر artifact للموقع، لكن لا ينشر تغييرات PR علناً. بعد دمج التغيير إلى `main` وبعد نجاح التحقق، ينشر GitHub Pages الموقع من artifact. نشر الإصدارات المنضبطة يتم بإنشاء Git tag يبدأ بـ`v`.

قبل أول نشر، من إعدادات المستودع افتح **Settings → Pages** واختر **GitHub Actions** كمصدر للنشر. يحتاج سير Pages أذونات `pages: write` و`id-token: write` وبيئة `github-pages`. استخدم توثيق [GitHub Pages custom workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages).

### النشر اليدوي

```bash
git add .
git commit -m "Update site and documentation"
git push origin main
```

ينشر CI/CD الموقع عند نجاح التحقق. أما Wiki فتدار كـGit repository مستقل؛ اتبع تعليمات `docs/WIKI.md` في مستودع الشيفرة.
