<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Sathya — LiveBlog365</title>
  <meta name="description" content="Sathya's travel & adventures — itineraries, photos, and tips." />
  <!-- Basic styling (feel free to replace with Tailwind or your own stylesheet) -->
  <style>
    :root{
      --bg:#0f1724;
      --card:#0b1220;
      --muted:#94a3b8;
      --accent:#f97316;
      --glass: rgba(255,255,255,0.04);
      --radius:14px;
      --max:1100px;
      --gap:18px;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      background:linear-gradient(180deg,#071026 0%, #0b1220 100%);
      color:#e6eef8;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.45;
      padding:28px;
      display:flex;
      justify-content:center;
      font-size:16px;
    }
    .container{
      width:100%;
      max-width:var(--max);
    }

    /* Header */
    header{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:var(--gap);
      margin-bottom:22px;
    }
    .brand{
      display:flex;
      gap:12px;
      align-items:center;
    }
    .logo{
      width:52px;
      height:52px;
      border-radius:12px;
      background:linear-gradient(135deg,var(--accent),#ee7b2d);
      display:flex;
      align-items:center;
      justify-content:center;
      font-weight:700;
      color:#06101a;
      box-shadow:0 6px 18px rgba(0,0,0,0.45);
    }
    nav{
      display:flex;
      gap:16px;
      align-items:center;
    }
    nav a{
      color:var(--muted);
      text-decoration:none;
      padding:8px 12px;
      border-radius:10px;
      font-weight:600;
      transition:all .18s;
    }
    nav a:hover{ color:#fff; background:var(--glass); transform:translateY(-2px);}

    /* Hero */
    .hero{
      background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);
      padding:26px;
      border-radius:var(--radius);
      display:flex;
      gap:24px;
      align-items:center;
      margin-bottom:22px;
    }
    .hero-left{flex:1}
    .eyebrow{color:var(--accent);font-weight:700;font-size:13px;margin-bottom:8px}
    h1{margin:0;font-size:28px;line-height:1.08}
    p.lead{color:var(--muted);margin-top:10px;max-width:60%}
    .cta{margin-top:16px;display:flex;gap:12px}
    .btn{
      padding:10px 16px;border-radius:10px;border:0;cursor:pointer;font-weight:700;
      background:linear-gradient(90deg,var(--accent),#ffb38a); color:#06101a;
      box-shadow:0 8px 22px rgba(249,115,22,0.12);
    }
    .btn.secondary{
      background:transparent;color:var(--muted);border:1px solid rgba(255,255,255,0.04);
    }

    .hero-right{
      width:320px;
      min-width:220px;
      border-radius:12px;
      overflow:hidden;
      background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);
      box-shadow:0 6px 26px rgba(2,6,23,0.6);
    }
    .hero-right img{display:block;width:100%;height:100%;object-fit:cover}

    /* Grid for posts + sidebar */
    .main-grid{display:grid;grid-template-columns:2fr 1fr;gap:18px;margin-bottom:22px}
    @media (max-width:880px){ .main-grid{grid-template-columns:1fr} .hero{flex-direction:column} .hero-right{width:100%} p.lead{max-width:100%} nav{display:none} }

    /* Posts */
    .posts{display:grid;gap:16px}
    .post{
      background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);
      padding:14px;border-radius:12px;display:flex;gap:12px;align-items:flex-start;
    }
    .post .thumb{width:110px;height:78px;border-radius:10px;overflow:hidden;flex-shrink:0}
    .post .thumb img{width:100%;height:100%;object-fit:cover}
    .post h3{margin:0;font-size:16px}
    .post p{margin:6px 0 0;color:var(--muted);font-size:14px}

    /* Sidebar */
    .sidebar{display:flex;flex-direction:column;gap:12px}
    .card{background:var(--card);padding:14px;border-radius:12px}
    .small{font-size:13px;color:var(--muted)}
    .tags{display:flex;flex-wrap:wrap;gap:8px;margin-top:8px}
    .tag{padding:8px 10px;border-radius:999px;background:rgba(255,255,255,0.03);font-weight:700;font-size:13px}

    /* Gallery */
    .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
    .gallery img{width:100%;height:100px;object-fit:cover;border-radius:8px}

    /* Footer */
    footer{margin-top:18px;text-align:center;color:var(--muted);font-size:14px;padding:18px}

    /* Contact form */
    form input, form textarea{
      width:100%;padding:10px;border-radius:10px;border:1px solid rgba(255,255,255,0.04);
      background:transparent;color:inherit;margin-top:8px;
    }
    form button{margin-top:12px}
    /* Mobile nav button */
    .menu-btn{display:none;background:transparent;border:1px solid rgba(255,255,255,0.04);padding:8px;border-radius:10px;color:var(--muted)}
    @media (max-width:880px){ .menu-btn{display:inline-flex} }
    .mobile-nav{display:none;flex-direction:column;gap:8px;margin-top:12px}
    .mobile-nav a{padding:10px;border-radius:8px;background:rgba(255,255,255,0.02)}
    .show{display:flex}
  </style>
</head>
<body>
  <div class="container" id="site">
    <header>
      <div class="brand">
        <div class="logo">S</div>
        <div>
          <div style="font-weight:800">Sathya</div>
          <div style="font-size:12px;color:var(--muted)">LiveBlog365 — travel, photos & tips</div>
        </div>
      </div>

      <nav aria-label="Main navigation" id="mainNav">
        <a href="#home">Home</a>
        <a href="#posts">Blog</a>
        <a href="#gallery">Gallery</a>
        <a href="#contact">Contact</a>
      </nav>

      <button class="menu-btn" id="menuBtn" aria-expanded="false">☰</button>
    </header>

    <!-- mobile nav (hidden on desktop) -->
    <div id="mobileNav" class="mobile-nav" aria-hidden="true">
      <a href="#home">Home</a>
      <a href="#posts">Blog</a>
      <a href="#gallery">Gallery</a>
      <a href="#contact">Contact</a>
    </div>

    <!-- HERO -->
    <section class="hero" id="home">
      <div class="hero-left">
        <div class="eyebrow">Travel • Stories • Guides</div>
        <h1>Exploring the world, one post at a time.</h1>
        <p class="lead">Personal travel stories, itineraries, local tips, and photos from places I love. New posts every week — join the adventure.</p>
        <div class="cta">
          <button class="btn" id="subscribeBtn">Subscribe</button>
          <button class="btn secondary" onclick="document.getElementById('posts').scrollIntoView({behavior:'smooth'})">Read latest</button>
        </div>
      </div>
      <div class="hero-right" aria-hidden="true">
        <!-- replace with your hero image -->
        <img src="https://images.unsplash.com/photo-1501785888041-af3ef285b470?w=1200&q=60&auto=format&fit=crop" alt="scenic hero">
      </div>
    </section>

    <main class="main-grid">
      <section class="posts" id="posts" aria-labelledby="postsHeading">
        <h2 style="margin:0 0 6px 0">Latest posts</h2>

        <!-- Example post card -->
        <article class="post">
          <div class="thumb"><img src="https://images.unsplash.com/photo-1441974231531-c6227db76b6e?w=600&q=60&auto=format&fit=crop" alt="post 1"></div>
          <div>
            <h3>How to plan a 3-day trip to Ooty</h3>
            <p class="small">A compact itinerary with transport tips, food to try, and photo spots.</p>
          </div>
        </article>

        <article class="post">
          <div class="thumb"><img src="https://images.unsplash.com/photo-1470770903676-69b98201ea1c?w=600&q=60&auto=format&fit=crop" alt="post 2"></div>
          <div>
            <h3>Hidden waterfalls near Coimbatore</h3>
            <p class="small">Off-the-beaten-track waterfalls that are worth the short hike.</p>
          </div>
        </article>

        <article class="post">
          <div class="thumb"><img src="https://images.unsplash.com/photo-1526772662000-3f88f10405ff?w=600&q=60&auto=format&fit=crop" alt="post 3"></div>
          <div>
            <h3>Street-food guide: Chennai evening walk</h3>
            <p class="small">What to eat, where to find it, and how to stay safe while exploring.</p>
          </div>
        </article>

        <!-- You can duplicate the .post blocks or generate them via JS from JSON -->
      </section>

      <aside class="sidebar" aria-labelledby="sidebarHeading">
        <div class="card">
          <div style="display:flex;gap:12px;align-items:center">
            <img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?w=200&q=60&auto=format&fit=crop" alt="author" style="width:64px;height:64px;border-radius:12px;object-fit:cover">
            <div>
              <div style="font-weight:800">Sathya S</div>
              <div class="small">Travel blogger & photographer</div>
            </div>
          </div>
          <div style="margin-top:12px" class="small">I share short trip guides, local food finds and photo diaries from South India and beyond.</div>
        </div>

        <div class="card">
          <div style="font-weight:700">Popular tags</div>
          <div class="tags">
            <div class="tag">TamilNadu</div>
            <div class="tag">Food</div>
            <div class="tag">Hiking</div>
            <div class="tag">Photography</div>
            <div class="tag">Weekend</div>
          </div>
        </div>

        <div class="card">
          <div style="font-weight:700">Gallery</div>
          <div class="gallery" id="gallery">
            <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=600&q=60&auto=format&fit=crop" alt="g1">
            <img src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=600&q=60&auto=format&fit=crop" alt="g2">
            <img src="https://images.unsplash.com/photo-1517841905240-472988babdf9?w=600&q=60&auto=format&fit=crop" alt="g3">
            <img src="https://images.unsplash.com/photo-1469474968028-56623f02e42e?w=600&q=60&auto=format&fit=crop" alt="g4">
            <img src="https://images.unsplash.com/photo-1500534314209-a25ddb2bd429?w=600&q=60&auto=format&fit=crop" alt="g5">
            <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=600&q=60&auto=format&fit=crop" alt="g6">
          </div>
        </div>

        <div class="card">
          <div style="font-weight:700">Subscribe</div>
          <div class="small">Get new posts by email (example: subscribe button opens a modal)</div>
          <button class="btn" id="sidebarSubscribe">Subscribe</button>
        </div>
      </aside>
    </main>

    <!-- Contact / Footer -->
    <section class="card" id="contact" style="border-radius:14px">
      <h2 style="margin:0 0 6px 0">Contact</h2>
      <p class="small">Have a collaboration idea or a question? Drop a message below.</p>
      <form id="contactForm" style="margin-top:10px" onsubmit="return handleContact(event)">
        <label class="small">Name</label>
        <input type="text" id="name" required placeholder="Your name" />
        <label class="small">Email</label>
        <input type="email" id="email" required placeholder="you@example.com" />
        <label class="small">Message</label>
        <textarea id="message" rows="4" required placeholder="Hi — I'd like to..."></textarea>
        <button class="btn" type="submit">Send message</button>
        <div id="formMsg" class="small" style="margin-top:10px; color:var(--muted)"></div>
      </form>
    </section>

    <footer>
      © <span id="year"></span> Sathya — LiveBlog365 · Built with ❤️
    </footer>
  </div>

  <script>
    // small JS helpers (mobile nav, subscribe clicks, form stub)
    document.getElementById('year').textContent = new Date().getFullYear();

    const menuBtn = document.getElementById('menuBtn');
    const mobileNav = document.getElementById('mobileNav');
    menuBtn.addEventListener('click', () => {
      const expanded = menuBtn.getAttribute('aria-expanded') === 'true';
      menuBtn.setAttribute('aria-expanded', (!expanded).toString());
      if (mobileNav.classList.contains('show')) {
        mobileNav.classList.remove('show');
        mobileNav.setAttribute('aria-hidden','true');
      } else {
        mobileNav.classList.add('show');
        mobileNav.setAttribute('aria-hidden','false');
      }
    });

    // "subscribe" interactions (example)
    document.getElementById('subscribeBtn').addEventListener('click', () => {
      alert('Thanks for subscribing! (example) — wire up with Mailchimp/SendGrid or your server.');
    });
    document.getElementById('sidebarSubscribe').addEventListener('click', () => {
      alert('Sidebar subscribe (example). Replace with real subscription flow.');
    });

    // Contact form handler (example: prevents refresh; replace with AJAX)
    function handleContact(e) {
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const msg = document.getElementById('message').value.trim();
      const info = document.getElementById('formMsg');
      if (!name || !email || !msg) {
        info.style.color = '#fca5a5';
        info.textContent = 'Please fill all fields.';
        return false;
      }
      // Example: show a success message. Replace with fetch() to your backend.
      info.style.color = '#bbf7d0';
      info.textContent = 'Thanks — message sent! (demo only)';
      // Clear fields
      e.target.reset();
      return false;
    }

    // OPTIONAL: dynamic generation of posts from JSON (example)
    // const postsData = [ ... ]; generate DOM if you prefer JS-managed posts
  </script>
</body>
</html>
