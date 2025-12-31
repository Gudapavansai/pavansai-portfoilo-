# Guda Pavansai - Professional Portfolio

A modern, high-performance personal portfolio website architected to showcase full-stack development expertise. Built with a focus on **clean aesthetics (Glassmorphism)**, **responsiveness**, and **accessibility**, this portfolio serves as a central hub for my professional projects and technical skills.

![Portfolio Preview](https://via.placeholder.com/1200x630/0f172a/ffffff?text=Guda+Pavansai+Portfolio)

## 🚀 Features

-   **Modern UI/UX**: Implements a sleek Glassmorphism design system using `backdrop-filter` and semi-transparent layers.
-   **Dark/Light Mode**: Fully theme-able interface with a seamless toggle switch and persistent state.
-   **Responsive Design**: Mobile-first architecture ensures a perfect experience across all devices (Mobile, Tablet, Desktop).
-   **Animations**: Smooth entry animations (`fade-in-up`), hover effects, and micro-interactions powered by CSS and JavaScript.
-   **Performance Focused**: Optimized assets and clean code structure for fast load times.
-   **Dynamic Navigation**: Sticky navigation bar with active state tracking.

## 🛠️ Tech Stack

-   **Frontend**: HTML5, Vanilla JavaScript (ES6+), CSS3
-   **Styling**: [Tailwind CSS](https://tailwindcss.com/) (Utility-first framework) + Custom CSS variables
-   **Icons**: [Lucide Icons](https://lucide.dev/) (Lightweight & customizable)
-   **Typography**: 
    -   Headings: **Plus Jakarta Sans** (Geometric & Modern)
    -   Body: **Inter** (Highly readable & Professional)

## 📂 Project Structure

```bash
├── index.html          # Main HTML structure
├── style.css           # Custom styles, animations, and Tailwind directives
├── script.js           # Logic for theme toggle, mobile menu, and animations
└── profile_avatar.png  # User profile image
```

## ⚡ Quick Start

Since this is a static website, no complex build process is required.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Gudapavansai/pavansai-portfoilo-.git
    ```

2.  **Open the project:**
    Navigate to the project folder and simply open `index.html` in your preferred web browser.

    OR utilize a live server (VS Code Extension) for a better development experience.

## 🎨 Customization

### Changing Colors
The site uses a mix of Tailwind classes and CSS variables. To adjust the primary gradient or glass effects, modify the `:root` variables in `style.css`:

```css
:root {
  --primary-gradient: linear-gradient(135deg, #6366f1 0%, #a855f7 50%, #ec4899 100%);
  /* ... */
}
```

### Updating Content
All text content is directly editable in `index.html`. 
- **Projects**: Look for the `#portfolio` section.
- **Skills**: Look for the `#skills` section.
- **Contact**: Update the `mailto:` link in the `#contact` section.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

**Guda Pavansai**  
Full-Stack Developer | React Specialist  
[LinkedIn](https://linkedin.com) | [GitHub](https://github.com/Gudapavansai) | [Email](mailto:gudapavansai5@gmail.com)
