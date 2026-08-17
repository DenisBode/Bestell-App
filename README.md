# 🚀 Bestellapp

![License](https://img.shields.io/badge/license-MIT-blue)
![Build](https://img.shields.io/badge/build-passing-brightgreen)
![Version](https://img.shields.io/badge/version-1.0.0-informational)

A static single-restaurant food ordering app (**BurgerHouse**) built with vanilla HTML, CSS and JavaScript, featuring a live shopping basket and distance-based delivery pricing.

## ✨ Features
- **Menu sections** – Burger, Pizza and Salad items rendered dynamically from a central **data array**.
- **Shopping basket** – Add items, adjust **quantities**, and see subtotal, delivery and **total** update instantly.
- **Delivery pricing** – Optional delivery with **distance-based** tiers (up to 10 km, up to 20 km, over 20 km).
- **Persistent state** – Basket and delivery settings are saved via **`localStorage`** and restored on reload.
- **Responsive layout** – Works from **desktop down to 320px**, with a dedicated **mobile basket** and toast feedback.
- **Accessibility** – Skip link, ARIA labels and `aria-live` toast notifications.

## 📦 Prerequisites
Ensure you have the following installed:
- A modern **web browser** (Chrome, Firefox, Edge, Safari)
- **Python >= 3.x** (only for running the recommended local server)

## 🚀 Getting Started

### Installation
```bash
git clone <repository-url>
cd "07 Bestell App"
```

### Configuration
```bash
# No configuration or environment variables required.
```

### Running the Application
```bash
python -m http.server 8765
# then open http://127.0.0.1:8765/
```
The app can also be opened directly via `index.html`, but a local server is recommended.

## 💡 Usage
```javascript
// Add the first menu item (index 0) to the basket
addToCart(0);

// Enable delivery and pick a distance tier
toggleDelivery(true);
selectedDeliveryDistance = 20; // getDeliveryPrice(20) => 10 €

// Place the order (clears the basket and shows a confirmation modal)
orderNow();
```

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!
Please check the [Contributing Guide](CONTRIBUTING.md) before opening a Pull Request.

## 📄 License
Distributed under the MIT License. See `LICENSE` for more information.

## ⚠️ Disclaimer
This is a **learning / private practice project** (Developer Akademie). The MIT license covers **only the original source code** of this repository.

All menu data is served from a **local static array** (`scripts/db.js`) — there is no external API or third-party data source. The restaurant **"BurgerHouse"** and all listed products are **fictional** and used purely for educational purposes.

Any trademarks, fonts, icons, food images or other assets that may be included belong to their **respective rights holders** and are used here **for learning purposes only**. This project is **not affiliated with, endorsed by, or sponsored by** any real brand or company.
