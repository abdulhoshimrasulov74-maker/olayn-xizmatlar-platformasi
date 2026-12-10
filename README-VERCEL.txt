YAGONA PORTAL — VERCEL UCHUN

BU PAKET RASMLAR YO‘LLARINI TUZATISH UCHUN YANGILANDI.
Rasmlar endi domen boshidagi /assets yo‘liga qattiq bog‘lanmagan. HTML va JavaScript rasm yo‘llarini loyiha papkasiga nisbatan aniqlaydi. Shu sababli loyiha repository ichidagi ichki papkadan ham ochilganda rasmlar yo‘qolib qolmasligi kerak.

GITHUB + VERCEL GA JOYLASH:
1. ZIP faylni kompyuterga yuklab oling va Extract All qiling.
2. Ochilgan papkaning ICHIDAGI index.html, app.js, styles.css, vercel.json va assets papkasini GitHub repository bosh sahifasiga yuklang. ZIP faylning o‘zini yuklamang.
3. Vercel → Project → Settings → Build and Deployment bo‘limida Framework Preset = Other bo‘lsin.
4. Agar fayllar GitHub repository boshida turgan bo‘lsa Root Directory = ./ bo‘lsin.
   Agar fayllar, masalan, yagona-vercel-final nomli ichki papkada turgan bo‘lsa Root Directory sifatida aynan shu papkani tanlang.
5. Build Command va Output Directory maydonlarini bo‘sh/default qoldiring. So‘ng Redeploy qiling.

TEKSHIRUV:
Deploy tugagach saytingiz domeni oxiriga quyidagini qo‘shib oching:
/assets/services/service-01.webp
Agar alohida rasm ochilsa, Vercel statik rasm faylini topyapti. Keyin asosiy saytni Ctrl+F5 bilan yangilang.
Agar bu manzil 404 bersa, Vercel Root Directory noto‘g‘ri tanlangan yoki assets papkasi GitHub repository ichiga yuklanmagan. Bunday holatda Root Directory ni assets papkasi va index.html birga turgan joyga moslang.

OB-HAVO:
Toshkent ob-havosi internet orqali Open-Meteo API dan olinadi. Internet yoki API vaqtincha ishlamasa, ob-havo bo‘limida ma’lumot mavjud emasligi ko‘rsatiladi.

ESLATMA:
Bu mustaqil demo portal; haqiqiy davlat xizmatlari tizimiga ulanmagan. Demo arizalar brauzer localStorage xotirasida saqlanadi.
