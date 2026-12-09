
# Product Card

A clean, minimal e-commerce product card built with pure **HTML** and **CSS**. It shows a product image, title, short description, star rating, discounted price, and two action buttons ("Add to Cart" and "Quick view"). Two cards are displayed side by side, centered on the page.

![Product card preview](./asset/preview.png)

> Replace the preview image above with a screenshot of your own card (save it as `asset/preview.png`).

## Features

- Rounded card layout with a soft grey page background
- Product image with rounded corners
- Title and short product description
- Star rating with numeric score
- Current price, original price, and a discount badge (`-20%`)
- Two pill-shaped buttons: a filled primary and an outlined secondary
- Cards centered using Flexbox, with no JavaScript or dependencies

## Tech Stack

- HTML5
- CSS3 (Flexbox)

## Project Structure

```
product-card/
├── index.html
├── index.css
├── asset/
│   └── src/
│       └── IMG-20260522-WA0017.jpg
└── README.md
```

## Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/product-card.git
   ```

2. **Open the project folder**

   ```bash
   cd product-card
   ```

3. **Open `index.html`** in your browser (double-click it, or use a tool like the VS Code *Live Server* extension).

## Customization

**Change the product image**
Update the `src` of the `<img>` tag in `index.html`:

```html
<img src="./asset/src/your-image.jpg" alt="product" />
```

**Change the text and price**
Edit the `<h2>`, the `.text` paragraph, and the `.price` paragraph:

```html
<h2>Your Product Name</h2>
<p class="text">Your short product description.</p>
<p class="price">
  $239 <span class="small">$300</span> <span class="percent">-20%</span>
</p>
```

**Change the colors**
Adjust these properties in `index.css`:

| Element    | Property           | Purpose                  |
| ---------- | ------------------ | ------------------------ |
| `body`     | `background-color` | Page background          |
| `.container` | `background-color` | Card background        |
| `.percent` | `background-color` | Discount badge color     |
| `.black`   | `background-color` | Primary button color     |

**Add more cards**
Copy a full `<div class="container">...</div>` block in `index.html` and paste it below the last card. Flexbox will place it beside the others.

## Roadmap

- [ ] Make the layout fully responsive for mobile screens
- [ ] Add hover effects on the card and buttons
- [ ] Add a wishlist (heart) icon
- [ ] Wire up the buttons with JavaScript

## Contributing

Suggestions and improvements are welcome. Fork the repo, make your changes on a new branch, and open a pull request.

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

**Your Name**
GitHub: [@your-username](https://github.com/your-username)
