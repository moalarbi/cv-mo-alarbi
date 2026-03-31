# CV Landing Page - GitHub Pages Ready

## الملفات
- `index.html`
- `styles.css`
- `assets/profile.jpg`

## طريقة الرفع على GitHub Pages
1. أنشئ Repository جديد على GitHub.
2. ارفع كل الملفات كما هي داخل المستودع.
3. ادخل إلى: `Settings > Pages`
4. في خانة Source اختر:
   - **Deploy from a branch**
   - Branch: `main`
   - Folder: `/root`
5. احفظ الإعدادات.
6. انتظر دقيقة أو دقيقتين وسيظهر الرابط المباشر.

## تعديل رابط ملف PDF
داخل `index.html` ابحث عن هذا السطر:
```html
<a class="btn btn-secondary" href="#" ...>تحميل السيرة PDF</a>
```
واستبدل `#` برابط ملف الـ PDF الحقيقي داخل المستودع، مثال:
```html
<a class="btn btn-secondary" href="Mohamed-Alarbi-CV.pdf" download>تحميل السيرة PDF</a>
```

## تعديل النصوص
كل النصوص الأساسية موجودة داخل `index.html` ويمكن تعديلها بسهولة.
