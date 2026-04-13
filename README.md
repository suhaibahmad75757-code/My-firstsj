# <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>CHHABRA REAL ESTATES | Property Dealer in Mehrauli Delhi</title>

<!-- SEO -->
<meta name="description" content="CHHABRA REAL ESTATES - Trusted property dealer in Mehrauli Delhi. Buy, sell, rent residential & commercial properties at best price.">
<meta name="keywords" content="property dealer Mehrauli, real estate Delhi, buy house Delhi, rent property Delhi, commercial property Delhi">
<meta name="author" content="CHHABRA REAL ESTATES">

<style>
body{margin:0;font-family:Arial;background:#f8f8f8}

/* Header */
header{background:#000;color:#fff;text-align:center;padding:20px}

/* Nav */
nav{background:#222;text-align:center;padding:12px}
nav a{color:#fff;margin:10px;text-decoration:none;font-weight:bold}
nav a:hover{color:gold}

/* Hero */
.hero{
background:url('https://images.unsplash.com/photo-1560518883-ce09059eeffa') center/cover;
color:white;text-align:center;padding:100px 20px}
.btn{
background:gold;color:black;padding:12px 25px;text-decoration:none;font-weight:bold;border-radius:5px}

/* Sections */
section{padding:50px;text-align:center}

/* Properties */
.property-container{display:flex;flex-wrap:wrap;justify-content:center}
.card{
width:270px;margin:15px;background:white;
box-shadow:0 0 10px rgba(0,0,0,0.2);border-radius:10px;overflow:hidden}
.card img{width:100%}
.card h3{margin:10px}
.card p{color:gray}

/* Services */
.services{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:15px}
.services div{
background:white;padding:20px;border-radius:10px;
box-shadow:0 0 5px rgba(0,0,0,0.1)}

/* Reviews */
.review{background:white;margin:10px;padding:15px;border-radius:10px}

/* Contact */
form{display:flex;flex-direction:column;width:320px;margin:auto}
input,textarea{margin:8px;padding:12px;border:1px solid #ccc;border-radius:5px}
button{background:black;color:white;padding:12px;border:none;border-radius:5px;cursor:pointer}

/* Map */
iframe{width:100%;height:250px;margin-top:20px;border:0}

/* WhatsApp */
.whatsapp{
position:fixed;bottom:20px;right:20px;
background:#25D366;color:white;
padding:15px;border-radius:50%;
font-size:22px;text-decoration:none}

/* Footer */
footer{background:#000;color:#fff;text-align:center;padding:20px}
</style>
</head>

<body>

<header>
<h1>CHHABRA REAL ESTATES</h1>
<p>Trusted Property Experts in Delhi – Honest Deals, Best Prices</p>
</header>

<nav>
<a href="#">Home</a>
<a href="#properties">Properties</a>
<a href="#services">Services</a>
<a href="#reviews">Reviews</a>
<a href="#contact">Contact</a>
</nav>

<section class="hero">
<h2>Find Your Dream Property</h2>
<p>Buy | Sell | Rent | Invest</p>
<a href="https://wa.me/919599485663" class="btn">Contact on WhatsApp</a>
</section>

<section id="properties">
<h2>Featured Properties</h2>

<div class="property-container">

<div class="card">
<img src="https://images.unsplash.com/photo-1568605114967-8130f3a36994">
<h3>2BHK Flat - ₹45L</h3>
<p>Mehrauli, New Delhi</p>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1570129477492-45c003edd2be">
<h3>3BHK Builder Floor - ₹75L</h3>
<p>South Delhi</p>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1507089947367-19c1da9775ae">
<h3>Shop Space - ₹30L</h3>
<p>Main Bazar Road</p>
</div>

</div>
</section>

<section id="services">
<h2>Our Services</h2>

<div class="services">
<div>Property Buying & Selling</div>
<div>Rental Assistance</div>
<div>Commercial Property Consulting</div>
<div>Luxury Properties</div>
<div>Investment Consulting</div>
<div>Office Space Leasing</div>
</div>

</section>

<section id="reviews">
<h2>Customer Reviews ⭐ 4.8</h2>

<div class="review">"Excellent property options within budget."</div>
<div class="review">"Highly recommended for hassle-free home search."</div>
<div class="review">"Honest and hardworking broker."</div>

</section>

<section id="contact">
<h2>Contact Us</h2>

<form onsubmit="sendToWhatsApp(event)">
<input type="text" id="name" placeholder="Your Name" required>
<input type="tel" id="phone" placeholder="Phone Number" required>
<textarea id="message" placeholder="Your Requirement"></textarea>
<button type="submit">Send Inquiry</button>
</form>

<p><strong>Phone:</strong> +91 95994 85663</p>
<p><strong>Location:</strong> Mehrauli, New Delhi</p>

<iframe src="https://maps.google.com/maps?q=Mehrauli%20Delhi&output=embed"></iframe>

</section>

<a href="https://wa.me/919599485663" class="whatsapp">💬</a>

<footer>
<p>© 2026 CHHABRA REAL ESTATES | All Rights Reserved</p>
</footer>

<script>
function sendToWhatsApp(e){
e.preventDefault();
var name=document.getElementById("name").value;
var phone=document.getElementById("phone").value;
var message=document.getElementById("message").value;

var url="https://wa.me/919599485663?text="
+"Name: "+name+"%0a"
+"Phone: "+phone+"%0a"
+"Requirement: "+message;

window.open(url,"_blank");
}
</script>

</body>
</html>
