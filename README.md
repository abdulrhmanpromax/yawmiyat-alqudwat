# يوميات القدوات — Yawmiyat Al-Qudwat

تطبيق أندرويد مفتوح المصدر مبني بـ **Capacitor** يستعرض عادات وروتين 105 شخصية مؤثرة (الأنبياء، الصحابة، العلماء، والناجحين) مع متتبع يومي وإحصائيات.

[صفحة التطبيق](https://abdulrhmanpromax.github.io/#yawmiyat-alqudwat) · [الإبلاغ عن مشكلة](https://github.com/abdulrhmanpromax/yawmiyat-alqudwat/issues)

---

## المميزات الرئيسية

- **عادات 105 شخصية مؤثرة:** محتوى منظم للأنبياء والصحابة والعلماء والناجحين.
- **متتبع يومي وإحصائيات:** متابعة التزامك اليومي بعاداتك المختارة.
- **تجربة أندرويد متكاملة:** دعم شاشة البداية (Splash Screen)، شريط الحالة (Status Bar)، الاهتزاز التفاعلي (Haptics)، والمشاركة عبر Capacitor.
- **تصميم داكن مريح:** خلفية داكنة (`#0E1110`) لتجربة قراءة مريحة.

---

## المواصفات التقنية

- **المنصة:** Android (عبر Capacitor 6)
- **معرّف التطبيق (`appId`):** `com.yawmiyat.alqudwat`
- **الإصدار الحالي:** `3.0.0`
- **مجلد الويب (`webDir`):** `www`

---

## البناء والتشغيل (Android)

```bash
git clone https://github.com/abdulrhmanpromax/yawmiyat-alqudwat.git
cd yawmiyat-alqudwat
npm install
npm run sync
npm run android:debug
```

أوامر إضافية:
- `npm run android:release` — بناء نسخة APK للإصدار.
- `npm run android:bundle` — بناء حزمة App Bundle (`AAB`).

---

## المساهمة (Contributing)

المساهمات مرحب بها! افتح [Issue](https://github.com/abdulrhmanpromax/yawmiyat-alqudwat/issues) أو أرسل Pull Request.

---

## الترخيص (License)

هذا المشروع مرخّص بموجب **رخصة MIT** — راجع ملف [LICENSE](LICENSE) لمزيد من التفاصيل.
