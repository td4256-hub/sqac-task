<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Cozy Cafe - Your Favorite Spot</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" />
<style>
/* Reset and Base Styles */
* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: 'Arial', sans-serif; line-height: 1.6; color: #000; background-color: #f5f5f5; }
.container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }

/* Header */
header { background: linear-gradient(135deg, #000000, #333333); color: #fff; padding: 1rem 0; position: fixed; width: 100%; top: 0; z-index: 1000; box-shadow: 0 2px 10px rgba(0,0,0,0.3); transition: background 0.3s ease; display: flex; justify-content: space-between; align-items: center; }
header.scrolled { background: rgba(0, 0, 0, 0.95); }
.logo { font-size: 1.8rem; font-weight: bold; }
.nav-links { display: flex; list-style: none; gap: 2rem; transition: transform 0.3s ease; }
.nav-links a { color: #fff; text-decoration: none; transition: color 0.3s ease; }
.nav-links a:hover { color: #ccc; }
.menu-toggle { display: none; font-size: 1.8rem; cursor: pointer; color: #fff; }

/* Hero Section */
.hero { background: url('https://images.unsplash.com/photo-1504754524776-8f4f37790ca0?auto=format&fit=crop&w=2070&q=80') no-repeat center/cover; height: 100vh; display: flex; align-items: center; justify-content: center; text-align: center; color: #fff; margin-top: 80px; position: relative; }
.hero::before { content: ''; position: absolute; inset: 0; background: linear-gradient(135deg, rgba(60,29,0,0.5), rgba(0,0,0,0.5)); z-index: 1; }
.hero-content { position: relative; z-index: 2; animation: fadeIn 1s ease-in; }
.hero-content h1 { font-size: 3rem; margin-bottom: 1rem; text-shadow: 2px 2px 8px rgba(255, 200, 150, 0.8); }
.hero-content p { font-size: 1.2rem; margin-bottom: 2rem; text-shadow: 1px 1px 6px rgba(255, 200, 150, 0.6); }
.btn { display: inline-block; background: #000; color: #fff; padding: 12px 30px; text-decoration: none; border-radius: 5px; transition: transform 0.3s ease, background 0.3s ease; }
.btn:hover { transform: translateY(-3px); background: #333; box-shadow: 0 5px 15px rgba(0,0,0,0.3); }

/* Featured Dishes Section */
.featured { padding: 80px 0; background: #fff; }
.section-title { text-align: center; font-size: 2.5rem; margin-bottom: 3rem; color: #000; }
.dishes-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2rem; }
.dish-card { position: relative; overflow: hidden; border-radius: 10px; transition: transform 0.3s ease, box-shadow 0.3s ease; }
.dish-card::after { content: ''; position: absolute; inset: 0; background: rgba(255,200,150,0); border-radius: 10px; transition: background 0.3s ease; pointer-events: none; }
.dish-card:hover::after { background: rgba(255,200,150,0.2); }
.dish-card img { width: 100%; height: 220px; object-fit: cover; transition: transform 0.3s ease, filter 0.3s ease; border-radius: 10px; }
.dish-card:hover { transform: translateY(-10px); box-shadow: 0 15px 30px rgba(0,0,0,0.2); }
.dish-card:hover img { transform: scale(1.05); filter: brightness(1.1); }
.dish-info { padding: 1.5rem; }
.dish-info h3 { font-size: 1.5rem; margin-bottom: 0.5rem; color: #000; }
.dish-info p { color: #333; margin-bottom: 1rem; }
.price { font-size: 1.2rem; font-weight: bold; color: #000; }

/* Menu Section */
.menu { padding: 80px 0; background: #f5f5f5; }
.menu-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 2rem; }
.menu-category { background: #fff; padding: 2rem; border-radius: 10px; box-shadow: 0 5px 15px rgba(0,0,0,0.1); transition: transform 0.3s ease; }
.menu-category:hover { transform: scale(1.02); }
.menu-category h3 { font-size: 1.8rem; margin-bottom: 1rem; color: #000; }
.menu-item { margin-bottom: 1rem; padding: 0.5rem 0; border-bottom: 1px solid #ddd; display: flex; align-items: center; gap: 1rem; transition: background 0.3s ease; }
.menu-item:hover { background: rgba(255,240,220,0.3); padding-left: 0.5rem; border-radius: 5px; }
.menu-item img { width: 50px; height: 50px; object-fit: cover; border-radius: 50%; transition: transform 0.3s ease, filter 0.3s ease; }
.menu-item img:hover { transform: scale(1.1); filter: brightness(1.15); }
.menu-item .item-details { flex: 1; }
.menu-item strong { display: block; color: #000; }
.menu-item span { color: #000; font-weight: bold; }

/* Contact Section */
.contact { padding: 80px 0; background: #fff; text-align: center; }
.contact-info { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 2rem; margin-top: 2rem; }
.contact-item { padding: 1rem; color: #000; }
.contact-item i { font-size: 2rem; margin-bottom: 0.5rem; display: block; color: #000; }

/* Footer */
footer { background: #000; color: #fff; text-align: center; padding: 2rem 0; }

@keyframes fadeIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }

/* Responsive */
@media (max-width: 768px) {
  .nav-links { position: fixed; top: 0; right: -100%; height: 100vh; background: #000; flex-direction: column; gap: 2rem; padding-top: 5rem; transition: right 0.3s ease; }
  .nav-links.active { right: 0; }
  .menu-toggle { display: block; }
  .menu-item { flex-direction: column; text-align: center; }
  .menu-item img { align-self: center; }
  .hero-content h1 { font-size: 2rem; }
}

/* Animations */
.fade-in { animation: fadeIn 0.8s ease-out; }
</style>
</head>
<body>
<header id="header">
  <div class="logo">Cozy Cafe</div>
  <i class="fas fa-bars menu-toggle" id="menu-toggle"></i>
  <ul class="nav-links" id="nav-links">
    <li><a href="#home">Home</a></li>
    <li><a href="#featured">Featured</a></li>
    <li><a href="#menu">Menu</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</header>

<section id="home" class="hero">
  <div class="hero-content container fade-in">
    <h1>Welcome to Cozy Cafe</h1>
    <p>Indulge in our cozy meals, fresh drinks, and warm atmosphere.</p>
    <a href="#featured" class="btn">Explore Menu</a>
  </div>
</section>

<section id="featured" class="featured">
  <div class="container">
    <h2 class="section-title">Featured Dishes</h2>
    <div class="dishes-grid">
      <div class="dish-card">
        <img src="https://c8.alamy.com/comp/EGTMN9/cappuccino-with-croissant-and-glass-of-water-in-the-tray-of-brown-EGTMN9.jpg" alt="Cappuccino & Croissant">
        <div class="dish-info">
          <h3>Cappuccino & Croissant</h3>
          <p>Flaky butter croissant served with freshly brewed cappuccino.</p>
          <span class="price">$7.99</span>
        </div>
      </div>
      <div class="dish-card">
        <img src="https://gratefulgrazer.com/wp-content/uploads/2025/01/avocado-toast-square.jpg" alt="Avocado Toast">
        <div class="dish-info">
          <h3>Avocado Toast</h3>
          <p>Toasted sourdough topped with smashed avocado, cherry tomatoes, and olive oil.</p>
          <span class="price">$8.49</span>
        </div>
      </div>
      <div class="dish-card">
        <img src="https://www.eatingwell.com/thmb/WQJJameVA8qPRJ-ai6v2w7MKHME=/1500x0/filters:no_upscale():max_bytes(150000):strip_icc()/7787187-c1ba3239e9e1421982fcc2092a87b772.jpg" alt="Quiche Lorraine">
        <div class="dish-info">
          <h3>Quiche Lorraine</h3>
          <p>Classic French-style quiche with bacon, cheese, and cream filling.</p>
          <span class="price">$11.49</span>
        </div>
      </div>
      <div class="dish-card">
        <img src="https://images.getrecipekit.com/20250325120225-how-20to-20make-20chocolate-20molten-20lava-20cake-20in-20the-20microwave.png?width=650&quality=90&" alt="Chocolate Lava Cake">
        <div class="dish-info">
          <h3>Chocolate Lava Cake</h3>
          <p>Warm chocolate cake with molten center and ice cream.</p>
          <span class="price">$6.99</span>
        </div>
      </div>
      <div class="dish-card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/ea/Baked_cheesecake_with_raspberries_and_blueberries.jpg/1200px-Baked_cheesecake_with_raspberries_and_blueberries.jpg" alt="Cheesecake">
        <div class="dish-info">
          <h3>Cheesecake</h3>
          <p>Classic baked cheesecake topped with fresh berries.</p>
          <span class="price">$7.99</span>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="menu" class="menu">
  <div class="container">
    <h2 class="section-title">Our Menu</h2>
    <div class="menu-grid">
      <div class="menu-category">
        <h3>Appetizers</h3>
        <div class="menu-item">
          <img src="https://images.unsplash.com/photo-1559314809-0f31657def5e?ixlib=rb-4.0.3&auto=format&fit=crop&w=200&q=80" alt="Bruschetta">
          <div class="item-details">
            <strong>Bruschetta</strong>
            <span>$5.99</span>
          </div>
        </div>
        <div class="menu-item">
          <img src="https://static01.nyt.com/images/2018/12/11/dining/as-garlic-bread/as-garlic-bread-jumbo.jpg" alt="Garlic Bread">
          <div class="item-details">
            <strong>Garlic Bread</strong>
            <span>$4.99</span>
          </div>
        </div>
      </div>
      <div class="menu-category">
        <h3>Main Courses</h3>
        <div class="menu-item">
          <img src="https://www.eatingwell.com/thmb/WQJJameVA8qPRJ-ai6v2w7MKHME=/1500x0/filters:no_upscale():max_bytes(150000):strip_icc()/7787187-c1ba3239e9e1421982fcc2092a87b772.jpg" alt="Quiche Lorraine">
          <div class="item-details">
            <strong>Quiche Lorraine</strong>
            <span>$11.49</span>
          </div>
        </div>
        <div class="menu-item">
          <img src="https://gratefulgrazer.com/wp-content/uploads/2025/01/avocado-toast-square.jpg" alt="Avocado Toast">
          <div class="item-details">
            <strong>Avocado Toast</strong>
            <span>$8.49</span>
          </div>
        </div>
      </div>
      <div class="menu-category">
        <h3>Desserts</h3>
        <div class="menu-item">
          <img src="https://images.getrecipekit.com/20250325120225-how-20to-20make-20chocolate-20molten-20lava-20cake-20in-20the-20microwave.png?width=650&quality=90&" alt="Chocolate Lava Cake">
          <div class="item-details">
            <strong>Chocolate Lava Cake</strong>
            <span>$6.99</span>
          </div>
        </div>
        <div class="menu-item">
          <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/ea/Baked_cheesecake_with_raspberries_and_blueberries.jpg/1200px-Baked_cheesecake_with_raspberries_and_blueberries.jpg" alt="Cheesecake">
          <div class="item-details">
            <strong>Cheesecake</strong>
            <span>$7.99</span>
          </div>
        </div>
      </div>
      <div class="menu-category">
        <h3>Beverages</h3>
        <div class="menu-item">
          <img src="https://c8.alamy.com/comp/EGTMN9/cappuccino-with-croissant-and-glass-of-water-in-the-tray-of-brown-EGTMN9.jpg" alt="Cappuccino">
          <div class="item-details">
            <strong>Cappuccino</strong>
            <span>$3.50</span>
          </div>
        </div>
        <div class="menu-item">
          <img src="https://gratefulgrazer.com/wp-content/uploads/2025/01/avocado-toast-square.jpg" alt="Fresh Juice">
          <div class="item-details">
            <strong>Fresh Juice</strong>
            <span>$4.99</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="contact" class="contact">
  <div class="container">
    <h2 class="section-title">Contact Us</h2>
    <div class="contact-info">
      <div class="contact-item">
        <i class="fas fa-map-marker-alt"></i>
        <h3>Address</h3>
        <p>123 Main Street, City, State 12345</p>
      </div>
      <div class="contact-item">
        <i class="fas fa-phone"></i>
        <h3>Phone</h3>
        <p>(555) 123-4567</p>
      </div>
      <div class="contact-item">
        <i class="fas fa-envelope"></i>
        <h3>Email</h3>
        <p>info@cozycafe.com</p>
      </div>
    </div>
  </div>
</section>

<footer>
  &copy; 2025 Cozy Cafe. All rights reserved.
</footer>

<script>
  const toggleBtn = document.getElementById('menu-toggle');
  const navLinks = document.getElementById('nav-links');
  toggleBtn.addEventListener('click', () => { navLinks.classList.toggle('active'); });
  document.querySelectorAll('.nav-links a').forEach(link => link.addEventListener('click', () => { navLinks.classList.remove('active'); }));
</script>
</body>
</html>
