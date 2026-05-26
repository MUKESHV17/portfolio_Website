# Week 1 Internship Assignment: Personal Developer Portfolio

Welcome to my personal developer portfolio website repository! This project was built for **WEEK 1 – HTML & CSS Fundamentals** of my Computer Science Engineering internship assignment. 

It is a clean, modern, and fully responsive personal portfolio showcase tailored for a Computer Science student, built using **strictly 100% Pure HTML5 and CSS3** (No JavaScript, React, Bootstrap, or TailwindCSS).

---

## 👤 About Me
* **Name**: Mukesh V
* **Role**: Computer Science Engineering Student
* **Institution**: Sri Krishna College of Engineering and Technology (B.E. CSE, 2023 - 2027)
* **Goal**: Passionate full-stack and AI/ML developer interested in modern web technologies and complex problem-solving.

---

## 🚀 Key Features

### 1. Sticky Glassmorphic Header
* Built with CSS variables and modern `backdrop-filter: blur(12px)` to offer a frosted-glass overlay as users scroll.
* Features sleek sliding navigation underlines built using CSS pseudo-elements (`a::after`).

### 2. 100% Pure CSS Responsive Hamburger Menu
* Implements a **zero-JavaScript** mobile toggle by utilizing the native checkbox hack (`input.menu-toggle`) and CSS sibling selectors (`~`) to animate the hamburger into an "X" shape and expand the navigation tray on mobile viewports.

### 3. Sleek Academic Timeline
* Formatted within the **Education** section using alternating section backgrounds.
* Features a clean timeline with expanding and glowing pinpoints (`.education-dot`) upon hover.

### 4. Interactive Brand-Colored Skills Grid
* Implements CSS Grid configurations that scale dynamically across different monitor sizes.
* Incorporates smooth transitions (`transform: translateY(-6px)`) and recolors the icon rings to match the **exact, official brand standard** of each technology upon hover (HTML, CSS, JavaScript, React, Node, MongoDB, Python, Java, C++, AI/ML).

### 5. Standard Interactive Contact Elements
* Provides direct integration for email clients, telephone lines, and verified social badges (GitHub and LinkedIn).
* Incorporates a fully styled feedback form layout with native validation.

---

## 📸 Screenshots of the Live Website

Below are visual captures of the different sections included in this portfolio:

### 1. Hero & About Section
![Hero Section Preview](screenshots/1_hero.png)

### 2. Academic Timeline Section
![Education Section Preview](screenshots/2_education.png)

### 3. Technical Skills Grid
![Skills Section Preview](screenshots/3_skills.png)

### 4. Get in Touch & Feedback Form
![Contact Section Preview](screenshots/4_contact.png)

---

## 🛠️ Technologies Used
* **HTML5**: Standard markup structure using semantic elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`).
* **CSS3**: Layout design utilizing **Flexbox**, **CSS Grid**, media-query breakpoints, variables, custom gradients, and CSS keyframe animations.
* **No External Dependencies**: Pure SVG icons embedded inline to guarantee absolute compliance with Week 1 assignment guidelines.

---

## 📂 File Directory Structure
```text
mukesh-portfolio/
│
├── index.html           # Main semantic HTML5 webpage
├── style.css            # Custom external CSS3 styling & theme tokens
├── README.md            # Internship assignment description & guidelines
│
├── images/
│   ├── README.txt       # Placeholders guide
│   └── profile.png      # Custom vector profile headshot illustration
│
└── screenshots/
    ├── 1_hero.png       # About/Hero section capture
    ├── 2_education.png  # Academic timeline capture
    ├── 3_skills.png     # Skills boxes grid capture
    └── 4_contact.png    # Feedback form & links capture
```

---

## 🏁 Quick Start & Setup

To inspect and launch this project locally on your system:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/MUKESHV17/portfolio_Website.git
   ```
2. **Navigate to the folder**:
   ```bash
   cd portfolio_Website
   ```
3. **Launch in Browser**:
   Simply double-click `index.html` or run:
   ```bash
   open index.html
   ```

---

## 🎓 Internship Evaluator Note
This portfolio has been created with proper code spacing, semantic HTML groupings, structured box models, and fully annotated comments inside both `index.html` and `style.css` to enable easy grading and demonstrate a solid grasp of web design core fundamentals.
