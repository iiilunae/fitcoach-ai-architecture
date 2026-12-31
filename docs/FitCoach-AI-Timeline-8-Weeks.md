# FitCoach AI — خطة تنفيذ 8 أسابيع + مصادر الـ APIs المجانية

## نظرة عامة على المراحل

| الأسبوع | المرحلة الأساسية |
|---|---|
| 1 | البنية التحتية (Docker + Postgres + n8n) |
| 2 | تصميم قاعدة البيانات وربطها |
| 3 | Streamlit UI — شاشة التسجيل والبروفايل |
| 4 | محرك الحسابات الحتمي (BMR/TDEE/Macros) |
| 5 | Pipeline A — رؤية الطعام (Gemini + Open Food Facts) |
| 6 | Pipeline B — تحليل InBody Scan |
| 7 | تسجيل التمارين + Dashboard التكيّفي |
| 8 | اختبار شامل، تنظيف الأخطاء، توثيق، نشر تجريبي |

---

## الأسبوع 1 — البنية التحتية الأساسية

**الهدف:** تشغيل كل الخدمات محليًا مجانًا بدون أي تكلفة.

- تثبيت Docker Desktop والتأكد إنه شغال.
- تشغيل PostgreSQL كـ container:
  ```
  docker run --name fitcoach-postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres
  ```
- تشغيل n8n محليًا:
  ```
  docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
  ```
- تثبيت DBeaver أو pgAdmin للاتصال بقاعدة البيانات ومراجعتها بصريًا.
- إنشاء Gemini API Key مجاني من Google AI Studio (تفاصيل المصدر تحت).
- تجربة أول Webhook بسيط في n8n (GET request) للتأكد إن الاتصال بين Streamlit وn8n هيشتغل لاحقًا.

**مخرجات نهاية الأسبوع:** Docker + Postgres + n8n شغالين محليًا، وGemini API Key جاهز.

---

## الأسبوع 2 — قاعدة البيانات

**الهدف:** بناء الـ schema بالكامل وربطه بـ n8n.

- تنفيذ كل جداول الـ SQL المذكورة في السبيسفيكيشن (users, inbody_logs, fitness_assessments, image_logs, workout_logs, plans).
- عمل Postgres credentials جديدة جوه n8n (Credentials → Postgres).
- عمل أول workflow بسيط: Webhook → Insert في جدول users، للتأكد إن الاتصال شغال end-to-end.
- كتابة queries تجريبية (SELECT/INSERT/UPDATE) للتأكد من صحة الـ Foreign Keys والـ Constraints.

**مخرجات نهاية الأسبوع:** قاعدة بيانات كاملة وn8n قادر يكتب/يقرأ منها.

---

## الأسبوع 3 — واجهة Streamlit: البروفايل والتسجيل

**الهدف:** بناء أول tab شغال بالكامل (Profile & Setup).

- كتابة `app.py` بالكود الأساسي من السبيسفيكيشن.
- بناء الـ form الخاص بتسجيل المستخدم (اسم، سن، جنس، طول، وزن، هدف، نشاط، أيام تمرين).
- ربط الفورم بـ webhook `/onboarding` في n8n (لسه من غير منطق حسابي، بس تخزين).
- عرض الـ response كـ JSON في الواجهة للتأكد من نجاح العملية.

**مخرجات نهاية الأسبوع:** يقدر أي مستخدم يسجل بروفايل ويتخزن في Postgres عن طريق الواجهة.

---

## الأسبوع 4 — محرك الحسابات الحتمي (Deterministic Engine)

**الهدف:** حساب BMR/TDEE/Macros بكود واضح جوه n8n Code Node (مش بالـ LLM).

- كتابة معادلة Mifflin-St Jeor لحساب BMR حسب الجنس والوزن والطول والسن.
- ضرب BMR في activity multiplier لحساب TDEE.
- تحديد calorie_target حسب الهدف (Fat Loss / Muscle Gain / Maintenance).
- توزيع الماكروز (بروتين/دهون/كارب) بقواعد ثابتة (مثلاً بروتين 1.8-2.2 جم/كجم).
- تخزين النتيجة في جدول `fitness_assessments`.
- ربط webhook `/onboarding` بالكامل بحيث يرجع للمستخدم الأرقام النهائية.

**مخرجات نهاية الأسبوع:** onboarding flow كامل من التسجيل لحد ظهور الماكروز المستهدفة.

---

## الأسبوع 5 — Pipeline A: رؤية الطعام (Food Vision)

**الهدف:** رفع صورة أكل واستخراج بيانات غذائية دقيقة.

- بناء tab "📸 Food Vision AI" في Streamlit (موجود جاهز في الكود).
- عمل workflow `/vision-food` في n8n:
  1. استقبال الصورة (multipart/form-data).
  2. إرسالها لـ Gemini 1.5 Flash مع prompt يطلب أسماء المكونات وتقدير الوزن بالجرام.
  3. أخذ كل مكون والبحث عنه في Open Food Facts API لجلب القيم الغذائية الحقيقية لكل 100 جم.
  4. حساب القيم النهائية بكود Code Node (مش بالـ LLM) لتفادي أخطاء الحسابات.
  5. تخزين النتيجة في `image_logs`.
- اختبار الـ pipeline بصور حقيقية لأكل مختلف والتأكد من دقة التقدير.

**مخرجات نهاية الأسبوع:** تسجيل وجبة بالصورة وظهور القيم الغذائية تلقائيًا.

---

## الأسبوع 6 — Pipeline B: تحليل InBody Scan

**الهدف:** استخراج بيانات جسدية من صورة تقرير InBody.

