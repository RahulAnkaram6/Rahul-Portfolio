#  Rahul Ankaram - Portfolio

A modern, responsive, and fast portfolio website built using **React** and **Tailwind CSS**, tailored for showcasing skills and projects as an aspiring **Cloud Engineer**.

---

## 🔥 Features

* ✨ **Modern UI** with animations using Framer Motion
* 📱 **Responsive Design** - works on all devices
* ⚡ **Performance Optimized** - quick loading speed
* 🧠 **SEO Friendly** - better discoverability
* 🎯 **Tech Stack Carousel**
* 🧩 **Projects Section** with GitHub integration
* 💬 **Contact Section** for professional outreach

---

## 🧰 Tech Stack

| Category   | Technology                      |
| ---------- | ------------------------------- |
| Frontend   | React, JavaScript, HTML, CSS    |
| Styling    | Tailwind CSS, Framer Motion     |
| Icons      | Lucide React                    |
| UI Library | Radix UI                        |
| Build Tool | Vite                            |
| Hosting    | Vercel / Netlify / GitHub Pages |

---

## ⚙️ Step-by-Step Setup

### 📁 1. Clone the Repository

```bash
git clone https://github.com/RahulAnkaram6/portfolio.git
cd portfolio
```

---

### 📦 2. Install Dependencies

```bash
npm install
```

---

### 🚀 3. Run the Development Server

```bash
npm run dev
```

You can now view the portfolio locally at:
👉 `http://localhost:5173`

---

### 🏗️ 4. Build for Production

```bash
npm run build
```

The optimized build will be available in the `dist/` folder.

---

## ☁️ Deployment Options

### 🔹 Vercel (Recommended)

1. Sign in to [Vercel](https://vercel.com)
2. Connect your GitHub repository
3. Vercel auto-detects Vite setup and deploys automatically
4. Add custom domain (optional)

---

### 🔹 Netlify

1. Go to [Netlify](https://netlify.com)
2. Link your GitHub repository
3. Set:

   * **Build command**: `npm run build`
   * **Publish directory**: `dist`
4. Deploy 

---

### 🔹 GitHub Pages

Use GitHub Actions to automate deployment:

```yaml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: "18"
      - run: npm ci
      - run: npm run build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

---

## 📂 Project Structure

```
src/
├── components/          # All React components
│   ├── ui/              # Reusable UI components
│   ├── HeroSection.jsx
│   ├── AboutSection.jsx
│   ├── TechStackSection.jsx
│   ├── ProjectsSection.jsx
│   ├── SkillsSection.jsx
│   ├── ContactSection.jsx
│   └── Footer.jsx
├── Beams/               # Background visual effects
├── TiltedCard/          # Card animation component
├── TextPressure/        # Text animation logic
├── App.jsx              # Root component
└── main.jsx             # Entry point
```

---

## 🧪 Environment Variables

Create a `.env` file in the root folder:

```env
VITE_APP_TITLE=Rahul Ankaram Portfolio
VITE_APP_DESCRIPTION=Cloud Engineer & DevOps Enthusiast
```

---

## 🧑‍💻 Customization Guide

| Section             | File                                  |
| ------------------- | ------------------------------------- |
| Personal Info       | `HeroSection.jsx`, `AboutSection.jsx` |
| Projects Showcase   | `ProjectsSection.jsx`                 |
| Tech Stack Carousel | `TechStackSection.jsx`                |
| Contact Details     | `ContactSection.jsx`                  |

---

## 📈 Performance Highlights

* ⚡ **Lighthouse Score**: 90+ across all metrics
* 🧠 **SEO**: Meta tags + structured data
* 🔀 **Code Splitting** for better performance
* 🐢 **Lazy Loading** to improve load times

---

## 🤝 Contributing

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/xyz`)
3. Commit your changes (`git commit -m 'add feature'`)
4. Push to the branch (`git push origin feature/xyz`)
5. Open a Pull Request

---

## 📜 License

This project is licensed under the [MIT License](LICENSE)

---

## 📬 Contact Me

* 📧 Email: **[ankaramrahul8@gmail.com](mailto:ankaramrahul8@gmail.com)**
* 💼 LinkedIn: [Rahul Ankaram](https://www.linkedin.com/in/rahul-ankaram-rahul-ankaram-9356b3211)
* 💻 GitHub: [RahulAnkaram6](https://github.com/RahulAnkaram6)

---

Built with ❤️ by **Rahul Ankaram**

---

Would you like screenshots added step by step in this README, or a PDF version too?

