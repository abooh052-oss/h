# دليل رفع تطبيق BizChat على Render

## الخطوات المطلوبة:

### 1. إعداد المشروع
1. ارفع كود المشروع على GitHub
2. اذهب إلى [Render.com](https://render.com)
3. قم بإنشاء حساب أو تسجيل الدخول

### 2. إنشاء قاعدة بيانات PostgreSQL
1. في Render Dashboard، اختر "New" ثم "PostgreSQL"
2. اختر اسم قاعدة البيانات: `bizchat-database`
3. اختر خطة مجانية (Free)
4. انقر على "Create Database"
5. انسخ `DATABASE_URL` من تفاصيل قاعدة البيانات

### 3. إنشاء Web Service
1. في Render Dashboard، اختر "New" ثم "Web Service"
2. اربط حسابك بـ GitHub واختر المشروع
3. قم بتعبئة الإعدادات التالية:

#### إعدادات Build & Deploy:
```
Name: bizchat-app
Runtime: Node
Build Command: npm ci && npm run build
Start Command: npm start
```

#### متغيرات البيئة (Environment Variables):
```
NODE_ENV=production
PORT=10000
DATABASE_URL=[الرابط الذي نسخته من قاعدة البيانات]
```

### 4. إعدادات إضافية
في قسم "Advanced"، تأكد من:
- Instance Type: Free
- Auto-Deploy: Yes

### 5. Deploy
انقر على "Create Web Service" وانتظر حتى يكتمل البناء والنشر.

## ملاحظات مهمة:

### إذا واجهت أخطاء في البناء:
1. تأكد من أن `DATABASE_URL` محدد بشكل صحيح
2. تحقق من أن جميع الملفات موجودة في المشروع
3. راجع logs البناء للحصول على تفاصيل الأخطاء

### الملفات المطلوبة للنشر:
- `package.json` - يحتوي على dependencies والـ scripts
- `server/` - ملفات الخادم
- `client/` - ملفات الواجهة الأمامية
- `shared/` - الملفات المشتركة
- `vite.config.ts` - إعدادات Vite

### أخطاء شائعة وحلولها:

#### خطأ "Cannot resolve entry module":
- تأكد من وجود ملف `client/index.html`
- تحقق من صحة إعدادات Vite

#### خطأ قاعدة البيانات:
- تأكد من أن `DATABASE_URL` محدد
- تحقق من اتصال قاعدة البيانات

#### خطأ Port:
- استخدم `process.env.PORT` في الكود
- تأكد من أن الخادم يستمع على `0.0.0.0`

## البيئة الآمنة (Safe Mode):
التطبيق يعمل حتى بدون قاعدة بيانات في وضع آمن باستخدام ذاكرة محلية. هذا يضمن عمل التطبيق حتى لو فشل الاتصال بقاعدة البيانات.

## روابط مفيدة:
- [Render Documentation](https://render.com/docs)
- [Node.js على Render](https://render.com/docs/node-version)
- [PostgreSQL على Render](https://render.com/docs/databases)