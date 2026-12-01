# 🎬 Show Adda — Luxury Movie Ticketing Web Page

**Show Adda** is a sleek, dark-themed movie discovery and ticketing web page inspired by BookMyShow. Built **100% with pure HTML5 and CSS3** (zero JavaScript), it features a luxury matte-black and metallic-gold interface, multi-language movie listings, and a fully functional CSS-only genre filter.

---

## ✨ Key Features

- **Pure HTML & CSS Architecture:** Zero JavaScript dependencies—lightweight, fast, and easy to deploy anywhere.
- **Interactive CSS-Only Genre Filtering:** Filter movies dynamically across **6 genres** (*Action, Drama, Comedy, Thriller, Sci-Fi, Romance*) plus an *All* view using hidden `<input type="radio">` elements and CSS `:checked` + sibling (`~`) selectors.
- **Multi-Language Movie Catalog:** Showcases cinema across **Telugu, Hindi, Tamil, Malayalam, Kannada, and English** with language badges, certifications (`U`, `UA`, `A`), ratings, and vote counts.
- **Luxury Dark & Gold UI:** Crafted with a matte-black surface (`#0d0d0f`) and metallic-gold highlights (`#d4af37`) using CSS custom properties (`:root`).
- **Responsive Design:** Adapts cleanly across desktop, tablet, and mobile screens using CSS Grid and Flexbox.

---

## 🎨 Color Palette

| CSS Variable | Hex Code | Usage |
| :--- | :--- | :--- |
| `--bg-dark` | `#0d0d0f` | Matte black main page background |
| `--bg-card` | `#16161a` | Elevated movie card surfaces |
| `--bg-nav` | `#0a0a0c` | Deep black header, navbar, and footer |
| `--primary` | `#d4af37` | Metallic gold buttons, active filters, and highlights |
| `--primary-hover` | `#e6c352` | Bright gold hover state |
| `--text-main` | `#ffffff` | Crisp white headings and movie titles |
| `--text-muted` | `#a1a1aa` | Soft gray metadata, genres, and subtitles |
| `--text-on-gold` | `#0d0d0f` | High-contrast dark text inside gold buttons |
| `--border-color` | `#27272a` | Subtle dark borders and dividers |

---

## 🗂️ Project Structure

```text
show-adda/
├── index.html      # Semantic HTML5 markup, radio filter controls & movie cards
├── styles.css      # CSS variables, dark-gold theme, responsive grid & filter logic
└── README.md       # Project documentation
```

---

## 🚀 How to Run Locally

No build tools, package managers, or local servers are required:

1. **Clone or download** the repository:
   ```bash
   git clone https://github.com
   ```
2. **Navigate** into the project folder:
   ```bash
   cd show-adda
   ```
3. **Open `index.html`** directly in any modern web browser (Chrome, Firefox, Edge, Safari).

---

## 🛠️ How the CSS-Only Genre Filter Works

Instead of relying on JavaScript event listeners, **Show Adda** uses native HTML form states paired with CSS selectors:

1. Hidden `<input type="radio" name="genre">` elements sit above the movie grid container.
2. Styled `<label>` pills trigger those radio buttons when clicked.
3. CSS rules target `#filter-action:checked ~ .movie-grid .movie-card:not(.action)` to set `display: none;`, instantly filtering the grid with pure CSS.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE). Built for educational and portfolio purposes.
