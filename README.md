# Shoes.html<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Shoe Store</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f4f4;
}

header {
    background: #111;
    color: white;
    padding: 15px;
    text-align: center;
}

nav {
    background: #222;
    text-align: center;
    padding: 10px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
    font-size: 18px;
}

nav a:hover {
    color: #ff9800;
}

.hero {
    background: url('https://images.unsplash.com/photo-1542291026-7eec264c27ff') no-repeat center center/cover;
    height: 300px;
    display: flex;
    justify-content: center;
    align-items: center;
    color: white;
    font-size: 40px;
    font-weight: bold;
}

.products {
    padding: 40px;
    text-align: center;
}

.product-container {
    display: flex;
    justify-content: center;
    gap: 30px;
    flex-wrap: wrap;
}

.product {
    background: white;
    padding: 20px;
    width: 220px;
    border-radius: 10px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}

.product img {
    width: 100%;
    border-radius: 10px;
}

.product h3 {
    margin: 10px 0;
}

.price {
    color: #ff5722;
    font-size: 18px;
    font-weight: bold;
}

button {
    background: #111;
    color: white;
    border: none;
    padding: 10px;
    cursor: pointer;
    width: 100%;
    border-radius: 5px;
}

button:hover {
    background: #ff9800;
}

footer {
    background: #111;
    color: white;
    text-align: center;
    padding: 15px;
    margin-top: 30px;
}
</style>
</head>

<body>

<header>
    <h1>👟 Vinay Shoe Store</h1>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Shop</a>
    <a href="#">Contact</a>
</nav>

<div class="hero">
    Step Into Style
</div>

<section class="products">
    <h2>Our Best Sellers</h2>
    <div class="product-container">

        <div class="product">
            <img src="https://images.unsplash.com/photo-1600180758890-6b94519a8ba7" alt="Running Shoes">
            <h3>Running Shoes</h3>
            <p class="price">₹2,999</p>
            <button onclick="alert('Added to Cart!')">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://images.unsplash.com/photo-1528701800489-20be3c1c3b08" alt="Sports Shoes">
            <h3>Sports Shoes</h3>
            <p class="price">₹3,499</p>
            <button onclick="alert('Added to Cart!')">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://images.unsplash.com/photo-1595950653106-6c9ebd614d3a" alt="Casual Shoes">
            <h3>Casual Shoes</h3>
            <p class="price">₹1,999</p>
            <button onclick="alert('Added to Cart!')">Add to Cart</button>
        </div>

    </div>
</section>

<footer>
    © 2026 Vinay Shoe Store | All Rights Reserved
</footer>

</body>
</html>
