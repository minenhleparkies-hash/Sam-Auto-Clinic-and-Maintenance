
# Sam-Auto-Clinic-and-Maintenance<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SAM AUTO CLINIC AND MAINTENANCE | Pretoria</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{font-family:Arial,sans-serif;line-height:1.6;color:#333}
  header{background:#1a1a1a;color:#fff;padding:1rem;text-align:center}
  nav ul{list-style:none;display:flex;justify-content:center;gap:2rem;margin-top:0.5rem;flex-wrap:wrap}
  nav a{color:#fff;text-decoration:none}
  nav a:hover{color:#ff6600}
  .hero{background:url('https://images.unsplash.com/photo-1486262715619-67b85e0b08d3?q=80&w=1200') center/cover;height:380px;display:flex;align-items:center;justify-content:center;color:#fff;text-align:center}
  .hero h2{font-size:2rem;text-shadow:2px 2px 4px #000}
  .btn{background:#ff6600;color:#fff;padding:12px 24px;border-radius:5px;text-decoration:none;border:none;cursor:pointer;display:inline-block;margin-top:1rem}
  .btn:hover{background:#e55a00}
  .container{max-width:1100px;margin:2rem auto;padding:0 1rem}
  .services{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1.5rem;margin:2rem 0}
  .service-card{border:1px solid #ddd;padding:1rem;border-radius:8px;text-align:center}
  .service-card img{width:100%;height:200px;object-fit:cover;border-radius:5px}
  .price{color:#ff6600;font-weight:bold;margin-top:0.5rem}
  .about{background:#f5f5f5;padding:2rem;border-radius:8px;margin:2rem 0}
  
  /* Sign In Table Styles */
  .login-section{background:#fff;border:1px solid #ddd;border-radius:8px;padding:2rem;margin:2rem 0}
  .login-section h2{text-align:center;margin-bottom:1rem}
  table{margin:0 auto;border-spacing:12px}
  table td{vertical-align:middle}
  table label{font-weight:bold}
  table input{padding:10px;border:1px solid #ccc;border-radius:5px;width:280px}
  table input:focus{border-color:#ff6600;outline:none}
  
  .contact{display:grid;grid-template-columns:1fr 1fr;gap:2rem;margin:2rem 0}
  footer{background:#1a1a1a;color:#fff;text-align:center;padding:1.5rem;margin-top:2rem}
  
  @media(max-width:768px){
    nav ul{flex-direction:column;gap:0.5rem}
    .contact{grid-template-columns:1fr}
    table input{width:100%}
  }
</style>
</head>
<body>

<header>
  <h1>SAM AUTO CLINIC AND MAINTENANCE</h1>
  <p>Your trusted car maintenance experts in Pretoria</p>
  <nav>
    <ul>
      <li><a href="#services">Services</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#login">Client Login</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>
</header>

<section class="hero">
  <div>
    <h2>Keep Your Car Running Like New</h2>
    <p>Professional maintenance, diagnostics & repairs</p>
    <a href="tel:+27123456789" class="btn">Book Now: 012 345 6789</a>
  </div>
</section>

<main class="container">

  <section id="services">
    <h2>Our Services</h2>
    <div class="services">
      <div class="service-card">
        <img src="https://www.drivenracingoil.com/cdn/shop/articles/drivenracingoil-343881-changing-old-oil-blogbanner1.jpg?v=1741021476" alt="Oil Change">
        <h3>Oil Change</h3>
        <p>Synthetic or conventional oil + filter replacement + fluid top-up</p>
        <p class="price">From R350</p>
      </div>
      <div class="service-card">
        <img src="https://www.rmauto.com/Files/Images/Blog/AdobeStock_55328545___Resized.jpg" alt="Brake Service">
        <h3>Brake Service</h3>
        <p>Pad replacement, disc skimming, full brake system inspection</p>
        <p class="price">From R650</p>
      </div>
      <div class="service-card">
        <img src="https://www.mannautoservices.co.uk/wp-content/uploads/2025/01/AdobeStock_46733723-1536x1024.jpg" alt="Engine Diagnostics">
        <h3>Engine Diagnostics</h3>
        <p>Computer scan to identify warning lights & performance issues</p>
        <p class="price">From R450</p>
      </div>
    </div>
  </section>

  <section id="about" class="about">
    <h2>About Us</h2>
    <p>With over 15 years of experience, SAM AUTO CLINIC AND MAINTENANCE delivers reliable, affordable car care in Pretoria, Gauteng. Our certified mechanics use genuine parts and modern diagnostic tools to keep your vehicle safe and roadworthy.</p>
  </section>

  <!-- SIGN IN TABLE ROW SECTION -->
  <section id="login" class="login-section">
    <h2>Client Sign In</h2>
    <p style="text-align:center;margin-bottom:1rem">Log in to view service history & invoices</p>
    <form action="/login" method="POST">
      <table>
        <tr>
          <td><label for="email">Email:</label></td>
          <td><input type="email" id="email" name="email" placeholder="you@example.com" required></td>
        </tr>
        <tr>
          <td><label for="password">Password:</label></td>
          <td><input type="password" id="password" name="password" placeholder="Enter password" required></td>
        </tr>
        <tr>
          <td colspan="2" style="text-align:center;padding-top:1rem">
            <button type="submit" class="btn">Sign In</button>
          </td>
        </tr>
        <tr>
          <td colspan="2" style="text-align:center;font-size:0.9rem">
            <a href="#reset" style="color:#ff6600">Forgot password?</a>
          </td>
        </tr>
      </table>
    </form>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <div class="contact">
      <div class="contact-info">
        <h3>Get in Touch</h3>
        <p><strong>Address:</strong> 123 Motor Street, Pretoria, Gauteng 0001</p>
        <p><strong>Phone:</strong> <a href="tel:+27123456789">012 345 6789</a></p>
        <p><strong>Email:</strong> <a href="mailto:info@samautoclinic.co.za">info@samautoclinic.co.za</a></p>
        <p><strong>Hours:</strong> Mon-Fri 7:30-17:00 | Sat 8:00-13:00</p>
        <p><strong>WhatsApp:</strong> <a href="https://wa.me/27123456789">Chat with us</a></p>
      </div>
      <div>
        <img src="https://www.sa-venues.com/maps/atlas/gau_pry_metro.gif" alt="Map to SAM AUTO CLINIC" style="width:100%;border-radius:8px">
      </div>
    </div>
  </section>

</main>

<footer>
  <p>&copy; 2026 SAM AUTO CLINIC AND MAINTENANCE. All rights reserved.</p>
</footer>
<script src="script.js"></script>

</body>
</html>