- بناء tab "📄 InBody Scan" (موجود في الكود الأساسي).
- عمل workflow `/inbody-scan`:
  1. استقبال صورة التقرير.
  2. إرسالها لـ Gemini مع prompt OCR يرجع JSON بالشكل المحدد في السبيسفيكيشن (weight, smm, bfm, pbf, bmr...).
  3. Validation Gate بكود: التأكد إن PBF > 0 والأرقام منطقية.
  4. تخزين البيانات في `inbody_logs`.
  5. إعادة حساب `fitness_assessments` بناءً على BMR المُقاس فعليًا بدل المعادلة التقديرية.
- اختبار بصور تقارير InBody حقيقية أو تجريبية.

**مخرجات نهاية الأسبوع:** المستخدم يقدر يرفع تقرير InBody وتتحدث أهدافه تلقائيًا بدقة أعلى.

---

## الأسبوع 7 — تسجيل التمارين + Dashboard التكيّفي

**الهدف:** إكمال باقي الـ features وربط كل حاجة في dashboard واحد.

- بناء tab "🏋️ Workout Logging" وربطه بـ webhook `/log-workout`.
- تخزين كل set في جدول `workout_logs` (exercise, sets, reps, weight, RPE).
- بناء webhook `/get-plan` اللي يرجع آخر خطة نشطة (workout أو nutrition) من جدول `plans`.
- بناء tab "📊 Adaptive Engine Dashboard" وعرض البيانات بشكل منظم (ممكن تستخدم st.line_chart لعرض تطور الوزن أو الأداء عبر الوقت).
- (اختياري) إضافة منطق بسيط للـ progressive overload: لو RPE أقل من رقم معين لمدة أسبوعين، اقترح زيادة الوزن.

**مخرجات نهاية الأسبوع:** النظام كامل وظيفيًا: تسجيل، رؤية، حسابات، تمارين، وdashboard.

---

## الأسبوع 8 — اختبار، تنظيف، توثيق، ونشر تجريبي

**الهدف:** تجهيز المشروع كـ deliverable احترافي (مهم لو هتستخدمه كـ portfolio piece لفريلانسينج).

- اختبار end-to-end لكل الـ workflows الخمسة (onboarding, inbody-scan, vision-food, log-workout, get-plan).
- معالجة الـ edge cases: صور مش واضحة، مستخدم مش موجود، قيم غير منطقية.
- كتابة README بالإنجليزي يشرح المعمارية والخطوات (ده اللي هتعرضه للعملاء في Upwork).
- تسجيل فيديو Demo قصير (2-3 دقايق) يوضح الـ flow الكامل — مفيد جدًا كـ portfolio item.
- (اختياري) نشر تجريبي على بيئة زي Railway/Render للـ n8n وPostgres، أو ترك النظام محلي مع توثيق واضح لطريقة التشغيل.

**مخرجات نهاية الأسبوع:** مشروع كامل، موثّق، وجاهز يتعرض كـ case study في بروفايل الفريلانسينج.

---

## مصادر الـ APIs المجانية المستخدمة

### 1. Google Gemini 1.5 Flash API (Free Tier)
- **الحصول على الـ Key:** [Google AI Studio](https://aistudio.google.com/app/apikey)
- **التوثيق الرسمي:** [Gemini API Docs](https://ai.google.dev/gemini-api/docs)
- **حدود الاستخدام المجاني:** 15 طلب/دقيقة، 1,500 طلب/يوم (بيتغير أحيانًا، يفضل تتأكد من الصفحة الرسمية للـ [Rate Limits](https://ai.google.dev/gemini-api/docs/rate-limits) وقت التنفيذ).

### 2. Open Food Facts API
- **الموقع الرسمي:** [openfoodfacts.org](https://world.openfoodfacts.org/)
- **التوثيق:** [Open Food Facts API Docs](https://openfoodfacts.github.io/openfoodfacts-server/api/)
- **ملاحظة:** مفتوح تمامًا وبدون تسجيل أو API Key، لكن يفضل تحط User-Agent مناسب في الطلبات احترامًا لسياسة الاستخدام العادل بتاعتهم.

### 3. USDA FoodData Central API (بديل/إضافي لـ Open Food Facts)
- **التسجيل والحصول على مفتاح مجاني:** [FoodData Central Sign Up](https://fdc.nal.usda.gov/api-key-signup)
- **التوثيق:** [FoodData Central API Docs](https://fdc.nal.usda.gov/api-guide)

### 4. n8n (Self-Hosted Community Edition)
- **الموقع الرسمي:** [n8n.io](https://n8n.io/)
- **التوثيق:** [n8n Docs](https://docs.n8n.io/)
- ملاحظة: النسخة اللي هتشغّلها محليًا بـ Docker هي Community Edition، مجانية بالكامل بدون حدود على عدد الـ workflows.

### 5. PostgreSQL (Docker / محلي)
- **Docker Hub Image:** [postgres على Docker Hub](https://hub.docker.com/_/postgres)
- **بدائل مجانية سحابية لو حبيت تستضيف بعيد عن جهازك:** [Supabase](https://supabase.com/) أو [ElephantSQL](https://www.elephantsql.com/) (لهم free tiers محدودة).

### 6. Streamlit
- **الموقع الرسمي:** [streamlit.io](https://streamlit.io/)
- **التوثيق:** [Streamlit Docs](https://docs.streamlit.io/)
- **Streamlit Community Cloud** (لو حبيت تنشر الواجهة مجانًا): [share.streamlit.io](https://share.streamlit.io/)

---

## ملاحظة مهمة بخصوص الـ Rate Limits

بما إن Gemini الفري تير محدود بـ 15 طلب/دقيقة، لو هتختبر الـ pipeline بكثافة في الأسبوع 5 و6، حاول تحط delay بسيط بين الطلبات جوه n8n (Node زي "Wait") عشان تتجنب أي 429 errors وانت بتختبر.
