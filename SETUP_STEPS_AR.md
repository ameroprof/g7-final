# خطوات إعداد ونشر الامتحان

## 1. إنشاء قاعدة البيانات

1. افتح Google Drive وأنشئ Google Sheets فارغاً، ثم افتحه.
2. من داخل الجدول اختر Extensions > Apps Script. استخدم هذا المشروع المرتبط بالجدول نفسه.
3. انسخ محتوى `g7-exam-app/apps-script/Code.gs`.
4. احفظ المشروع باسم `G7-Digital-Exam-API`.
5. اختر الدالة `setupDatabaseNow` وشغّلها. ستجهز أوراق الجدول المفتوح نفسه، ولن تنشئ جدولاً آخر.
6. وافق على أذونات Google عند الطلب.
7. افتح Execution log وسجل Spreadsheet ID والرابط الناتج، ثم تحقق من وجود أوراق البيانات.

لا تشغّل `setupDatabaseNow` مرة أخرى بعد إضافة بيانات الطلبة أو الامتحان.

تنشئ الدالة أوراق: Students وClasses وExams وQuestions وExamModels وAttempts وAnswers وPracticalResults وAuditLog وSettings.

## 2. ضبط كلمة مرور المعلم

كلمة المرور الافتراضية: `2618` (خزّن السكربت بصمتها، لا الكلمة نفسها).

لا تضعها في GitHub أو `config.js`. تبقى بصمة كلمة المرور في Script Properties بالاسم `TEACHER_PASSWORD_HASH`.

لحساب بصمة SHA-256 يمكن استخدام دالة خارجية موثوقة، ثم وضع النتيجة في Script Properties بدلاً من النص العادي.

## 3. إدخال الطلاب

في ورقة Students أضف صفاً لكل طالب بالأعمدة:

- `student_id`: معرف فريد مثل `ST-001`
- `student_number`: رقم الطالب الرسمي 7 أو 8 خانات
- `full_name`: الاسم الكامل كما هو في سجل المدرسة
- `grade`: `السابع`
- `section`: الشعبة
- `pin_hash`: يمكن تركه فارغاً
- `active`: `TRUE`
- `created_at`: تاريخ الإدخال

اجعل عمود `student_number` بتنسيق **Plain text / نص عادي** قبل لصق الأرقام، حتى لا تُحذف الأصفار في بداية الرقم.

آلية الدخول تتطلب تطابق رقم الطالب والاسم مع سجل Students؛ يسترجع النظام الشعبة منه. البحث بالاسم يعرض الاسم والشعبة فقط ولا يكشف أرقام بقية الطلاب.

تنبيه خصوصية: لأن البحث بالاسم متاح قبل تسجيل الدخول، يستطيع من يعرف رابط الخدمة البحث عن أسماء الطلبة وشعبهم. لا تنشر رابط الامتحان للعامة قبل مراجعة هذا الأثر وموافقة المدرسة.

## 4. استيراد الأسئلة

ارفع `phase2-question-bank.json` إلى مجلد Google Drive. من Apps Script افتح **Project Settings > Script Properties** وأضف:

- Property: `QUESTION_BANK_FOLDER_ID`
- Value: معرف المجلد من رابط Drive. في رابط المجلد يكون بين `/folders/` و`?`، مثل `1YcHdYkT3erIJunj8Sc8Dx6KKIs7V07iJ`.

احفظ الإعدادات. في قائمة الدوال اختر `importExamDataFromDriveNow` ثم اضغط Run ووافق على الأذونات. الدالة تستورد الأسئلة والنماذج إلى الجدول المرتبط بالمشروع، وتوقف الاستيراد إذا اكتشفت بيانات أسئلة سابقة لتجنب التكرار. يجب أن تظهر 175 صفاً في Questions وخمسة نماذج في ExamModels.

## 5. نشر Apps Script

1. اختر Deploy > New deployment.
2. اختر نوع Web app.
3. Execute as: Me.
4. Who has access: Anyone.
5. انسخ عنوان `/exec`.
6. افتح `g7-exam-app/config.js` واضبط:

```javascript
window.EXAM_API_URL = 'YOUR_APPS_SCRIPT_EXEC_URL';
```

لا تضع كلمة مرور المعلم في هذه الملف.

## 6. نشر واجهة GitHub Pages

1. أنشئ مستودعاً جديداً. ارفع إلى الجذر ملفات الواجهة الثابتة فقط:
   `index.html`, `teacher.html`, `app.js`, `teacher.js`, `styles.css`, `config.js`, `questions-public.json`.
2. لا ترفع المجلد `apps-script` أو ملف بنك الأسئلة `phase2-question-bank.json` أو أي ملف يحوي بيانات الطلبة؛ كود الخادم وبياناته ليست ملفات الواجهة.
3. افتح Settings > Pages.
4. اختر Deploy from a branch.
5. اختر الفرع الرئيسي والـ root.
6. احفظ الإعدادات وانتظر عنوان GitHub Pages.

المجلد المنشور يجب أن يحتوي `index.html` و`teacher.html` و`app.js` و`teacher.js` و`styles.css` و`config.js` و`questions-public.json` في الجذر.

## 7. فحص التشغيل

1. افحص اقتراحات الأسماء، ثم تحقق من قبول رقم واسم متطابقين ورفض بيانات غير مطابقة.
2. سجّل دخول المعلم إلى `teacher.html` وتأكد من ظهور قائمة الطلبة وتصدير CSV.
3. لا تضغط «بدء الامتحان» لطالب حقيقي أثناء الفحص؛ المحاولة الواحدة محفوظة ولا يمكن إعادتها.
4. لاختبار البدء والحفظ والتسليم ومنع المحاولة الثانية، استخدم نسخة قاعدة بيانات منفصلة أو حساب اختبار معتمد، ثم راجع الإجابات واعتمد نتيجة الاختبار.

