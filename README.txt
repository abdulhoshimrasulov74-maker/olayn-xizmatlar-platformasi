YAGONA PORTAL — STATIK CHROME VERSIYASI

ISHGA TUSHIRISH:
1. ZIP arxivni to'liq chiqarib oling (Extract All).
2. yagona-portal-html papkasini oching.
3. index.html faylini ikki marta bosing — Google Chrome yoki standart brauzerda ochiladi.
4. Internet talab qilinmaydi; rasm va ikonlar lokal SVG fayllar sifatida birga berilgan. Google Fonts internet bo'lsa yuklanadi, bo'lmasa tizim shriftidan foydalaniladi.

ISHLAYDIGAN DEMO FUNKSIYALAR:
- 40 ta xizmat kartasi, yo‘nalishlarga mos alohida fotosuratlar, qidiruv va kategoriya filtrlari
- O'zbek / Русский / English tillari
- Qorong'i / yorug' rejim
- Xizmat tafsilotlari oynasi
- Demo ariza yuborish va brauzer localStorage xotirasiga saqlash
- Mening arizalarim bo'limi
- Demo admin paneli: login admin, parol demo12345
- Admin arizalar holatini o'zgartirishi va o'chirishi mumkin
- Fikr bildirish formasi
- Toshkent ob-havosi Open-Meteo orqali internet mavjud bo‘lganda jonli yuklanadi
- my.gov.uz namunasi asosida kengaytirilgan mobil ilova va ko‘p ustunli pastki qism

MUHIM CHEKLOVLAR:
Bu mustaqil statik demo. Backend/server, markaziy ma'lumotlar ombori, rasmiy my.gov.uz integratsiyasi yoki haqiqiy davlat xizmatlariga ariza yuborish mavjud emas. localStorage ma'lumotlari faqat shu brauzer profilida saqlanadi. Admin paroli front-end kodida bo'lgani uchun real xavfsizlik bermaydi. Haqiqiy tizim uchun server API, autentifikatsiya va PostgreSQL kabi markaziy baza kerak.

Vercel:
Ushbu papkani GitHub'ga yuklab Vercel'da deploy qilish mumkin; index.html asosiy sahifa sifatida ochiladi. Statik demo ma'lumotlari har bir foydalanuvchining o'z brauzerida saqlanadi.

Rasmlar: assets/services/ papkasida 6 ta yo‘nalish rasmi va yuqoridagi tezkor xizmatlar uchun alohida tasvirlar bor. Xizmat kartalari kategoriya bo‘yicha mos rasmni avtomatik ko‘rsatadi. Internet talab qilinmaydi. Pastki qismda yo‘nalish kartalari, portal imkoniyatlari, statistik blok, ommabop xizmatlar va mobil ilova ko‘rinishi mavjud. QR ko‘rinishi faqat maket namunasi, haqiqiy yuklab olish havolasi emas.

Yangilanish: bosh sahifa yuqori qismi va xizmatlardan keyingi pastki bo‘limlar foydalanuvchi yuborgan my.gov.uz skrinshotlari asosida qayta joylashtirildi. Xizmatlar soni 40 taga oshirildi. Uch til qo‘llab-quvvatlanadi.


YANGILANGAN RASMLAR VA OB-HAVO
- 40 ta xizmat kartasining har birida alohida, xizmat mazmuniga mos rasm ishlatiladi.
- Tezkor xizmatlar qatoridagi rasmlar ham takrorlanmaydigan qilib almashtirilgan.
- Toshkent ob-havosi Open-Meteo API orqali olinadi: joriy harorat, holat, kunlik yuqori/past harorat, shamol va namlik.
- Ob-havo internet mavjud bo‘lganda yuklanadi va 15 daqiqada yangilanadi.
