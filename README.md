# Portfolio Dev - Diana Vidal

Welcome to my portfolio repository! This project showcases my work, skills, and open-source contributions in a visually appealing and responsive design.

## 🌟 Features

- **Responsive Design**: Fully optimized for all devices, from desktops to mobile.
- **Dark Mode**: Switch seamlessly between light and dark themes for a modern look.
- **Interactive Sections**:
  - Featured Projects
  - Open Source Contributions
  - Skills Overview
  - Contact Form

## 🚀 Technologies Used

### Frontend

- **Languages**:
  - HTML
  - CSS (Tailwind CSS)
  - JavaScript
- **Frameworks**: Astro
- **Build Tools**: Vite
- **Deployment**: Hosted on [Netlify](https://www.netlify.com/)

### Backend

The contact form is handled by **Netlify Forms**, so there is no server to deploy or pay for:

- The form is detected automatically by Netlify on deploy (`data-netlify="true"`).
- Form detection must be enabled in **Site configuration → Forms → Form detection** (enable it once, then redeploy).
- Submissions are stored in the Netlify dashboard (Site configuration → Forms).
- To receive them by email, add a **Form notification** (Site configuration → Forms → Form notifications → Email notification) with your address.

> The `backend/` folder contains the original Express + Nodemailer service that used to run on Railway. It is kept for reference only and is no longer used by the site.

## 🌐 Live Preview

You can view the live version of the portfolio at: [Diana Vidal's Portfolio](https://diana-vidal-portfolio.netlify.app/)

## 📬 Contact

Feel free to reach out if you’d like to collaborate or have any questions:

- **Email**: [dianavidal.dev@gmail.com](mailto:dianavidal.dev@gmail.com)
- **LinkedIn**: [https://www.linkedin.com/in/diana-vidal-gonzalez/](#)

---

Made with ❤️ by Diana Vidal.
