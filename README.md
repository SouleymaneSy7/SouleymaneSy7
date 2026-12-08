<!-- ============================== -->
<!-- GITHUB PROFILE README -->
<!-- Souleymane Sy (@SouleymaneSy7) -->
<!-- ============================== -->

<!-- Section 1: Custom Banner -->
<p align="center">
  <img src="./assets/my-github-banner.png" alt="Souleymane Sy - Frontend Developer Banner" />
</p>

<!-- Section 2: Introduction -->
I'm a frontend developer in Coyah, Guinea. I've been teaching myself web development since 2022 and I'm moving toward full-stack. I'm open to work as a web developer, frontend or full-stack, remote or in Guinea.

[Email](mailto:souleymanesycodes@gmail.com) · [LinkedIn](https://www.linkedin.com/in/souleymanesy7) · [Portfolio](https://terminal-portfolio-website-xi.vercel.app)

<!-- Section 3: About -->

## About

I build web applications with React and Next.js in TypeScript. I've also started on the back end: PostgreSQL, authentication and rate limiting. I learned from documentation, video courses and small projects, and my two biggest projects each took more than 100 hours (tracked with WakaTime).

- In 2024 I placed 3rd in "Le Repaire du Web", a contest on Enzo Ustariz's Discord community. About a dozen people took part.
- In 2025 I did a remote frontend internship at DevelopersHub Corporation, six to seven weeks long. Two of its projects are public: [ecommerce-frontend-design](https://github.com/SouleymaneSy7/ecommerce-frontend-design) and [Business Nexus](https://github.com/SouleymaneSy7/business-nexus).
- I have more than 80 repositories of my own, mostly Frontend Mentor and DevChallenges solutions.

<!-- Section 4: Selected Work -->
## Selected work

<!-- Section 4.1: Fyrre Magazine -->
### Fyrre Magazine

[Code](https://github.com/SouleymaneSy7/fyrre-magazine-website) · [Live demo](https://fyrre-magazine-website.netlify.app/)

A magazine site with articles, author pages and a podcast section, built from a design by Pawel Gola. Articles are written in MDX with frontmatter, and the category filter and pagination live in the URL. The newsletter sends through Resend with React Email templates, and the form is validated with react-hook-form and Zod on both the client and the server. Lighthouse gives it 97 for performance and 100 for accessibility, best practices and SEO.

Built with Next.js 16 (App Router), React 19, TypeScript, MDX, Tailwind CSS 4, Motion and GSAP.

<!-- Section 4.2: FX Checker -->
### FX Checker

[Code](https://github.com/SouleymaneSy7/fem-fx-checker-hackaton) · [Live demo](https://fem-fx-checker-hackaton.vercel.app)

A full-stack currency converter. I started it for the Frontend Mentor FM30 hackathon. It wasn't picked for the final, so I kept building it after the deadline.

Rates come from the European Central Bank through the Frankfurter API. You can convert, view historical charts and a currency-strength heatmap, compare several currencies, save favorites, set rate alerts and review a conversion log. With an account, all of it syncs between devices (Neon PostgreSQL with Drizzle ORM). Sign-in uses better-auth with email and password, Google or GitHub, and Upstash Redis rate limits the write routes. A GitHub Actions workflow runs lint, typecheck and build on every push.

In August 2026 Lighthouse gave it 100 for accessibility, best practices and SEO. Performance is 90 on desktop but 76 on mobile, where the LCP is 5.6 s. I still need to fix that.

Built with Next.js 16, React 19 (React Compiler), TypeScript, Tailwind CSS 4, shadcn/ui, Zustand, SWR, Recharts, Biome and Bun.

<!-- Section 4.3: Terminal Portfolio Website -->
### Terminal Portfolio Website

[Code](https://github.com/SouleymaneSy7/terminal-portfolio-website) · [Live demo](https://terminal-portfolio-website-xi.vercel.app)

The site works like a terminal: you type a command and it answers. It is also my portfolio, and I spent more than 130 hours on it.

It has 46 commands, each with `--help` and a `man` page, plus Tab autocomplete and Ctrl+R history search. You can switch between 31 OKLCH color themes and 15 monospace fonts. The keyboard sounds come from the Web Audio API, so the project ships no audio files. There is also a curl simulator protected against SSRF, and a GitHub profile viewer that uses both the REST and GraphQL APIs. For accessibility and security I used ARIA live regions, `prefers-reduced-motion`, DOMPurify and strict HTTP security headers.

Built with Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Bun.

<!-- Section 4.4: Conakry Website -->
### Conakry Website

[Code](https://github.com/SouleymaneSy7/conakry-website-challenge) · [Live demo](https://conakry-website-challenge-z4t7.vercel.app/)

A tourism site for my home city, titled "Conakry, Perle de l'Afrique de l'Ouest". I spent two weeks on it for the contest where I placed 3rd. It has a photo gallery, an interactive map (Leaflet), a video player, a timeline of the city's history, a food guide and visitor information.

Built with React 18, TypeScript, Sass, Vite and React Router.

<!-- Section 4.5: Other Projects -->
### Also

[dots-files](https://github.com/SouleymaneSy7/dots-files) holds my Arch Linux and Hyprland setup: Neovim with LazyVim, Kitty, Waybar and Rofi. I commented each setting to say what it does and what breaks if you change it. The interactive installer lets you pick from 25 components and backs up your existing configs before overwriting them.

<!-- Section 5: Stack -->
## Stack

<!-- Section 5.1: Frontend Frameworks and Libraries -->
### Frontend Frameworks & Libraries

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vue.js](https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vue.js&logoColor=4FC08D)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

<!-- Section 5.2: Styling and Design -->
### Styling & Design

![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)

<!-- Section 5.3: Animation and Motion -->
### Animation & Motion

![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=white)
![Framer](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)

<!-- Section 5.4: Tools and Platforms -->
### Tools & Platforms

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

<!-- Section 5.5: Code Editors -->
### Code Editors

![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Vim](https://img.shields.io/badge/Vim-019733?style=for-the-badge&logo=vim&logoColor=white)
![Neovim](https://img.shields.io/badge/Neovim-57A143?style=for-the-badge&logo=neovim&logoColor=white)
![LazyVim](https://img.shields.io/badge/LazyVim-2C2D30?style=for-the-badge&logo=neovim&logoColor=white)

<!-- Section 5.6: Operating Systems and Environment -->
### Operating Systems & Environment

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Pop!_OS](https://img.shields.io/badge/Pop!__OS-48B9C7?style=for-the-badge&logo=pop-os&logoColor=white)
![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=arch-linux&logoColor=white)
![Hyprland](https://img.shields.io/badge/Hyprland-58E1FF?style=for-the-badge&logo=wayland&logoColor=black)

I speak French (native) and English (professional working proficiency).

<!-- Section 6: Contact -->
## Contact

The fastest way to reach me is email: [souleymanesycodes@gmail.com](mailto:souleymanesycodes@gmail.com)

[LinkedIn](https://www.linkedin.com/in/souleymanesy7) · [Frontend Mentor](https://www.frontendmentor.io/profile/SouleymaneSy7) · [X](https://x.com/souleymanesy43)
