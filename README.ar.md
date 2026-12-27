<p align="center"><img src="images/icon.svg" width="120" alt="أيقونة Nivra PDF"></p>
<h1 align="center">Nivra PDF</h1>
<p align="center"><a href="README.md"><img src="images/read-english.svg" height="34" alt="Read in English"></a></p>

<div dir="rtl">

إضافة لأوتوكاد تطبع **لوحات كثيرة إلى PDF في خطوة واحدة**. اختر اللوحات واضغط Export، فتحصل على ملف واحد يجمعها بالترتيب، أو على ملف لكل لوحة.

**[تحميل آخر نسخة](https://github.com/AbdulllrahmanDev/nivra-pdf/releases/latest/download/NivraPdf-Setup.exe)** | [كل النسخ](https://github.com/AbdulllrahmanDev/nivra-pdf/releases)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/panel-dark.png">
  <img src="images/panel-light.png" alt="تبويبة Nivra PDF في أوتوكاد، وتحتها رسمة فيها اثنتا عشرة لوحة مرقّمة">
</picture>

## ماذا يفعل

**يحدد اللوحات بثلاث طرق**
- **Layouts**: كل Layout لوحة، ويمكنك استبعاد بعضها
- **Grid**: لوحات في صفوف وأعمدة داخل الـ Model؛ حدد الأولى ثم اكتب العدد
- **Pick**: لوحات بأي مقاس، واحدة بعد الأخرى

**يطبعها**
- يجمع اللوحات العرضية والطولية، والمقاسات المختلفة، في ملف PDF واحد
- يطبع على ورق من A0 إلى A4 أو على ورق كل Layout، بمقياس محدد أو بملء الصفحة، وبنمط الطباعة الذي تختاره
- يعرض إطارًا مرقّمًا حول كل لوحة داخل الرسمة قبل الطباعة

**يرقّمها**
- اختر الرقم على لوحة واحدة، واكتب رقم اللوحة الأولى، وتُرقَّم البقية بعدها: `MP-01` ثم `MP-02`، أو `Sheet 1 of 5`
- يعمل مع النصوص ومع الـ Attributes في الـ Title Block، وUndo واحد يُرجع كل شيء

**لا يمس شغلك**
- لا يحفظ الرسمة ولا يغيّر إعدادات صفحاتها
- إذا كان ملف PDF القديم مفتوحًا في برنامج آخر يتركه كما هو، ويكتب الجديد بجواره

## التثبيت

1. احفظ عملك وأغلق أوتوكاد.
2. حمّل `NivraPdf-Setup.exe` وشغّله. ملف التثبيت غير موقّع بعد، لذلك قد يذكر ويندوز أن الناشر غير معروف. قيمة SHA-256 لكل ملف مكتوبة في [صفحة إصداره](https://github.com/AbdulllrahmanDev/nivra-pdf/releases).
3. افتح أوتوكاد وأي رسمة. ستجد تبويبة **Nivra PDF** في الـ Ribbon، والأمر `NIVRAPDF` يفتحها أيضًا.

النسخة الأحدث تحل محل الموجودة عندك.

**يعمل على:** AutoCAD وCivil 3D من 2021 إلى 2027 على ويندوز 64 بت. تم اختباره على AutoCAD 2026، ولم تُجرَّب الإصدارات الأخرى بعد.

## اطبع أول مجموعة

1. افتح تبويبة **Nivra PDF** واختر **Layouts** أو **Grid** أو **Pick**
2. حدد الورق والمقياس ونمط الطباعة
3. رقّم اللوحات إن أردت، ثم اضغط **Write**
4. اختر ملفًا واحدًا للكل أو ملفًا لكل لوحة، وحدد المجلد
5. اضغط **Export**

السهم الصغير بجوار زر التصدير ينقل الإعدادات من الـ Ribbon إلى لوحة عائمة، أو على اليسار أو اليمين أو أسفل الشاشة.

## الأوامر

| الأمر | وظيفته |
|---|---|
| `NIVRAPDF` أو `PDFAUTO` | يفتح الإعدادات |
| `WINPDF` أو `WPLOT` أو `LOOPPLOT` | يختار اللوحات واحدة بعد الأخرى |

## المشاكل والأفكار

افتح [Issue](https://github.com/AbdulllrahmanDev/nivra-pdf/issues) أو راسلني على [hello@abdulllrahman.dev](mailto:hello@abdulllrahman.dev). اذكر إصدار أوتوكاد وكيف اخترت اللوحات. الـ Issues عامة، لذلك أرسل الرسومات بالبريد.

---

Nivra PDF من عائلة [Nivra](https://nivra.abdulllrahman.dev)، ويعمل دون بقية برامجها. هذا الريبو لملفات التثبيت، وليس فيه الكود.

تصميم [Abdulrahman Hussein](https://abdulllrahman.dev). AutoCAD وCivil 3D علامتان تجاريتان لشركة Autodesk، وNivra PDF مستقل عنها.

</div>
