# Ex.07 Restaurant Website
## Date:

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
```python

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>The Spice Garden Restaurant</title>

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Georgia, serif;
    background-color: #F5F3E9;
    color: #263D35;
}

/* HEADER */

header {
    text-align: center;
    padding: 25px;
    background-color: #F5F3E9;
}

header h1 {
    font-size: 38px;
    color: #145A46;
    letter-spacing: 5px;
}

header p {
    color: #D26942;
    letter-spacing: 3px;
    font-size: 12px;
    margin-top: 8px;
}

/* NAVIGATION */

nav {
    background-color: #145A46;
    margin: 10px 5%;
    padding: 15px;
    border-radius: 15px;
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 17px;
    font-weight: bold;
    padding: 10px 18px;
    border-radius: 8px;
}

nav a:hover {
    background-color: #D26942;
}

/* HOME SECTION */

.home {
    margin: 25px 5%;
    min-height: 350px;
    border-radius: 20px;
    background:
    linear-gradient(rgba(10,40,30,0.65),
    rgba(10,40,30,0.65)),
    url("https://images.unsplash.com/photo-1547592180-85f173990554?w=1400")
    center/cover;
    display: flex;
    align-items: center;
    padding: 50px;
    color: white;
}

.home-content {
    max-width: 550px;
}

.home h2 {
    font-size: 48px;
    margin-bottom: 20px;
}

.home p {
    font-size: 17px;
    line-height: 1.8;
}

.home button {
    margin-top: 25px;
    padding: 13px 25px;
    border: none;
    background-color: #E58B52;
    color: white;
    border-radius: 8px;
    font-size: 15px;
    cursor: pointer;
}

/* GENERAL SECTIONS */

section {
    padding: 45px 5%;
    text-align: center;
}

.section-title {
    font-size: 35px;
    color: #145A46;
    margin-bottom: 12px;
}

.subtitle {
    color: #777;
    margin-bottom: 30px;
}

/* MENU CARDS */

.menu-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 25px;
}

.card {
    background-color: #FCE8D5;
    border-radius: 15px;
    overflow: hidden;
    text-align: left;
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-7px);
}

.card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
}

.card-content {
    padding: 18px;
}

.card h3 {
    color: #145A46;
    margin-bottom: 10px;
}

.card p {
    color: #666;
    font-size: 14px;
    line-height: 1.5;
}

.price {
    display: block;
    color: #C05B35;
    font-weight: bold;
    margin-top: 12px;
    font-size: 19px;
}

/* ABOUT SECTION */

.about {
    background-color: #E1EDE4;
    border-radius: 20px;
    margin: 20px 5%;
}

.about p {
    max-width: 750px;
    margin: auto;
    line-height: 2;
    font-size: 17px;
}

/* ADMINISTRATION */

.team-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 25px;
}

.team-card {
    background-color: #FCE8D5;
    padding: 18px;
    border-radius: 15px;
}

.team-card img {
    width: 100%;
    height: 230px;
    object-fit: cover;
    border-radius: 12px;
}

.team-card h3 {
    margin-top: 15px;
    color: #145A46;
}

.team-card p {
    margin-top: 8px;
    color: #C05B35;
}

/* CONTACT */

.contact {
    background-color: #145A46;
    color: white;
    border-radius: 20px;
    margin: 20px 5%;
}

.contact h2 {
    color: #F4C38A;
}

.contact p {
    margin: 15px;
    font-size: 17px;
}

/* FOOTER */

footer {
    background-color: #102F26;
    color: white;
    padding: 25px;
    text-align: center;
    line-height: 2;
}

footer span {
    color: #F4C38A;
}

/* MOBILE RESPONSIVE */

@media(max-width:600px) {

    header h1 {
        font-size: 27px;
    }

    nav {
        gap: 8px;
    }

    nav a {
        font-size: 14px;
    }

    .home {
        padding: 25px;
    }

    .home h2 {
        font-size: 32px;
    }

    .section-title {
        font-size: 27px;
    }
}

</style>
</head>

<body>

<!-- HEADER -->

<header>
    <h1>THE SPICE GARDEN</h1>
    <p>AUTHENTIC TASTE • BEAUTIFUL MOMENTS</p>
</header>

<!-- NAVIGATION -->

<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#administration">Administration</a>
    <a href="#contact">Contact Us</a>
</nav>

<!-- HOME -->

<div class="home" id="home">

    <div class="home-content">

        <h2>Discover The Magic Of Indian Flavours</h2>

        <p>
            Welcome to The Spice Garden!
            Enjoy delicious traditional Indian dishes
            prepared with fresh ingredients, authentic
            spices and lots of love.
        </p>

        <button onclick="document.getElementById('menu').scrollIntoView()">
            EXPLORE OUR MENU
        </button>

    </div>

</div>

<!-- MENU -->

<section id="menu">

    <h2 class="section-title">Our Special Menu</h2>

    <p class="subtitle">
        Freshly prepared dishes for every food lover.
    </p>

    <div class="menu-container">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?w=600">
            <div class="card-content">
                <h3>Paneer Butter Masala</h3>
                <p>Soft paneer cooked in rich creamy tomato gravy.</p>
                <span class="price">₹240</span>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1563379091339-03246963d96c?w=600">
            <div class="card-content">
                <h3>Chicken Biryani</h3>
                <p>Delicious aromatic rice with special spices.</p>
                <span class="price">₹280</span>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?w=600">
            <div class="card-content">
                <h3>Butter Chicken</h3>
                <p>Tender chicken prepared in buttery sauce.</p>
                <span class="price">₹290</span>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=600">
            <div class="card-content">
                <h3>Samosa</h3>
                <p>Crispy golden snack filled with tasty potatoes.</p>
                <span class="price">₹60</span>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?w=600">
            <div class="card-content">
                <h3>Veg Biryani</h3>
                <p>Flavourful rice cooked with fresh vegetables.</p>
                <span class="price">₹180</span>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1567188040759-fb8a883dc6d8?w=600">
            <div class="card-content">
                <h3>Tandoori Special</h3>
                <p>Traditional Indian grilled food with spices.</p>
                <span class="price">₹320</span>
            </div>
        </div>

    </div>

</section>

<!-- ABOUT -->

<section class="about">

    <h2 class="section-title">About Our Restaurant</h2>

    <p>
        The Spice Garden is a place where taste meets
        tradition. We believe that every meal should be
        special. Our chefs prepare delicious food using
        fresh ingredients and traditional Indian recipes.
        We welcome families and friends to enjoy wonderful
        dining experiences with us.
    </p>

</section>

<!-- ADMINISTRATION -->

<section id="administration">

    <h2 class="section-title">Meet Our Team</h2>

    <p class="subtitle">
        The talented people behind our restaurant.
    </p>

    <div class="team-container">

        <div class="team-card">
            <img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?w=500">
            <h3>Arjun Kumar</h3>
            <p>Head Chef</p>
        </div>

        <div class="team-card">
            <img src="https://images.unsplash.com/photo-1580489944761-15a19d654956?w=500">
            <h3>Priya Sharma</h3>
            <p>Restaurant Manager</p>
        </div>

        <div class="team-card">
            <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=500">
            <h3>Rahul Verma</h3>
            <p>Assistant Manager</p>
        </div>

    </div>

</section>

<!-- CONTACT -->

<section class="contact" id="contact">

    <h2 class="section-title">Contact Us</h2>

    <p>📍 Chennai, Tamil Nadu, India</p>

    <p>📞 +91 98765 43210</p>

    <p>✉ thespicegarden@example.com</p>

    <p>Opening Hours: 10:00 AM – 10:00 PM</p>

</section>

<!-- FOOTER -->

<footer>

    <h3>THE SPICE GARDEN</h3>

    <p>Good Food • Good Mood • Great Memories</p>

    <hr>

    <p>Designed by: <span>R. KEERTHIKA</span></p>

    <p>Register Number: <span>26011835</span></p>

    <p>© 2026 The Spice Garden. All Rights Reserved.</p>

</footer>

</body>
</html>
```

## OUTPUT:
<img width="1886" height="897" alt="Screenshot 2026-12-13 200657" src="https://github.com/user-attachments/assets/4428be91-6146-40ad-94ab-161404d5dafb" />
<img width="1876" height="892" alt="Screenshot 2026-12-13 200724" src="https://github.com/user-attachments/assets/53835398-97d7-47f3-8827-691742d7978d" />
<img width="1882" height="872" alt="Screenshot 2026-12-13 200739" src="https://github.com/user-attachments/assets/30e5dd19-d739-4067-90bb-f270bf138564" />
<img width="1893" height="856" alt="Screenshot 2026-12-13 200751" src="https://github.com/user-attachments/assets/6c05722d-63bb-44cd-a3b1-a3585b7ab4df" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
