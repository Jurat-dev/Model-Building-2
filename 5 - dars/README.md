Pie chart

Parametrlar
x (1 o‘lchamli massivga o‘xshash) — Har bir bo‘lakning o‘lchami.

explode (massivga o‘xshash, standart: None) — Agar None bo‘lmasa, len(x) uzunlikdagi massiv bo‘lib, har bir bo‘lakni markazdan radiusning qaysi ulushiga surish (ajratib ko‘rsatish) kerakligini belgilaydi.

labels (list, standart: None) — Har bir bo‘lak uchun yozuvlar (nomlar) ketma-ketligi.

colors (rang yoki ranglar ro‘yxati, standart: None) — Diagrammada ketma-ket ishlatiladigan ranglar. Agar None bo‘lsa, joriy faol ranglar to‘plamidan foydalaniladi.

hatch (str yoki list, standart: None) — Barcha bo‘laklarga yoki navbatma-navbat qo‘llaniladigan shtrixlash naqshi (Hatch style reference ga qarang). 3.7-versiyada qo‘shilgan.

autopct (None, str yoki callable, standart: None) — Agar None bo‘lmasa, bo‘laklar ichida ularning raqamli qiymatini (foizini) ko‘rsatish uchun ishlatiladigan satr yoki funksiya. Format satri berilsa, yozuv fmt % pct ko‘rinishida chiqadi.

pctdistance (float, standart: 0.6) — autopct yaratgan matnning radius bo‘yicha markazdan nisbiy masofasi. Matnni doira tashqarisida chiqarish uchun pctdistance > 1 qiling. autopct None bo‘lsa, bu parametr e’tiborga olinmaydi.

labeldistance (float yoki None, standart: 1.1) — Nomlar (labels) chiziladigan radius bo‘yicha nisbiy masofa. Ularni doira ichiga joylashtirish uchun labeldistance < 1 qiling. Agar None bo‘lsa, nomlar diagrammada chiqmaydi, lekin legend (shartli belgilar) uchun saqlanadi.

shadow (bool yoki dict, standart: False) — Diagramma ostida soya chizish-chizmaslikni belgilaydi. Agar dict berilsa, undagi xususiyatlar Shadow obyektiga uzatiladi. 3.8-versiyada dict qo‘llab-quvvatlana boshlagan.

startangle (float, standart: 0 daraja) — Diagrammaning boshlang‘ich qismi x o‘qidan soat strelkasiga qarshi necha darajaga burilishini belgilaydi.

radius (float, standart: 1) — Doira radiusi.

counterclock (bool, standart: True) — Bo‘laklar yo‘nalishini belgilaydi: soat strelkasiga qarshi (True) yoki soat strelkasi bo‘yicha (False).

wedgeprops (dict, standart: None) — Har bir bo‘lak (patches.Wedge) ga uzatiladigan argumentlar lug‘ati. Masalan, wedgeprops = {'linewidth': 3} chegara chiziqlari qalinligini 3 ga teng qiladi. Standart holatda clip_on=False. Boshqa parametrlar bilan ziddiyat yuzaga kelsa, wedgeprops ustunlik qiladi.

textprops (dict, standart: None) — Matn obyektlariga (Text) uzatiladigan argumentlar lug‘ati.

center ((float, float), standart: (0, 0)) — Diagramma markazining koordinatalari.

frame (bool, standart: False) — Agar True bo‘lsa, diagramma bilan birga koordinata o‘qlari ramkasini ham chizadi.

rotatelabels (bool, standart: False) — Agar True bo‘lsa, har bir yozuvni tegishli bo‘lak burchagiga moslab buradi.

normalize (bool, standart: True) — True bo‘lsa, sum(x) == 1 bo‘lishi uchun x ni normallashtirib, har doim to‘liq doira hosil qiladi. False bo‘lsa va sum(x) <= 1 bo‘lsa, qisman doira chizadi; sum(x) > 1 bo‘lganda esa ValueError xatosini qaytaradi.

data (indekslanadigan obyekt, ixtiyoriy) — Agar berilsa, x, explode, labels, colors parametrlari satr (s) sifatida qabul qilinib, data[s] tarzida o‘qiladi.

Qaytariladigan qiymat (Returns)
PieContainer — Barcha bo‘laklar (patches) va ular bilan bog‘liq matn obyektlarini o‘z ichiga oluvchi konteyner. (3.11-versiyada o‘zgartirilgan: avval bo‘laklar va matnlar tuple ko‘rinishida qaytarilardi.)

Eslatmalar
Bu axes.Axes.pie funksiyasining pyplot o‘rami (pyplot wrapper) hisoblanadi.

Doiraviy diagramma shakl va o‘qlar kvadrat bo‘lganda yoki tomonlar nisbati teng bo‘lganda eng yaxshi ko‘rinadi. Bu metod o‘qlar nisbatini "equal" qilib o‘rnatadi (uni Axes.set_aspect orqali boshqarish mumkin).



