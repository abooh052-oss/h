# دليل رفع المشروع على الاستضافة

## خطوات الاستضافة

### 1. إعداد قاعدة البيانات
قبل رفع المشروع، تحتاج إلى إنشاء قاعدة بيانات PostgreSQL:

- **Neon.tech** (مجاني): https://neon.tech
- **Supabase** (مجاني): https://supabase.com  
- **Railway** (مجاني جزئياً): https://railway.app
- **Render** (مجاني جزئياً): https://render.com

### 2. الحصول على رابط قاعدة البيانات
بعد إنشاء قاعدة البيانات، ستحصل على رابط مثل:
```
postgresql://username:password@host:port/database_name
```

### 3. تعيين متغيرات البيئة
في موقع الاستضافة، أضف المتغير التالي:
- **اسم المتغير**: `DATABASE_URL`
- **القيمة**: رابط قاعدة البيانات الذي حصلت عليه

### 4. إعداد جداول قاعدة البيانات
بعد رفع المشروع، قم بتشغيل الأمر التالي لإنشاء الجداول:
```bash
npm run db:push
```

## مواقع الاستضافة المقترحة

### Vercel (مجاني)
1. ارفع المشروع على GitHub
2. اربط Repository بـ Vercel
3. أضف `DATABASE_URL` في Environment Variables
4. Deploy

### Railway (سهل الاستخدام)
1. اربط GitHub account
2. اختر Repository
3. أضف PostgreSQL database
4. أضف `DATABASE_URL` في Variables
5. Deploy

### Render (مستقر)
1. اربط GitHub account
2. إنشاء Web Service جديد
3. أضف PostgreSQL database
4. أضف `DATABASE_URL` في Environment Variables
5. Deploy

## مشاكل شائعة وحلولها

### خطأ "DATABASE_URL must be set"
- تأكد من أن المتغير `DATABASE_URL` مُعين بشكل صحيح
- تأكد من أن رابط قاعدة البيانات صحيح
- تحقق من أن قاعدة البيانات تعمل ويمكن الوصول إليها

### خطأ "relation does not exist"
- قم بتشغيل `npm run db:push` لإنشاء الجداول
- تأكد من أن ملف schema.ts محدث

### خطأ اتصال بقاعدة البيانات
- تحقق من أن عنوان IP الخاص بك مُدرج في whitelist قاعدة البيانات
- تأكد من أن كلمة المرور وباقي بيانات الاتصال صحيحة