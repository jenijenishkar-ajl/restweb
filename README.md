# Ex.05 Restaurant Website
## Date:03-12-2026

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
```

<!DOCTYPE html>
<html>
<head>
    <title>Delicious Restaurant</title>
    {% load static %}

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #fff8f0;
        }

        header {
            background-color: navy;
            color:aliceblue;
            text-align: center;
            padding: 25px;
        }

        nav {
            background-color: #333;
            text-align: center;
            padding: 15px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 20px;
            font-size: 16px;
        }

        nav a:hover {
            color: beige;
        }

        .welcome {
            text-align: center;
            padding: 30px;
        }

        .welcome h2 {
            color: plum;
        }

        .menu {
            display: flex;
            justify-content: center;
            gap: 25px;
            flex-wrap: wrap;
            padding: 20px;
        }

        .item {
            background-color: white;
            width: 250px;
            padding: 15px;
            text-align: center;
            border-radius: 12px;
            box-shadow: 0 0 10px gray;
        }

        .item img {
            width: 100%;
            height: 180px;
            object-fit: cover;
            border-radius: 10px;
        }

        .item h3 {
            color: purple;
        }

        .services {
            text-align: center;
            padding: 25px;
            background-color: #ffe0b2;
        }

        .contact {
            text-align: center;
            padding: 25px;
        }

        footer {
            background-color:palevioletred;
            color: white;
            text-align: center;
            padding: 15px;
        }
    </style>
</head>

<body>

<header>
    <h1>Zam Zam Restaurant</h1>
    <p>Fresh Food | Great Taste | Happy Moments</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#menu">Menu</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
</nav>

<section class="welcome">
    <h2>Welcome to Our Restaurant</h2>
    <p>Enjoy delicious food made with fresh ingredients.</p>
</section>

<section id="menu">
    <h2 style="text-align:center;">Our Special Menu</h2>

    <div class="menu">

        <div class="item">
            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?auto=format&fit=crop&w=600&q=80" alt="Pizza">
            <h3>Pizza</h3>
            <p>Cheesy and delicious pizza.</p>
            <p><b>Rs. 250</b></p>
        </div>

        <div class="item">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=600&q=80" alt="Burger">
            <h3>Burger</h3>
            <p>Fresh and tasty burger.</p>
            <p><b>Rs. 150</b></p>
        </div>

        <div class="item">
            <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?auto=format&fit=crop&w=600&q=80" alt="Salad">
            <h3>Fresh Salad</h3>
            <p>Healthy and fresh vegetables.</p>
            <p><b>Rs. 120</b></p>
        </div>

        <div class="item">
            <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=600&q=80" alt="Pasta">
            <h3>Pasta</h3>
            <p>Delicious creamy pasta.</p>
            <p><b>Rs. 200</b></p>
        </div>

    </div>
</section>

<section id="services" class="services">
    <h2>Our Services</h2>
    <p>Dine-In | Takeaway | Home Delivery</p>
</section>

<section id="contact" class="contact">
    <h2>Contact Us</h2>
    <p>Phone: 9876543210</p>
    <p>Email: zamzam@gmail.com</p>
</section>

<footer>
    <p>&copy; 2026 Delicious Restaurant</p>
</footer>

</body>
</html>
```

## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (70)" src="https://github.com/user-attachments/assets/d72dedae-ce57-4e0c-8c4e-04facd80cb04" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
