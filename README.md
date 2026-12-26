# Mina Yasser — Executive Digital Business Card (`mina.minovaenterprise.com`)

> التوثيق العام الرسمي لمشروع **كارت الأعمال الرقمي (Digital Business Card)** الخاص بـ **مينا ياسر (Mina Yasser)** — الرئيس التنفيذي لشركة **[Minova Enterprise](https://minovaenterprise.com/)**، والمصمم والمطوَّر بالكامل بواسطة **[Minova Enterprise](https://minovaenterprise.com/)** (`https://minovaenterprise.com/`). يشرح التوثيق فكرة الموقع ومميزاته وهيكلية الـ **SEO** ومعاينة السوشيال ميديا والبنية التشغيلية مع لقطات حية من الواجهة (بدون الكود المصدري الموجود في المستودع الخاص).

[![Built by Minova Enterprise](https://img.shields.io/badge/Built%20by-Minova%20Enterprise-0b57d0?style=flat-square)](https://minovaenterprise.com/)
[![Live Site](https://img.shields.io/badge/Live-mina.minovaenterprise.com-0284c7?style=flat-square)](https://mina.minovaenterprise.com)
[![Stack](https://img.shields.io/badge/Frontend-HTML5%20%7C%20CSS3%20%7C%20Vanilla%20JS-0284c7?style=flat-square)](#المعمارية-التقنية)
[![Deploy](https://img.shields.io/badge/Deploy-Docker%20%2B%20Nginx%20Alpine-2496ED?style=flat-square)](#البنية-التشغيلية-والنشر)
[![Bilingual](https://img.shields.io/badge/Languages-English%20LTR%20%7C%20العربية%20RTL-16a34a?style=flat-square)](#المميزات-الرئيسية)
[![SEO](https://img.shields.io/badge/SEO-JSON--LD%20%2B%20OpenGraph%20%2B%20Sitemap-0ea5e9?style=flat-square)](#تحسين-محركات-البحث-ومعاينة-السوشيال-ميديا)

---

## ما هو هذا المشروع؟

**Mina Digital Card** هو موقع شخصي خفيف ومصمم بمفهوم **Mobile-First** يعمل كبطاقة أعمال رقمية تفاعلية (`Digital Business Card / vCard`) من تصميم وتطوير **[Minova Enterprise](https://minovaenterprise.com/)** على الدومين الفرعي:
- **الرابط المباشر:** `https://mina.minovaenterprise.com`
- **الشركة المطوِّرة:** **[Minova Enterprise](https://minovaenterprise.com/)** (`https://minovaenterprise.com/`)

الفكرة الأساسية هي استبدال الكارت الورقي التقليدي بصفحة سريعة التحميل (`Zero-Build Static`) تُمكّن أي عميل أو شريك عمل (سواء عبر مسح الـ **QR Code** أو فتح الرابط من **واتساب / فيسبوك / لينكدإن / البحث في جوجل**) من:
1. التعرّف على الهوية المهنية الكاملة (**Mina Yasser — CEO at Minova Enterprise • Suez, Egypt**).
2. حفظ كافة بيانات التواصل مباشرة في هاتف الزائر بضغطة واحدة عبر ملف **vCard 3.0**.
3. بدء تواصل فوري عبر **WhatsApp** أو **الاتصال الهاتفي** أو **البريد الإلكتروني** أو **زيارة موقع الشركة**.

---

## لقطات شاشة من الموقع (Website Screenshots)

### 1. واجهة الديسكتوب — الوضع الفاتح والداكن
| الوضع الفاتح (`Luminous Sapphire Light`) | الوضع الداكن (`Minova Obsidian Dark`) |
| :---: | :---: |
| ![Desktop Light Mode](screenshots/desktop-light.png) | ![Desktop Dark Mode](screenshots/desktop-dark.png) |

### 2. واجهة الموبايل — الإنجليزية (`LTR`) والعربية (`RTL`)
| الإنجليزية — وضع نهاري (`?lang=en`) | العربية — وضع ليلي (`?lang=ar`) |
| :---: | :---: |
| ![Mobile English Light](screenshots/mobile-light-en.png) | ![Mobile Arabic Dark RTL](screenshots/mobile-dark-ar.png) |

### 3. المشاركة الفورية ورمز الاستجابة السريع (QR & Social Preview)
| نافذة المشاركة ونسخ الرابط (`QR Modal`) | معاينة مشاركة اللينك على السوشيال ميديا (`1200×630`) | بوستر الكارت الرقمي الجاهز للطباعة |
| :---: | :---: | :---: |
| ![QR Share Modal](screenshots/qr-share-modal.png) | ![Social Media Preview Card](screenshots/social-preview-card.jpg) | ![Printable QR Poster](screenshots/qr-poster.png) |

---

## المميزات الرئيسية

- **حفظ جهة الاتصال بضغطة واحدة (`.vcf`):**
  ملف **vCard 3.0 UTF-8** مهيأ للعمل مباشرة على أجهزة **Android** و **iOS** (مع معالجة خاصة لمتصفح Safari على الآيفون لفتح بطاقة الحفظ مباشرة).
- **أزرار تواصل سريعة وذكية:**
  - **WhatsApp** مباشر (`wa.me`)
  - **اتصال مباشر** للموبايل الشخصي وخط الشركة (`Minova Enterprise`)
  - **البريد الإلكتروني** و**الموقع الإلكتروني** وموقع المدينة على خرائط جوجل
  - أزرار نسخ سريعة لكل حقل مع إشعار بصري فوري (`Toast Notification`)
- **دعم كامل للغتين (العربية والإنجليزية):**
  تبديل فوري بين الواجهة الإنجليزية (`LTR`) والعربية (`RTL`) مع حفظ تفضيل الزائر في `localStorage` وتحديث عنوان الصفحة (`document.title`) واتجاه النصوص.
- **الوضع الفاتح والداكن (`Light / Dark Theme`):**
  تصميم زجاجي (`Glassmorphism`) بهوية شركة **Minova Enterprise** مع تبديل سلس وحفظ تفضيل الثيم ولون شريط المتصفح (`theme-color`).
- **مشاركة احترافية و QR Code:**
  نافذة مشاركة مدمجة تدعم المشاركة الأصلية للهاتف (`Web Share API`)، ونسخ الرابط، وعرض الـ QR Code، وتحميل بوستر عالي الدقة جاهز للطباعة أو العرض.
- **جاهز للـ PWA:**
  يحتوي على ملف `manifest.json` وأيقونات `favicon` و `apple-touch-icon` لإمكانية تثبيت الكارت كأيقونة سريعة على شاشة الهاتف.

---

## تحسين محركات البحث ومعاينة السوشيال ميديا (SEO & Social Cards)

تم تجهيز الموقع بحيث يظهر بشكل احترافي سواء في **نتائج بحث جوجل** أو عند **مشاركة الرابط على تطبيقات التواصل**:

1. **بطاقة معاينة السوشيال ميديا (`Open Graph` & `Twitter/X Card`):**
   - صورة مخصصة بمقاس **`1200×630`** وبحجم مضغوط (**~75 KB** بصيغة JPEG)، وهو ما يضمن تجاوز حد واتساب (~300 KB) وظهور **الصورة الشخصية + الاسم + صفة Digital Card** بوضوح في **WhatsApp** و **Facebook** و **Messenger** و **LinkedIn** و **Telegram** و **X**.
   - وسوم كاملة تشمل: `og:type="profile"`، `og:title`، `og:description`، `og:image:secure_url`، `og:image:width/height`، `og:locale` (`en_US` / `ar_EG`)، ووسوم `profile:*` و `twitter:card="summary_large_image"`.
2. **البيانات المنظمة لمحركات البحث (`Schema.org JSON-LD`):**
   - رسم بياني متكامل (`@graph`) يربط `Organization` (**[Minova Enterprise](https://minovaenterprise.com/)**) بوصفها الجهة المنشئة والناشرة (`author` / `creator` / `publisher` / `copyrightHolder`) مع `WebSite` و `ProfilePage` و `Person` (مع `alternateName: "مينا ياسر"` لربط البحث العربي والإنجليزي، وربط `worksFor` بـ `https://minovaenterprise.com/`, والصورة الشخصية، والهاتف، والبريد، والموقع الجغرافي).
   - وسوم `meta` (`author`, `creator`, `publisher`) وروابط `<link rel="author">` و `<link rel="publisher">` و `og:see_also` تشير كلها رسمياً إلى `https://minovaenterprise.com/`.
3. **الفهرسة والزحف (`Crawling & Indexing`):**
   - ملف `sitemap.xml` يتضمن رابط الصفحة مع وسوم فهرسة الصور (`xmlns:image`) للصورة الشخصية وبطاقة المعاينة.
   - ملف `robots.txt` يوجه العناكب مباشرة إلى خريطة الموقع، ووسوم `canonical` و `robots` (`max-image-preview:large`).

---

## المعمارية التقنية

المشروع مبني بدون أي أدوات بناء معقدة (**Zero-Build Static Architecture**) لتحقيق أقصى سرعة استجابة وأقل استهلاك للموارد:

```mermaid
flowchart LR
    U["الزائر / الهاتف"] --> RP["Nginx Proxy Manager (HTTPS / Let's Encrypt)"]
    SM["واتساب / فيسبوك / لينكدإن / تليجرام"] --> RP
    SE["محركات البحث (Google / Bing)"] --> RP

    RP --> NG["حاوية Docker (Nginx Alpine)"]

    NG --> UI["واجهة الكارت الرقمي (HTML5 + CSS3 + Vanilla JS)"]
    NG --> VC["ملف جهة الاتصال (vCard .vcf)"]
    NG --> OG["بطاقة المعاينة وصور الهوية (assets/)"]
    NG --> SEO["ملفات الفهرسة (sitemap.xml + robots.txt + JSON-LD)"]
```

---

## البنية التشغيلية والنشر

| المكوّن | الدور |
| :--- | :--- |
| **Static Web Core** | صفحة ويب خفيفة (HTML / CSS / JS) مع ملف إعدادات مركزي لتحديث البيانات أو إضافة روابط السوشيال ميديا بسهولة. |
| **Web Server (`Nginx Alpine`)** | تقديم الملفات الثابتة مع ضغط `Gzip`، وإرجاع نوع المحتوى الصحيح لملفات `.vcf` (`text/vcard`) و `.xml`، وسياسات كاش ذكية وأمان (`X-Content-Type-Options`, `Referrer-Policy`)، ومنع صفحات `Soft-404`. |
| **Containerization (`Docker`)** | حاوية خفيفة معزولة مرتبطة بشبكة الـ Reverse Proxy (`web-gateway`) مع إعادة تشغيل تلقائي (`unless-stopped`). |
| **Reverse Proxy & SSL** | توجيه الدومين الفرعي `mina.minovaenterprise.com` عبر HTTPS بشهادة Let's Encrypt. |

---

## خصوصية الكود والشركة المطوِّرة

- **تصميم وتطوير:** **[Minova Enterprise](https://minovaenterprise.com/)** — `https://minovaenterprise.com/`
- هذا المستودع (`mina-digital-card-docs`) مخصص **للتوثيق العام وشرح الفكرة والمعمارية ومعاينة الشاشات فقط**.
- الكود المصدري الكامل وملفات الإعداد والتشغيل محفوظة في مستودع خاص (**Private Repository**).
