# Ex.02-Case-Study---Commercial-Website-using-Flexbox

# Ex02 Commercial Website
# Date: 30.11.2026
# Reg.no: 2122242300083s
# AIM
To create a commercial website using CSS Flexbox.

# ALGORITHM
# STEP 1
Create an HTML file (index.html)

# STEP 2
Create a CSS file (style.css)

# STEP 3
Include a navigation bar with links to different sections.

# STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

# STEP 5
Include social media links at the footer with copyright information.

# STEP 6
Define global styles for fonts, colors, and layout.

# STEP 7
Style the header, navigation bar, and sections.

# STEP 8
Use Flexbox for layout design.

# STEP 9
Add hover effects and transitions for interactivity.

# STEP 10
Add Images and Media.

# STEP 11
Use optimized images for a professional look.

# STEP 12
Open the HTML file in a browser to check layout and functionality.

# STEP 13
Fix styling issues and refine content placement.

# STEP 14
Deploy the website.

# STEP 15
Upload to GitHub Pages for free hosting.

# PROGRAM
Index.html:
```
<!DOCTYPE html>
<html>
<head>
    <title>Online Shop</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        body {
            margin: 0;
            font-family: Arial;
            text-align: center;
        }
        nav, footer {
            background: black;
            color: white;
            padding: 15px;
        }
        nav {
            display: flex;
            justify-content: space-around;
        }
        nav a {
            color: white;
            text-decoration: none;
        }
        .products {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
            padding: 20px;
        }
        .product {
            background: lightblue;
            padding: 30px;
            width: 150px;
        }
        button {
            background: green;
            color: white;
            padding: 10px;
            border: none;
            cursor: pointer;
        }
        input, textarea {
            padding: 10px;
            margin: 10px;
            width: 250px;
            max-width: 80%;
        }
        #checkout {
            display: none;
            padding: 20px;
        }
    </style>
</head>
<body>

<nav>
    <a href="#" onclick="home()">Home</a>
    <a href="#" onclick="home()">Products</a>
    <a href="#" onclick="showCheckout()">Checkout</a>
</nav>

<div id="shop">
    <h1>Welcome to Online Shop</h1>

    <div class="products">
        <div class="product">
            <h3>Mobile</h3>
            <p>₹15,000</p>
            <button onclick="buy('Mobile',15000)">Buy Now</button>
        </div>

        <div class="product">
            <h3>Laptop</h3>
            <p>₹45,000</p>
            <button onclick="buy('Laptop',45000)">Buy Now</button>
        </div>

        <div class="product">
            <h3>Watch</h3>
            <p>₹2,000</p>
            <button onclick="buy('Watch',2000)">Buy Now</button>
        </div>
    </div>
</div>

<div id="checkout">
    <h1>Checkout</h1>
    <h3 id="item"></h3>
    <p id="price"></p>

    <form onsubmit="placeOrder(event)">
        <input type="text" placeholder="Enter Name" required><br>
        <input type="email" placeholder="Enter Email" required><br>
        <textarea placeholder="Enter Address" required></textarea><br>
        <button type="submit">Place Order</button>
    </form>
</div>

<footer>© 2026 Online Shop</footer>

<script>
    let selected = false;

    function buy(name, price) {
        selected = true;
        document.getElementById("item").innerText = name;
        document.getElementById("price").innerText = "Total: ₹" + price;
        showCheckout();
    }

    function showCheckout() {
        if (!selected) {
            alert("Please select a product");
            return;
        }
        document.getElementById("shop").style.display = "none";
        document.getElementById("checkout").style.display = "block";
    }

    function home() {
        document.getElementById("shop").style.display = "block";
        document.getElementById("checkout").style.display = "none";
    }

    function placeOrder(event) {
        event.preventDefault();
        alert("Order Placed Successfully!");
        event.target.reset();
        selected = false;
        home();
    }
</script>

</body>
</html>
```

# Output :

<img width="1533" height="823" alt="image" src="https://github.com/user-attachments/assets/b736f35a-ca25-4488-827b-825118deba7c" />

<img width="1714" height="918" alt="Minimalist Checkout Page Mockup" src="https://github.com/user-attachments/assets/528372ae-30d6-4f20-acd1-efa3ca7e3aee" />

<img width="1708" height="921" alt="Order Confirmation Checkout Page" src="https://github.com/user-attachments/assets/a820346e-e000-449d-8d65-7fcd810e8eac" />

# RESULT :
The program for creating commercial website using CSS Flexbox is executed successfully.
