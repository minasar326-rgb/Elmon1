# TODO: تحسينات نظام الحضور والتقارير

## ✅ الخطة المعتمدة
- [x] تسجيل حضور: كود الطالب فقط + auto date/year/month/day
- [x] شهور ثابتة 12 (عربي) × سنوات ديناميك (حالية+10)  
- [x] تقارير preview فوري + "غائب كل الحصص"
- [x] الشهر يثبت بعد الاختيار

## خطوات التنفيذ
1. [✅] تعديل index.html: 
   - تبسيط نموذج الحضور لكود الطالب فقط (number input)
   - تحضير dropdowns للشهور/السنوات الثابتة
2. [✅] تعديل script.js:
   - registerAttendance: كود فقط + new Date() auto-fill (fullDate, year, monthNum, dayNum, dayName)
   - populateFixedMonths: 12 شهر عربي × 10 سنوات ديناميك
   - persist month/year via sessionStorage (lastStudentMonth, lastYear)
   - dynamic years dropdown (populateYears)
   - immediate preview trigger
3. [ ] اختبار:
   - تسجيل حضور بكود فقط (auto date fields)
   - dropdown شهور ثابت/مثبت لا يرجع "اختر"
   - preview فوري + "غائب كل الحصص"
4. [ ] ✅ إنهاء المهمة

## ملاحظات
- Firebase يخزن monthNum (1-12), year كرقم
- data.js جاهز (generateExpectedMonthlySessions لـ12 حصة/شهر)

