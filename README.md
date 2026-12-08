# Ex.07 Restaurant Website
## Date:08-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
~~~
Administration

<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"><title>Little Lemon | Administration</title><link rel="stylesheet" href="style.css"></head>
<body>
<header class="site-header"><a class="brand" href="index.html"><span class="lemon-mark">🍋</span><span class="brand-name">LITTLE LEMON</span></a></header>
<nav class="navbar" aria-label="Main navigation"><a href="index.html">Home</a><a href="menu.html">Menu</a><a class="active" href="administration.html">Administration</a><a href="contact.html">Contact Us</a></nav>
<main class="container page-content">
  <div class="page-heading"><p class="eyebrow">The people behind the flavour</p><h1>Our Administration</h1><p>Meet the team that makes every Little Lemon visit special.</p></div>
  <section class="team-grid">
    <article class="team-card"><img src="https://images.unsplash.com/photo-1560250097-0b93528c311a?auto=format&fit=crop&w=600&q=80" alt="Portrait of restaurant manager"><h2>Arun Kumar</h2><p>Restaurant Manager</p></article>
    <article class="team-card"><img src="https://images.unsplash.com/photo-1580489944761-15a19d654956?auto=format&fit=crop&w=600&q=80" alt="Portrait of head chef"><h2>Priya Sharma</h2><p>Head Chef</p></article>
    <article class="team-card"><img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?auto=format&fit=crop&w=600&q=80" alt="Portrait of operations manager"><h2>Rahul Dev</h2><p>Operations Manager</p></article>
    <article class="team-card"><img src="https://images.unsplash.com/photo-1551836022-d5d88e9218df?auto=format&fit=crop&w=600&q=80" alt="Portrait of customer relations executive"><h2>Meena Raj</h2><p>Customer Relations Executive</p></article>
    <article class="team-card"><img src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?auto=format&fit=crop&w=600&q=80" alt="Portrait of accounts manager"><h2>Karthik S</h2><p>Accounts Manager</p></article>
    <article class="team-card"><img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?auto=format&fit=crop&w=600&q=80" alt="Portrait of marketing executive"><h2>Ananya Iyer</h2><p>Marketing Executive</p></article>
  </section>
</main>
<footer class="footer"><div class="footer-logo"><span>🍋</span></div><div class="footer-line"></div><p>© 2026 Little Lemon | Designed by Nimiksha M</p></footer>
</body></html>

contact

<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"><title>Little Lemon | Contact Us</title><link rel="stylesheet" href="style.css"></head>
<body>
<header class="site-header"><a class="brand" href="index.html"><span class="lemon-mark">🍋</span><span class="brand-name">LITTLE LEMON</span></a></header>
<nav class="navbar" aria-label="Main navigation"><a href="index.html">Home</a><a href="menu.html">Menu</a><a href="administration.html">Administration</a><a class="active" href="contact.html">Contact Us</a></nav>
<main class="container page-content">
  <div class="page-heading"><p class="eyebrow">We would love to hear from you</p><h1>Contact Us</h1><p>For table reservations, questions or feedback, contact our team.</p></div>
  <section class="contact-layout">
    <div class="contact-card">
      <h2>Visit Little Lemon</h2>
      <div class="contact-detail"><span>📍</span><div><h3>Address</h3><p>Little Lemon Restaurant,<br>18 Green Park Road,<br>Chennai, Tamil Nadu – 600 001.</p></div></div>
      <div class="contact-detail"><span>☎</span><div><h3>Phone</h3><p>+91 98765 43210</p></div></div>
      <div class="contact-detail"><span>✉</span><div><h3>E-mail</h3><p>hello@littlelemon.example</p></div></div>
      <div class="contact-detail"><span>◷</span><div><h3>Opening Hours</h3><p>Monday - Friday: 2pm - 10pm<br>Saturday: 2pm - 11pm<br>Sunday: 2pm - 9pm</p></div></div>
    </div>
    <div class="contact-note"><h2>Let's make it special!</h2><p>Planning a family dinner, birthday or get-together? Call us to enquire about table availability.</p><a class="button" href="mailto:hello@littlelemon.example">Send an e-mail</a></div>
  </section>
  <p class="demo-note">Note: The address, phone number and email shown here are sample details for this college project. Replace them with your actual restaurant details if required.</p>
</main>
<footer class="footer"><div class="footer-logo"><span>🍋</span></div><div class="footer-line"></div><p>© 2026 Little Lemon | Designed by Nimiksha M</p></footer>
</body></html>

