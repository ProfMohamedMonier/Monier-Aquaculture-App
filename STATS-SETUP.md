# عدّاد المستخدمين (مجاني وبدون بيانات شخصية)

التطبيق يرسل مرة يوميًا معرّفًا عشوائيًا مجهولًا (بدون اسم أو موقع أو قياسات) إلى جدول Google Sheets خاص بك. يمكن للمستخدم إيقافه من الإعدادات.

## الإعداد (5 دقائق)
1. أنشئ Google Sheet جديدًا، ثم Extensions ← Apps Script، والصق:

```js
function doGet(e){
  var s=SpreadsheetApp.getActiveSpreadsheet().getSheets()[0],p=e.parameter;
  if(p.id)s.appendRow([new Date(),p.id,p.v,p.l,p.d]);
  var n=s.getLastRow()>1?new Set(s.getRange(2,2,s.getLastRow()-1,1).getValues().flat()).size:0;
  return ContentService.createTextOutput(String(n));
}
```
2. Deploy ← New deployment ← Web app. Execute as: Me، Who has access: Anyone. انسخ الرابط.
3. افتح `www/index.html` وضع الرابط في `STATS_URL=""` (قرب أول السكربت)، ثم أعد بناء الـAPK.

## قراءة الأرقام
- عدد المستخدمين الفريدين: افتح الرابط في المتصفح مع `?stats=1` فيظهر الرقم، أو في الشيت: `=COUNTA(UNIQUE(B2:B))`
- النشطون اليوم: `=COUNTA(UNIQUE(FILTER(B2:B,E2:E=TEXT(TODAY(),"yyyy-mm-dd"))))`
