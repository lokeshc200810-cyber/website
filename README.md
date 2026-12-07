# Ex.05 Restaurant Website
# Date:7/12/1026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>fizz Restaurant</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      margin: 0;
      padding: 0;
      background-color: whitesmoke;
    }
    header {
      background-color: green ;
      color: peru;
      padding: 25px;
      text-align: center;
    }
    nav {
      display: flex;
      justify-content: center;
      background-color: #333;
    }
    nav a {
      color: white;
      padding: 14px 20px;
      text-decoration: none;
      text-align: center;
    }
    nav a:hover {
      background-color: #575757;
    }
    section {
      padding: 40px;
    }
    .dishes, .chefs {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }
    .card {
      background-color: white;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      padding: 20px;
      text-align: center;
    }
    .card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
      border-radius: 8px;
    }
    h2 {
      text-align: center;
      color: #000000;
      margin-bottom: 20px;
    }
    footer {
      background-color: #333;
      color: gray;
      text-align: center;
      padding: 15px;
      margin-top: 30px;
    }
    form {
      max-width: 500px;
      margin: auto;
    }
    input, textarea {
      width: 100%;
      padding: 10px;
      margin: 8px 0;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    button {
      background-color: #17ebdd;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 5px;
      cursor: pointer;
    }
    button:hover {
      background-color: #16b698;
    }
  </style>
</head>
<body>

<header>
  <h1>fizz</h1>
  <p>Fresh. Delicious. Made with Love.</p>
</header>

<nav>
  <a href="#home">Home</a>
  <a href="#food">Foods menu</a>
  <a href="#administration">Administration</a>
  <a href="#contact">Contact</a>
</nav>

<section id="home">
  <h2>Home</h2>
  <p style="text-align:center;">Welcome to fizz, where passion meets flavor! Indulge in a culinary adventure with our exquisitely crafted dishes, made with fresh, high-quality ingredients and a whole lot of love. Come, savor the moment and explore a world of delicious possibilities! </p>
</section>

<section id="food">
  <h2>FOOD MENU</MENU></h2>
  <div class="dishes">
    <div class="card">
      <img src="briyani.jpg" alt="Biryani">
      <h3>Briyani</h3>
      <p>Biryani (often spelled briyani) is a popular mixed rice dish originating from the Indian subcontinent, made with aromatic spices, long-grain rice (typically Basmati or short-grain varieties like Seeraga Samba), and marinated meat, seafood, eggs, or vegetables.</p>
    </div>
    <div class="card">
      <img src="chiken rice.jpg" alt="Chicken rice">
      <h3>Chicken rice</h3>
      <p>Chicken rice is a broad culinary term for dishes combining cooked rice and chicken, most commonly referring to chicken fried rice (wok-tossed rice with chicken, eggs, and vegetables) or one-pot spiced chicken rice.</p>
    </div>
    <div class="card">
      <img src="dosa.jpg" alt="Dosa">
      <h3>Dosa</h3>
      <p>A dosa is a thin, savoury South Indian crepe made from a naturally fermented batter of ground rice and urad dal (black gram). Originating in southern India—with historical roots traced to present-day Karnataka—it is a staple breakfast and street food served hot alongside coconut chutney and sambar.</p>
    </div>
    <div class="card">
      <img src="idli.jpg" alt="Idli">
      <h3>Idli</h3>
      <p>Idli is a soft, steamed South Indian rice and lentil cake made from a fermented batter of rice and urad dal (split black gram), typically served hot with sambar, coconut chutney, or podi.</p>
    </div>
    <div class="card">
      <img src="savarma.avif" alt="Shawarma">
      <h3>Shawarma</h3>
      <p>Shawarma (often spelled savarma locally) is a popular Middle Eastern street food consisting of seasoned meat thinly sliced, stacked, and slow-roasted on a vertical rotating spit.</p>
    </div>
    <div class="card">
      <img src="pongal.jpg" alt="Pongal">
      <h3>Pongal</h3>
      <p>Pongal refers to both a traditional South Indian rice-and-lentil dish and a major four-day Tamil harvest festival celebrated every mid-January. The word literally means "to boil over" in Tamil, symbolizing abundance and prosperity.</p>
    </div>
    <div class="card">
      <img src="chapati.webp" alt="Chapati">
      <h3>Chapati</h3>
      <p>Chapati is an unleavened flatbread from the Indian subcontinent made primarily from whole-wheat flour (atta) and water, typically cooked on a flat griddle (tawa). It is a staple across South Asia and East Africa, often served hot alongside curries, lentils, vegetables, or stews.</p>
    </div>
    <div class="card">
      <img src="kerala-parotta.webp" alt="Parotta">
      <h3>Parotta</h3>
      <p>Parotta (also spelled porotta or barotta) is a flaky, multi-layered flatbread from South India—especially Kerala and Tamil Nadu—and Sri Lanka, typically made from refined wheat flour (maida), oil or ghee, water, salt, and a touch of sugar.</p>
    </div>
    <div class="card">
      <img src="coffe.jpg" alt="Coffe">
      <h3>Coffe</h3>
      <p>Coffee is a brewed beverage made from the roasted, ground seeds (commonly called beans) of the Coffea plant.</p>
    
  </div>
</section>

<section id="administration">
  <h2>CHEFS</h2>
  <div class="chefs">
    <div class="card">
      <img src="cinemaexpress_import_2023_12_1_original_annapoorani_1.avif" alt="Nayanthara">
      <h3>Chef Nayanthara</h3>
      <p>The Goddess of Food.</p>
    </div>
    <div class="card">
      <img src="dammu.jpg" alt="Damodharan">
      <h3>Chef Damodharan</h3>
      <p>Traditional Tamil & Regional Styles.</p>
    </div>
    <div class="card">
      <img src="sanjeev.jpg" alt="Sanjeev">
      <h3>Chef Sanjeev</h3>
      <p>Best Chef of India.</p>
    </div>
  </div>
</section>

<section id="contact">
  <h2>Contact Us</h2>
  <div class="contact-grid">
    <div class="card contact-box">
      <div class="contact-icon"><i class="fab fa-instagram"></i></div>
      <p><strong>Name</strong></p>
      <a href="https://www.instagram.com/_chinna__paiyan_lokii_/?hl=en" target="_blank">Lokesh c</a>
    </div>
    <div class="card contact-box">
      <div class="contact-icon"><i class="fas fa-phone-alt"></i></div>
      <p><strong>Mobile</strong></p>
      <a href="tel:6969">+91 xxxxxxxxxxx</a>
    </div>
    <div class="card contact-box">
      <div class="contact-icon"><i class="fas fa-envelope"></i></div>
      <p><strong>Email</strong></p>
      <a href="mailto:your.email@goatbites.com">fizz@gmail.com</a>
    </div>
  </div>
</section>

<footer>
  <p>&copy; 2026 fizz. All rights reserved.</p>
</footer>

<!-- JavaScript -->
<script>
  const form = document.getElementById('contactForm');
  form.addEventListener('submit', function(event) {
    event.preventDefault();
    const name = document.getElementById('name').value.trim();
    const email = document.getElementById('email').value.trim();
    const message = document.getElementById('message').value.trim();
    
    if(name && email && message) {
      alert(`Thank you, ${name}! We have received your message.`);
      form.reset();
    } else {
      alert('Please fill in all fields before submitting.');
    }
  });
</script>

</body>
</html>

```
# OUTPUT:
![alt text](<../Screenshot 2026-12-07 184912.png>)
![alt text](<../Screenshot 2026-12-07 184731.png>)
![alt text](<../Screenshot 2026-12-07 184801.png>)
![alt text](<../Screenshot 2026-12-07 184816.png>)
![alt text](<../Screenshot 2026-12-07 184829.png>)
![alt text](<../Screenshot 2026-12-07 185612.png>)

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