index

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Little Lemon | Home</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <a class="brand" href="index.html" aria-label="Little Lemon home">
      <span class="lemon-mark">🍋</span>
      <span class="brand-name">LITTLE LEMON</span>
    </a>
  </header>

  <nav class="navbar" aria-label="Main navigation">
    <a class="active" href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
  </nav>

menu

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Little Lemon | Menu</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header"><a class="brand" href="index.html"><span class="lemon-mark">🍋</span><span class="brand-name">LITTLE LEMON</span></a></header>
  <nav class="navbar" aria-label="Main navigation">
    <a href="index.html">Home</a><a class="active" href="menu.html">Menu</a><a href="administration.html">Administration</a><a href="contact.html">Contact Us</a>
  </nav>
  <main class="container page-content">
    <div class="page-heading"><p class="eyebrow">Freshly made for you</p><h1>Our Menu</h1><p>Choose from our favourite starters, main courses and desserts.</p></div>
    <section class="menu-grid">
      <article class="menu-item"><img src="https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=700&q=80" alt="Greek salad"><div><h2>Greek Salad</h2><p>Fresh cucumber, tomato, olives and feta cheese.</p><strong>₹180</strong></div></article>
      <article class="menu-item"><img src="https://images.unsplash.com/photo-1476224203421-9ac39bcb3327?auto=format&fit=crop&w=700&q=80" alt="Grilled chicken"><div><h2>Grilled Chicken</h2><p>Juicy grilled chicken with herbs and vegetables.</p><strong>₹280</strong></div></article>
      <article class="menu-item"><img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?auto=format&fit=crop&w=700&q=80" alt="Pasta"><div><h2>Creamy Pasta</h2><p>Pasta tossed in a smooth and creamy sauce.</p><strong>₹220</strong></div></article>
      <article class="menu-item"><img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=700&q=80" alt="Burger"><div><h2>Classic Burger</h2><p>Grilled patty, lettuce and house-made sauce.</p><strong>₹190</strong></div></article>
      <article class="menu-item"><img src="https://images.unsplash.com/photo-1574071318508-1cdbab80d002?auto=format&fit=crop&w=700&q=80" alt="Pizza"><div><h2>Garden Pizza</h2><p>Thin crust pizza topped with vegetables and cheese.</p><strong>₹250</strong></div></article>
      <article class="menu-item"><img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?auto=format&fit=crop&w=700&q=80" alt="Vegetable bowl"><div><h2>Veggie Bowl</h2><p>A nourishing bowl of seasonal vegetables and grains.</p><strong>₹200</strong></div></article>
      <article class="menu-item"><img src="https://images.unsplash.com/photo-1559847844-5315695dadae?auto=format&fit=crop&w=700&q=80" alt="Sandwich"><div><h2>Paneer Sandwich</h2><p>Toasted sandwich with spiced paneer filling.</p><strong>₹150</strong></div></article>
      <article class="menu-item"><img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?auto=format&fit=crop&w=700&q=80" alt="Cheese pizza"><div><h2>Cheese Pizza</h2><p>Classic cheese pizza with a golden crust.</p><strong>₹230</strong></div></article>
      <article class="menu-item"><img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624?auto=format&fit=crop&w=700&q=80" alt="Noodles"><div><h2>Veg Noodles</h2><p>Stir-fried noodles with crisp vegetables.</p><strong>₹170</strong></div></article>
      <article class="menu-item"><img src="https://images.unsplash.com/photo-1606313564200-e75d5e30476c?auto=format&fit=crop&w=700&q=80" alt="Chocolate dessert"><div><h2>Chocolate Dessert</h2><p>A rich chocolate treat to finish your meal.</p><strong>₹140</strong></div></article>
      <article class="menu-item"><img src="https://images.unsplash.com/photo-1499636136210-6f4ee915583e?auto=format&fit=crop&w=700&q=80" alt="Cookies"><div><h2>Fresh Cookies</h2><p>Soft-baked cookies with chocolate chips.</p><strong>₹90</strong></div></article>
      <article class="menu-item"><img src="https://images.unsplash.com/photo-1488477181946-6428a0291777?auto=format&fit=crop&w=700&q=80" alt="Ice cream dessert"><div><h2>Ice Cream Sundae</h2><p>Chilled vanilla ice cream with sweet toppings.</p><strong>₹120</strong></div></article>
    </section>
  </main>
  <footer class="footer"><div class="footer-logo"><span>🍋</span></div><div class="footer-line"></div><p>© 2026 Little Lemon | Designed by Nimiksha M</p></footer>
</body>
</html>


~~~

## OUTPUT:
![alt text](<Screenshot 2026-12-08 132611.png>)
![alt text](<Screenshot 2026-12-08 132515.png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
