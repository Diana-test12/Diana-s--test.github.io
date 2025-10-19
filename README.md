<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Diana’s Beauty — Sugaring & Hair Removal</title>
  <meta name="description" content="Diana’s Beauty — professional sugaring hair removal, natural products, comfortable salon experience. Book online." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&family=Playfair+Display:wght@400;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#fffefc;
      --accent:#cfa07a;
      --muted:#8a8a8a;
      --dark:#222;
      --card:#fff;
      --radius:12px;
      --maxw:1100px;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family:Montserrat,system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial;
      color:var(--dark);
      background:linear-gradient(180deg,#fffefc 0%, #f7f4f1 100%);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.5;
    }
    a{color:var(--accent); text-decoration:none}
    header{
      position:sticky; top:0; z-index:40;
      backdrop-filter: blur(6px);
      background:rgba(255,255,255,0.6);
      border-bottom:1px solid rgba(0,0,0,0.04);
    }
    .navwrap{
      max-width:var(--maxw); margin:0 auto; display:flex; align-items:center; gap:20px;
      padding:14px;
    }
    .brand{display:flex; gap:10px; align-items:center}
    .logo{
      width:46px;height:46px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#e1b490);
      display:flex;align-items:center;justify-content:center;font-family:"Playfair Display"; color:#fff;font-weight:700;
      box-shadow:0 6px 20px rgba(203,140,97,0.18)
    }
    nav{margin-left:auto; display:flex; gap:14px; align-items:center}
    nav a{padding:8px 12px; border-radius:8px; font-weight:600; color:var(--dark)}
    .cta{background:var(--accent); color:#fff; padding:10px 14px; border-radius:10px; box-shadow:0 6px 14px rgba(203,140,97,0.18)}
    .hamburger{display:none; border:0; background:transparent; font-size:20px}
    main{max-width:var(--maxw); margin:28px auto; padding:0 18px}
    .hero{
      display:grid; grid-template-columns:1fr 420px; gap:28px; align-items:center; margin-top:6px;
    }
    .hero-left h1{font-family:"Playfair Display"; font-size:40px; margin:0 0 10px}
    .tag{color:var(--muted); margin-bottom:18px}
    .buttons{display:flex; gap:12px; margin-bottom:22px}
    .box{background:var(--card); border-radius:var(--radius); padding:18px; box-shadow:0 10px 30px rgba(30,30,30,0.04)}
    .card-img{width:100%; height:250px; border-radius:12px; object-fit:cover}
    .services{display:grid; grid-template-columns:repeat(3,1fr); gap:14px; margin-top:18px}
    .service{padding:12px; border-radius:10px; background:linear-gradient(180deg,#fff,#fffaf6); text-align:center}
    .service h4{margin:6px 0 4px}
    .price{font-weight:700; color:var(--accent)}
    .section{
      margin-top:28px;
      display:flex;
      gap:20px;
      align-items:flex-start;
    }
    .left{flex:1}
    .right{width:360px}
    .pricing-grid{display:grid; gap:12px}
    .price-card{display:flex; justify-content:space-between; padding:12px; border-radius:10px; background:#fff; box-shadow:0 8px 22px rgba(30,30,30,0.035)}
    .about p{color:var(--muted)}
    .gallery{display:grid; grid-template-columns:repeat(3,1fr); gap:8px}
    .gallery img{width:100%; height:150px; object-fit:cover; border-radius:8px}
    form label{display:block; font-size:13px; margin-bottom:6px; color:var(--muted)}
    input[type="text"], input[type="email"], textarea, select{
      width:100%; padding:10px 12px; border-radius:8px; border:1px solid #eee; font-size:15px;
    }
    textarea{min-height:120px; resize:vertical}
    .btn{display:inline-block; padding:10px 14px; border-radius:10px; background:var(--accent); color:#fff; font-weight:700; border:0}
    footer{margin-top:40px; padding:30px 0; text-align:center; color:var(--muted); font-size:14px}
    @media (max-width:980px){
      .hero{grid-template-columns:1fr; }
      nav{display:none}
      .hamburger{display:block; margin-left:auto}
      .services{grid-template-columns:repeat(2,1fr)}
      .gallery{grid-template-columns:repeat(2,1fr)}
      .right{width:100%}
    }
    @media (max-width:560px){
      .services{grid-template-columns:1fr}
      .gallery{grid-template-columns:1fr}
      .hero-left h1{font-size:32px}
    }
  </style>
</head>
<body>
  <header>
    <div class="navwrap">
      <div class="brand">
        <div class="logo">DB</div>
        <div>
          <div style="font-weight:700">Diana’s Beauty</div>
          <div style="font-size:12px;color:var(--muted)">Sugaring • Natural hair removal</div>
        </div>
      </div>

      <nav id="site-nav">
        <a href="#home">Home</a>
        <a href="#services">Services</a>
        <a href="#pricing">Pricing</a>
        <a href="#gallery">Gallery</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
        <a class="cta" href="#booking">Book</a>
      </nav>

      <button class="hamburger" id="menu-btn" aria-expanded="false" aria-controls="site-nav">☰</button>
    </div>
  </header>

  <main>
    <section id="home" class="hero">
      <div class="hero-left">
        <div style="color:var(--accent); font-weight:700; margin-bottom:6px">Professional Sugaring</div>
        <h1>Gentle. Natural. Long-lasting.</h1>
        <div class="tag">At Diana’s Beauty we specialize in sugaring hair removal — a gentle, natural alternative to waxing that respects your skin.</div>
        <div class="buttons">
          <a class="btn" href="#booking">Book an Appointment</a>
          <a href="#services" style="align-self:center; padding:10px 12px; border-radius:10px; border:1px solid rgba(0,0,0,0.06)">View Services</a>
        </div>

        <div style="display:flex; gap:12px; margin-top:8px">
          <div class="box" style="flex:1">
            <strong>Why Sugaring?</strong>
            <p style="margin:6px 0 0; color:var(--muted); font-size:14px">Made from sugar, lemon & water — gentle on skin, removes hair at root, less breakage, suitable for sensitive skin.</p>
          </div>
          <div class="box" style="width:180px; display:flex; flex-direction:column; justify-content:center; text-align:center;">
            <div style="font-size:22px; color:var(--accent); font-weight:700">Open Tues–Sat</div>
            <div style="color:var(--muted); font-size:14px">By appointment — afternoons & evenings available</div>
          </div>
        </div>

        <div class="section" style="margin-top:18px">
          <div class="left">
            <h3 id="services">Our Services</h3>
            <div class="services">
              <div class="service">
                <h4>Full Body Sugaring</h4>
                <div class="price">From £60</div>
                <p style="font-size:13px;color:var(--muted)">Full legs, arms, back & bikini. Tailored to your needs.</p>
              </div>
              <div class="service">
                <h4>Brazilian Sugaring</h4>
                <div class="price">£45</div>
                <p style="font-size:13px;color:var(--muted)">Precise, hygienic, and gentle — our specialty.</p>
              </div>
              <div class="service">
                <h4>Facial Sugaring</h4>
                <div class="price">From £18</div>
                <p style="font-size:13px;color:var(--muted)">Lip, brow, chin — smooth & clean lines.</p>
              </div>
            </div>
          </div>
          <div class="right">
            <img alt="Sugaring treatment in salon" class="card-img" src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?auto=format&fit=crop&w=900&q=60">
          </div>
        </div>

      </div>

      <aside class="box" style="height:100%; align-self:start;">
        <h3 style="margin-top:0" id="booking">Book an Appointment</h3>
        <p style="color:var(--muted); margin-top:0">Fast booking form — we’ll confirm by email or phone.</p>

        <!-- Replace the form action with your Formspree form ID, or your booking endpoint -->
        <form id="booking-form" action="https://formspree.io/f/your-form-id" method="POST" novalidate>
          <label for="name">Full name</label>
          <input id="name" name="name" type="text" required placeholder="e.g. Diana Smith">

          <label for="email">Email</label>
          <input id="email" name="email" type="email" required placeholder="you@example.com">

          <label for="service">Service</label>
          <select id="service" name="service" required>
            <option value="">Choose a service</option>
            <option>Brazilian Sugaring — £45</option>
            <option>Full Body Sugaring — from £60</option>
            <option>Facial Sugaring — from £18</option>
            <option>Bikini — £28</option>
          </select>

          <label for="date">Preferred date & time</label>
          <input id="date" name="date" type="text" placeholder="e.g. Wed 12 Nov, 3:30pm">

          <label for="notes">Notes (skin concerns, allergies, etc.)</label>
          <textarea id="notes" name="notes" placeholder="Let us know if you have sensitive skin, are pregnant, etc."></textarea>

          <input type="hidden" name="_subject" value="New booking from Diana's Beauty website">
          <div style="margin-top:12px; display:flex; gap:8px;">
            <button class="btn" type="submit">Request Booking</button>
            <button class="btn" type="button" style="background:#eee;color:var(--dark)" id="call-btn">Call us</button>
          </div>
          <p id="form-msg" style="margin-top:10px;color:var(--muted);font-size:13px">Or call: <strong>+44 20 7123 4567</strong></p>
        </form>
      </aside>
    </section>

    <section id="pricing" class="section">
      <div class="left box">
        <h3>Pricing</h3>
        <p style="color:var(--muted)">Transparent pricing — treatments adjusted to suit each client.</p>
        <div class="pricing-grid" style="margin-top:12px">
          <div class="price-card"><div>Brazilian Sugaring</div><div class="price">£45</div></div>
          <div class="price-card"><div>Bikini</div><div class="price">£28</div></div>
          <div class="price-card"><div>Full Legs</div><div class="price">£40</div></div>
          <div class="price-card"><div>Underarms</div><div class="price">£15</div></div>
          <div class="price-card"><div>Eyebrow shaping</div><div class="price">£12</div></div>
          <div class="price-card"><div>Chin / Lip</div><div class="price">£10</div></div>
        </div>
      </div>

      <aside class="right box about">
        <h3 id="about">About Diana’s Beauty</h3>
        <p><strong>Diana</strong> is a certified aesthetician with over 8 years experience in sugaring and skin care. We use natural sugar paste and follow strict hygiene standards. Our salon is calm, clean and welcoming — perfect for first-timers.</p>
        <p style="margin-top:12px"><strong>Address:</strong><br> 24 Rosewood Lane, London<br><strong>Phone:</strong> +44 20 7123 4567</p>
      </aside>
    </section>

    <section id="gallery" class="box" style="margin-top:22px">
      <h3>Gallery</h3>
      <div class="gallery" style="margin-top:10px">
        <!-- Replace these with your own photos -->
        <img alt="Salon interior" src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?auto=format&fit=crop&w=800&q=60">
        <img alt="Hands preparing sugaring paste" src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?auto=format&fit=crop&w=800&q=60">
        <img alt="Relaxing salon bed" src="https://images.unsplash.com/photo-1581791751209-2a5b8a3f1d8a?auto=format&fit=crop&w=800&q=60">
        <img alt="Close up skincare" src="https://images.unsplash.com/photo-1604610358065-2d9a9a3d6a6f?auto=format&fit=crop&w=800&q=60">
        <img alt="Wax or sugaring tools" src="https://images.unsplash.com/photo-1487412947147-5cebf100ffe7?auto=format&fit=crop&w=800&q=60">
        <img alt="Cosy salon lighting" src="https://images.unsplash.com/photo-1504600773775-9e0b4f84f576?auto=format&fit=crop&w=800&q=60">
      </div>
    </section>

    <section id="contact" class="section" style="margin-top:22px">
      <div class="left box">
        <h3>Contact</h3>
        <p style="color:var(--muted)">Have a question? Reach out and we’ll reply within 24–48 hours (often sooner!).</p>

        <form id="contact-form" action="https://formspree.io/f/your-form-id" method="POST" style="margin-top:10px">
          <label for="cname">Name</label>
          <input id="cname" name="name" type="text" required>

          <label for="cemail">Email</label>
          <input id="cemail" name="email" type="email" required>

          <label for="cmessage">Message</label>
          <textarea id="cmessage" name="message" required></textarea>

          <input type="hidden" name="_subject" value="Message from Diana's Beauty website">
          <div style="margin-top:10px">
            <button class="btn" type="submit">Send Message</button>
          </div>
        </form>
      </div>

      <aside class="right box">
        <h4>Find us</h4>
        <p style="color:var(--muted)">24 Rosewood Lane, London — small map below is a placeholder; replace with an embedded Google Maps or your map provider.</p>
        <div style="width:100%; height:200px; border-radius:8px; background:linear-gradient(90deg,#f0ebe6,#fff); display:flex;align-items:center;justify-content:center;color:var(--muted); font-weight:600">
          [Map Placeholder]
        </div>

        <div style="margin-top:12px; font-size:14px; color:var(--muted)">
          <div><strong>Phone:</strong> +44 20 7123 4567</div>
          <div style="margin-top:6px"><strong>Email:</strong> <a href="mailto:info@dianasbeauty.co.uk">info@dianasbeauty.co.uk</a></div>
        </div>
      </aside>
    </section>

    <footer>
      © <span id="year"></span> Diana’s Beauty — All rights reserved. Designed with care.
    </footer>
  </main>

  <script>
    // small interactive bits
    document.getElementById('year').textContent = new Date().getFullYear();

    // Mobile menu
    const menuBtn = document.getElementById('menu-btn');
    const nav = document.getElementById('site-nav');
    menuBtn.addEventListener('click', ()=>{
      const expanded = menuBtn.getAttribute('aria-expanded') === 'true';
      menuBtn.setAttribute('aria-expanded', String(!expanded));
      if(nav.style.display === 'flex') nav.style.display = 'none';
      else nav.style.display = 'flex';
      nav.style.flexDirection = 'column';
      nav.style.gap = '8px';
      nav.style.position = 'absolute';
      nav.style.right = '18px';
      nav.style.top = '64px';
      nav.style.background = 'rgba(255,255,255,0.98)';
      nav.style.padding = '12px';
      nav.style.borderRadius = '12px';
      nav.style.boxShadow = '0 10px 30px rgba(0,0,0,0.08)';
    });

    // Call button (for mobile quick call)
    document.getElementById('call-btn').addEventListener('click', ()=> {
      window.location.href = 'tel:+442071234567';
    });

    // Basic client validation / UX for booking form
    const bookingForm = document.getElementById('booking-form');
    const formMsg = document.getElementById('form-msg');
    bookingForm.addEventListener('submit', (e)=>{
      // If user didn't configure Formspree, show friendly message (we still allow submission)
      if (bookingForm.action.includes('your-form-id')) {
        e.preventDefault();
        formMsg.innerHTML = "Please replace the form action with your Formspree form URL (or integrate your booking provider). For now, please email <strong>info@dianasbeauty.co.uk</strong> or call +44 20 7123 4567 to request this appointment.";
      } else {
        // Let the form post — Formspree or configured endpoint will handle it.
        formMsg.textContent = "Sending…";
      }
    });

    // Progressive enhancement: make external links open new tab (mail and tel remain)
    document.querySelectorAll('a[href^="http"]').forEach(a=>{
      a.setAttribute('target','_blank');
      a.setAttribute('rel','noopener noreferrer');
    });
  </script>
</body>
</html>
