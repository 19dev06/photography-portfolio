<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>ShutterFrame Photography — Dev Sharma</title>
  <style>
    /* Simple serif look like the screenshot */
    body { font-family: "Times New Roman", Times, serif; margin:18px; color:#111; background:#fff; }
    header { text-align:center; }
    header h1 { font-size:26px; font-weight:700; margin:0; }
    header p.lead { margin:6px 0 12px; font-size:13px; color:#333; }
    nav { text-align:center; margin-bottom:10px; }
    nav a { margin:0 6px; text-decoration:underline; color:#112; font-size:13px; }
    hr.sep { border:0; height:1px; background:#ddd; margin:12px 0; }
    h2 { font-size:18px; margin:10px 0; }
    .content { max-width:940px; margin:0 auto; }
    .section { margin-bottom:14px; }
    ul, ol { margin:8px 0 8px 22px; }
    label { display:block; font-size:13px; margin:6px 0 4px; }
    input[type=text], input[type=email], select, textarea, input[type=tel], input[type=date] {
      width:260px; padding:6px; font-family:inherit; font-size:13px;
      border:1px solid #bbb; box-sizing:border-box;
    }
    textarea { height:70px; }
    .btn { margin-top:8px; padding:6px 8px; font-size:13px; }
    .testimonial { border-top:1px solid #ddd; padding-top:8px; margin-top:8px; }
    .testi p { margin:6px 0; }
    footer { text-align:center; font-size:12px; color:#666; margin-top:18px; }
    .contact-block { font-size:13px; line-height:1.3; }
    /* make small adjustments for narrow screens */
    @media (max-width:520px){
      input[type=text], input[type=email], input[type=tel], select { width:100%; max-width:320px; }
      .content { padding:0 6px; }
    }
  </style>
</head>
<body>
  <div class="content">
    <header>
      <h1>ShutterFrame Photography</h1>
      <p class="lead">"Capturing Moments That Last Forever"</p>
      <nav>
        <a href="#">Home</a> |
        <a href="#">Gallery</a> |
        <a href="#">Categories</a> |
        <a href="#">Book a Session</a> |
        <a href="#">Contact</a>
      </nav>
    </header>

    <hr class="sep" />

    <section class="section about">
      <h2>About Me</h2>
      <p>Hello! I'm <strong>Dev Sharma</strong>, a freelance photographer who loves to capture the beauty of people, nature, and moments through the lens. I specialize in portrait, landscape, wedding, and wildlife photography. Welcome to my portfolio — a small showcase of my work and passion.</p>
    </section>

    <section class="section categories">
      <h2>Photography Categories</h2>
      <ul>
        <li>Portrait Photography</li>
        <li>Wedding Photography</li>
        <li>Nature & Landscape Photography</li>
        <li>Wildlife Photography</li>
        <li>Product Photography</li>
      </ul>
    </section>

    <hr class="sep" />

    <section class="section booking">
      <h2>Book a Photography Session</h2>

      <form action="#" method="post" onsubmit="alert('Form submitted (demo)'); return false;">
        <label>Your Name:
          <input type="text" name="name" placeholder="Your name" />
        </label>

        <label>Email:
          <input type="email" name="email" placeholder="you@example.com" />
        </label>

        <label>Phone Number:
          <input type="tel" name="phone" placeholder="Phone number" />
        </label>

        <label>Select Photography Type:
          <select name="type">
            <option>Portrait</option>
            <option>Wedding</option>
            <option>Nature</option>
            <option>Wildlife</option>
            <option>Product</option>
          </select>
        </label>

        <label>Preferred Date:
          <input type="date" name="date" />
        </label>

        <label>Additional Details:
          <textarea name="details" placeholder="Any important notes..."></textarea>
        </label>

        <input class="btn" type="submit" value="Book Now" />
      </form>
    </section>

    <hr class="sep" />

    <section class="section testimonials">
      <h2>Client Testimonials</h2>

      <div class="testimonial testi">
        <p><strong>Neha Sharma:</strong> "Dev captured our wedding moments beautifully. Every photo tells a story!"</p>
        <p><strong>Ravi Patel:</strong> "Amazing portrait session. I loved how natural and professional the pictures looked!"</p>
        <p><strong>Anita Verma:</strong> "His nature shots are breathtaking! Highly recommend him for photography work."</p>
      </div>
    </section>

    <hr class="sep" />

    <section class="section contact">
      <h2>Contact Information</h2>
      <div class="contact-block">
        <p><strong>Photographer:</strong> Dev Sharma</p>
        <p><strong>Email:</strong> <a href="mailto:dev069975@gmail.com">dev069975@gmail.com</a></p>
        <p><strong>Phone:</strong> 7982737536</p>
        <p><strong>Instagram:</strong> @shutterframephoto</p>
        <p><strong>Location:</strong> Ghaziabad, India</p>
      </div>
    </section>

    <footer>
      © 2025 ShutterFrame Photography | Created by a B.Tech 1st Year Student
    </footer>
  </div>
</body>
</html>
