# Scribble-studios
A small artist saving for a pc
ScribbleStudio/
├── index.html
├── style.css
├── script.js
└── images/
    ├── bookmark.jpg
    ├── stickers.jpg
    └── birthdaycard.jpg<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Scribble Studio</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <h1>Scribble Studio</h1>
    <p>Custom Bookmarks, Stickers & Birthday Cards</p>
  </header>

  <section class="products">
    <div class="product">
      <img src="images/bookmark.jpg" alt="Custom Bookmark" />
      <h2>Custom Bookmark</h2>
      <p>€2 each</p>
    </div>
    <div class="product">
      <img src="images/stickers.jpg" alt="Custom Stickers 4pcs" />
      <h2>Custom Stickers (4 pcs)</h2>
      <p>€2 per set</p>
    </div>
    <div class="product">
      <img src="images/birthdaycard.jpg" alt="Birthday Card" />
      <h2>Birthday Card</h2>
      <p>€3 each</p>
    </div>
  </section>

  <section class="order">
    <h2>Place Your Order</h2>
    <form id="orderForm">
      <label for="name">Your Name:</label>
      <input type="text" id="name" required />

      <label for="product">Select Product:</label>
      <select id="product">
        <option>Custom Bookmark (€2)</option>
        <option>Custom Stickers 4pcs (€2)</option>
        <option>Custom Birthday Card (€3)</option>
      </select>

      <label for="quantity">Quantity:</label>
      <input type="number" id="quantity" min="1" required />

      <label for="details">Custom Details (name, design, colors):</label>
      <textarea id="details" rows="4"></textarea>

      <button type="submit">Submit Order</button>
    </form>
  </section>

  <footer>
    <p>Contact: Ask parent for email</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>