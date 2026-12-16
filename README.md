# موقع تطبيقات ياسر أسامة

موقع ثابت (HTML + ملف CSS واحد) بيتنشر على GitHub Pages من غير أي بناء أو مكتبات. مفيش جافاسكريبت ولا خطوط خارجية، فالصفحة بتفتح على أي نت ضعيف.

## الملفات

- `index.html` — الصفحة الرئيسية: قائمة التطبيقات (متاح للتحميل + قريباً) وطريقة التثبيت.
- `streammax.html`, `swift.html`, `kido-toons.html`, `remote-stream.html` — تطبيقات ليها نسخة تنزّل.
- `ydm.html`, `desert-falcon.html`, `tahdeethy.html`, `miraplayer.html`, `yasso-vpn.html` — تطبيقات لسه من غير نسخة منشورة (مكتوب فيها «قريباً»).
- `assets/style.css` — كل التنسيق.
- `assets/screens/<اسم التطبيق>/` — مكان صور الشاشات.
- `404.html` — صفحة اللينك الغلط.

## النشر

1. اعمل ريبو جديد على حساب `yasserosama2025-bit` (مثلاً `apps`).
2. ارفع محتويات الفولدر ده في الروت (index.html لازم يبقى في أول الريبو).
3. Settings ← Pages ← Source: Deploy from a branch ← Branch: `main` / `/ (root)` ← Save.
4. اللينك هيبقى `https://yasserosama2025-bit.github.io/apps/`.

كل اللينكات جوه الموقع نسبية، فالموقع بيشتغل من الروت أو من أي فولدر فرعي زي ما هو.

**مهم:** ما ترفعش الموقع ده فوق ريبو `streammax` القديم. الريبو ده فيه `index.html` و `version.json` و التطبيقات بتقرا منهم التحديثات من جوه التطبيق.

## صور الشاشات

كل صفحة تطبيق فيها تلات إطارات فاضية مكتوب عليها «لقطة شاشة». عشان تحط صورة:

1. حط الصور في `assets/screens/<اسم التطبيق>/` بأسماء `1.png`, `2.png`, `3.png`.
2. في صفحة التطبيق، بدّل السطر اللي مكتوب فيه `<div class="shot">لقطة شاشة</div>` بالسطر اللي في الكومنت فوقه.

## تحديث نسخة تطبيق

لما تنزل نسخة جديدة على جيت هاب، بيتغير في مكانين:

- صفحة التطبيق: اللينك في زرار التحميل، والرقم في «الإصدار»، والحجم، وتاريخ «آخر تحديث».
- `index.html`: نفس الرقم والحجم في سطر `class="meta"` بتاع التطبيق.

## لينكات التحميل الحالية (كلها متأكد منها من releases على جيت هاب)

- StreamMax 4.4: https://github.com/yasserosama2025-bit/streammax/releases/download/v44/23-StreamMax-v44.apk
- Remote Stream 3.2: https://github.com/yasserosama2025-bit/streammax/releases/download/remote-v14/26-RemoteStream-v14.apk
- Kido Toons 5.4: https://github.com/yasserosama2025-bit/kido-toons/releases/download/v5.4/KidoToons-5.4.apk
- Swift 1.0: https://github.com/yasserosama2025-bit/swift-share/releases/download/v1.0/Swift-1.0.apk
