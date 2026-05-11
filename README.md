# New Project

صفحة ويب تعريفية لخدمات المكتب تشمل:

- تحرير الوثائق والملفات
- النسخ والطباعة وإدخال البيانات
- خدمات إدارية مساندة

## النشر عبر GitHub Pages

1. أنشئ مستودعاً جديداً في GitHub باسم `new-project`.
2. من داخل هذا المجلد شغّل الأوامر التالية:

```powershell
git add .
git commit -m "Add office services website"
git branch -M main
git remote add origin https://github.com/chilegue2/new-project.git
git push -u origin main
```

3. من GitHub افتح:

- `Settings`
- `Pages`

4. اختر:

- `Deploy from a branch`
- Branch: `main`
- Folder: `/ (root)`

بعد الحفظ سيكون رابط الموقع:

`https://chilegue2.github.io/new-project/`
