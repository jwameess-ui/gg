<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>متجر الكاميرات</title>

<style>
body{
    margin:0;
    font-family:Tahoma,sans-serif;
    background:#f5f5f5;
}

header{
    background:#111;
    color:white;
    text-align:center;
    padding:40px 20px;
}

header h1{
    margin:0;
}

.products{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:20px;
    padding:30px;
}

.card{
    background:white;
    width:300px;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 4px 10px rgba(0,0,0,.15);
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
}

.card-content{
    padding:15px;
}

.price{
    color:#0a8f3d;
    font-size:22px;
    font-weight:bold;
}

.whatsapp{
    display:inline-block;
    background:#25D366;
    color:white;
    text-decoration:none;
    padding:12px 20px;
    border-radius:8px;
    margin-top:10px;
}

footer{
    background:#111;
    color:white;
    text-align:center;
    padding:20px;
}
</style>

</head>
<body>

<header>
    <h1>متجر الكاميرات الأمنية</h1>
    <p>كاميرات مراقبة لاسلكية وسلكية بأفضل الأسعار</p>
</header>

<section class="products">

<div class="card">
    <img src="https://images.unsplash.com/photo-1516035069371-29a1b244cc32" alt="">
    <div class="card-content">
        <h3>كاميرا واي فاي</h3>
        <p>دقة عالية وتحكم من الهاتف</p>
        <div class="price">150₪</div>
        <a class="whatsapp" href="https://wa.me/972500000000">اطلب الآن</a>
    </div>
</div>

<div class="card">
    <img src="https://images.unsplash.com/photo-1557324232-b8917d3c3dcb" alt="">
    <div class="card-content">
        <h3>كاميرا بشريحة SIM</h3>
        <p>تعمل بدون إنترنت منزلي</p>
        <div class="price">300₪</div>
        <a class="whatsapp" href="https://wa.me/972500000000">اطلب الآن</a>
    </div>
</div>

<div class="card">
    <img src="https://images.unsplash.com/photo-1563206767-5b18f218e8de" alt="">
    <div class="card-content">
        <h3>كاميرا 4G خارجية</h3>
        <p>مقاومة للمطر والغبار</p>
        <div class="price">400₪</div>
        <a class="whatsapp" href="https://wa.me/972500000000">اطلب الآن</a>
    </div>
</div>

</section>

<footer>
    جميع الحقوق محفوظة © 2026
</footer>

</body>
</html>