Bar Chart


Parametrlar
x (float yoki massivga o‘xshash) — Ustunlarning x koordinatalari. Tekislash uchun align parametriga ham qarang. Ustunlar ko‘pincha kategoriyali ma’lumotlar (ya’ni ustunlar ostidagi matnli yozuvlar) uchun ishlatiladi. x ga to‘g‘ridan-to‘g‘ri satrlar ro‘yxatini berish mumkin: bar(['A', 'B', 'C'], [1, 2, 3]) — bu bar(range(3), [1, 2, 3], tick_label=['A', 'B', 'C']) yozuviga qaraganda qisqaroq va qulayroq. Agar nomlar takrorlanmasa, ular bir xil natija beradi. Takrorlanuvchi qiymatlar bo‘lsa, ular bitta x koordinatasiga tushib, ustunlar ustma-ust chiziladi.

height (float yoki massivga o‘xshash) — Ustun(lar)ning balandligi. Agar bottom o‘lchov birliklariga ega bo‘lsa (masalan, datetime), height ham unga mos farq birligida bo‘lishi kerak (masalan, timedelta).

width (float yoki massivga o‘xshash, standart: 0.8) — Ustun(lar)ning kengligi. Agar x o‘lchov birliklariga ega bo‘lsa, width ham x qiymatlari atrofidagi mos farq birligida bo‘lishi kerak.

bottom (float yoki massivga o‘xshash, standart: 0) — Ustun(lar)ning pastki tomonidagi y koordinatasi.

align ({'center', 'edge'}, standart: 'center') — Ustun asosini x koordinatalariga nisbatan tekislash:

'center': ustun asosini x nuqtasining markaziga tekislaydi.

'edge': ustunlarning chap chetini x nuqtalariga tekislaydi (o‘ng chetiga tekislash uchun manfiy width va align='edge' bering).

Qaytariladigan qiymat (Returns)
BarContainer — Barcha ustunlar va (agar berilgan bo‘lsa) xatolik chiziqlarini (errorbars) o‘z ichiga oluvchi konteyner.

Boshqa parametrlar (Other Parameters)
color (rang yoki ranglar ro‘yxati, ixtiyoriy) — Ustunlarning ichki rangi (facecolor ning qisqa nomi; ikkalasi ham berilsa, facecolor ustunlik qiladi).

facecolor (rang yoki ranglar ro‘yxati, ixtiyoriy) — Ustunlarning ichki yuzasi rangi.

edgecolor (rang yoki ranglar ro‘yxati, ixtiyoriy) — Ustunlarning chegara chizig‘i rangi.

linewidth (float yoki massivga o‘xshash, ixtiyoriy) — Ustun chegara chiziqlarining qalinligi (0 bo‘lsa, chegara chizilmaydi).

tick_label (str yoki satrlar ro‘yxati, ixtiyoriy) — Ustunlar ostidagi yozuvlar. Standart: None (raqamli yozuvlar ishlatiladi).

label (str yoki satrlar ro‘yxati, ixtiyoriy) — Legend (shartli belgilar) uchun yozuv. Ro‘yxat berilsa, uning uzunligi x bilan bir xil bo‘lishi kerak. (Maslahat: ustunlarning tepasiga qiymat yozish uchun bar_label dan foydalaning.)

xerr, yerr (float yoki massiv, ixtiyoriy) — Agar None bo‘lmasa, ustun uchlariga gorizontal / vertikal xatolik chiziqlarini (errorbars) qo‘shadi.

ecolor (rang yoki ranglar ro‘yxati, standart: 'black') — Xatolik chiziqlarining rangi.

capsize (float, standart: 0.0) — Xatolik chizig‘i uchidagi qalpoqchalar uzunligi (nuqtalarda).

error_kw (dict, ixtiyoriy) — errorbar metodiga uzatiladigan qo‘shimcha parametrlar lug‘ati.

log (bool, standart: False) — True bo‘lsa, y o‘qini logarifmik shkalaga o‘tkazadi.

data (indekslanadigan obyekt, ixtiyoriy) — Agar berilsa, barcha parametrlar data[s] ko‘rinishida satr kalitlarini qabul qiladi.

**kwargs — Rectangle xususiyatlari (masalan: alpha — shaffoflik, hatch — shtrixlash naqshi {'/', '\\', '|', '-', '+', 'x', 'o', 'O', '.', '*'}, linestyle — chiziq turi va boshqalar).

Eslatma
Bu axes.Axes.bar funksiyasining pyplot o‘rami (pyplot wrapper) hisoblanadi.

Ustma-ust joylashgan ustunli diagramma (stacked bar chart) chizish uchun har bir ustunga alohida bottom qiymatlarini berish kifoya.