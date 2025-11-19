# Wear-vibes-
Online Store for Jackets, Shoes &amp; Hoodies in Urdu
import zipfile
import os

# Paths and filenames
zip_filename = '/mnt/data/wear_vibes_website.zip'
index_html_content = """<!DOCTYPE html>
<html lang="ur">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Wear Vibes — کپڑے اور جوتے</title>
  <meta name="description" content="Wear Vibes — جیکٹس، جوتے، ہُڈیز۔ پاکستان کی آن لائن اسٹور" />
  <style>
    :root{--bg:#1a1a2e;--card:#162447;--accent:#e43f5a;--muted:#a5a5a5}
    *{box-sizing:border-box}
    body{margin:0;font-family:Arial, sans-serif;background:var(--bg);color:#fff}
    header{background:var(--card);color:#fff;padding:20px 24px}
    .container{max-width:1100px;margin:0 auto;padding:20px}
    nav a{color:#fff;text-decoration:none;margin-left:16px;font-weight:600}

    .slider{position:relative;width:100%;height:300px;overflow:hidden;border-radius:12px;margin-bottom:24px}
    .slides{display:flex;transition:0.5s ease-in-out}
    .slide{min-width:100%;height:300px;background-size:cover;background-position:center}

    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-top:28px}
    @media (max-width:900px){.grid{grid-template-columns:repeat(2,1fr)}}
    @media (max-width:600px){.grid{grid-template-columns:1fr}}

    .card{background:var(--card);padding:15px;border-radius:12px;box-shadow:0 4px 12px rgba(0,0,0,0.2);display:flex;flex-direction:column}
    .card img{width:100%;height:220px;object-fit:cover;border-radius:8px}
    .card h3{margin:12px 0 6px;font-size:16px}
    .price{font-weight:800}
    .muted{color:var(--muted);font-size:13px}
    .btn{background:var(--accent);color:#fff;padding:10px 16px;border-radius:8px;text-decoration:none;font-weight:700;display:inline-block;text-align:center}

    footer{padding:30px 0;background:#0f0f1a;color:#fff;margin-top:40px}

    /* login/signup */
    .auth-form{background:var(--card);padding:20px;border-radius:12px;max-width:400px;margin:40px auto;box-shadow:0 6px 18px rgba(0,0,0,0.2)}
    .auth-form input{width:100%;padding:10px;margin-bottom:12px;border-radius:8px;border:1px solid #444;background:#1a1a2e;color:#fff}
    .auth-form button{width:100%;padding:10px;background:var(--accent);color:#fff;border:none;border-radius:8px;font-weight:700}

  </style>
</head>
<body>
<header>
  <div class="container nav">
    <div style="font-weight:700;font-size:22px">WEAR VIBES</div>
    <nav>
      <a href="#categories">کیٹیگریز</a>
      <a href="#products">مصنوعات</a>
      <a href="#login">لاگ ان / سائن اپ</a>
    </nav>
  </div>
</header>

<main class="container">
  <!-- Slider -->
  <section class="slider">
    <div class="slides" id="slides">
      <div class="slide" style="background-image:url('https://images.unsplash.com/photo-1541099649105-f69ad21f3246?auto=format&fit=crop&w=1200&q=80')"></div>
      <div class="slide" style="background-image:url('https://images.unsplash.com/photo-1528701800489-20be3c2ea5f4?auto=format&fit=crop&w=1200&q=80')"></div>
      <div class="slide" style="background-image:url('https://images.unsplash.com/photo-1602810318383-e386cc2a3a52?auto=format&fit=crop&w=1200&q=80')"></div>
    </div>
  </section>

  <!-- Categories -->
  <section id="categories">
    <h2>کیٹیگریز</h2>
    <div class="grid">
      <div class="card"><h3>جیکٹس</h3></div>
      <div class="card"><h3>جوتے</h3></div>
      <div class="card"><h3>ہُڈیز</h3></div>
    </div>
  </section>

  <!-- Products -->
  <section id="products">
    <h2>نمایاں مصنوعات</h2>
    <div class="grid" id="product-grid"></div>
  </section>

  <!-- Login / Signup -->
  <section id="login">
    <h2>لاگ ان / سائن اپ</h2>
    <form class="auth-form">
      <input placeholder="نام" required />
      <input placeholder="ای میل" type="email" required />
      <input placeholder="پاسورڈ" type="password" required />
      <button type="submit">سائن اپ کریں</button>
    </form>
  </section>

</main>

<footer>
  <div class="container">
    <div style="font-weight:700;font-size:18px">Wear Vibes</div>
    <div>جیکٹس • ہُڈیز • جوتے — پاکستان بھر میں تیز ترسیل</div>
    <small>© 2025 Wear Vibes</small>
  </div>
</footer>

<script>
  const slides = document.getElementById('slides');
  let index = 0;
  setInterval(()=>{
    index = (index + 1) % slides.children.length;
    slides.style.transform = `translateX(-${index*100}%)`;
  },3000);

  const products = [
    {id:1,title:'پریمیم جیکٹ',price:3500,cat:'جیکٹ',img:'https://images.unsplash.com/photo-1541099649105-f69ad21f3246?auto=format&fit=crop&w=500&q=80'},
    {id:2,title:'رننگ جوتے',price:4000,cat:'جوتے',img:'https://images.unsplash.com/photo-1528701800489-20be3c2ea5f4?auto=format&fit=crop&w=500&q=80'},
    {id:3,title:'کوژی ہُڈی',price:2500,cat:'ہُڈی',img:'https://images.unsplash.com/photo-1602810318383-e386cc2a3a52?auto=format&fit=crop&w=500&q=80'}
  ];
  const grid = document.getElementById('product-grid');
  function renderProducts(){
    grid.innerHTML='';
    products.forEach(p=>{
      const div = document.createElement('div'); div.className='card';
      div.innerHTML=`<img src='${p.img}' alt='${p.title}' /><h3>${p.title}</h3><p>Rs ${p.price}</p><a class='btn' href='#'>شامل کریں</a>`;
      grid.appendChild(div);
    });
  }
  renderProducts();
</script>
</body>
</html>
"""

# Create zip
with zipfile.ZipFile(zip_filename, 'w') as zipf:
    zipf.writestr('index.html', index_html_content)

zip_filename
