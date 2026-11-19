<html>
<body>
<!--StartFragment--><h1><span>EduWeb — Rollar va huquqlar</span></h1><h2><span>1. Maqsad</span></h2><p><span>EduWeb platformasida har bir foydalanuvchiga uning vazifasiga mos huquqlar beriladi. Talaba darsliklardan foydalanadi, o‘qituvchi darslik va testlar yaratadi, administrator esa platformani boshqaradi.</span></p><h2><span>2. Rollar va huquqlar jadvali</span></h2>
Harakat | Talaba | O‘qituvchi | Administrator | API manzili
-- | -- | -- | -- | --
Tizimga kirish | Ha | Ha | Ha | POST /api/auth/login
Darsliklar ro‘yxatini ko‘rish | Ha | Ha | Ha | GET /api/books
PDF darslikni ko‘rish | Ha | Ha | Ha | GET /api/books/{id}
PDF darslik yuklash | Yo‘q | Ha | Ha | POST /api/books
Test yaratish | Yo‘q | Ha | Ha | POST /api/tests
Test ishlash | Ha | Yo‘q | Yo‘q | POST /api/tests/{id}/submit
O‘z natijalarini ko‘rish | Faqat o‘zinikini | Yo‘q | Ha | GET /api/results/my
Foydalanuvchilarni boshqarish | Yo‘q | Yo‘q | Ha | GET /api/users
Darslikni o‘chirish | Yo‘q | Faqat o‘zinikini | Ha | DELETE /api/books/{id}
Barcha test natijalarini ko‘rish | Yo‘q | Faqat o‘z testlarinikini | Ha | GET /api/results

<h2><span>3. Xavfsizlik qoidalari</span></h2><ul><li><p><span>Talaba faqat o‘zining test natijalarini ko‘ra oladi.</span></p></li><li><p><span>O‘qituvchi faqat o‘ziga tegishli darslik va testlarni boshqaradi.</span></p></li><li><p><span>Administrator barcha foydalanuvchilarni boshqarish huquqiga ega.</span></p></li><li><p><span>Ruxsatsiz foydalanuvchilar himoyalangan API manzillaridan foydalana olmaydi.</span></p></li><li><p><span>Barcha maxfiy ma'lumotlar himoyalangan holda saqlanadi.</span></p></li></ul><h2><span>4. Xulosa</span></h2><p><span>EduWeb platformasida rollar va huquqlarni ajratish orqali foydalanuvchilar xavfsizligini ta'minlash mumkin. Har bir rolga faqat o‘z vazifasini bajarish uchun zarur bo‘lgan huquqlar beriladi. Bu tizimdagi ma'lumotlarning himoyalanishiga yordam beradi.</span></p><!--EndFragment-->
</body>
</html>