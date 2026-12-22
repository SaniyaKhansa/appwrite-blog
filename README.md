# MegaBlog – Full-Stack Blogging Application

MegaBlog is a full-stack blogging web application built using React.js and Appwrite. It allows users to create and manage blog posts through a user-friendly interface with secure authentication and rich text editing capabilities.

## 🚀 Live Demo

[Visit MegaBlog](https://appwrite-blog-4dj1h9s0t-saniya-khansa.vercel.app/)

## ✨ Features

- **User Authentication:** Secure user signup, login and logout functionality using Appwrite.
- **Create Blog Posts:** Users can create and publish their own blog posts.
- **Edit & Delete Posts:** Users can update or delete their existing posts.
- **Rich Text Editor:** Integrated TinyMCE for writing and formatting blog content.
- **Featured Image Upload:** Upload and manage images for blog posts.
- **Post Status Management:** Manage posts using active and inactive statuses.
- **User-Specific Content:** Users can manage their own blog posts.
- **Responsive Interface:** User-friendly web interface across supported screen sizes.

## 🛠️ Technologies Used

- **Frontend:** React.js, JavaScript, HTML5, CSS3
- **Build Tool:** Vite
- **Backend Services:** Appwrite
- **Rich Text Editor:** TinyMCE
- **Deployment:** Vercel
- **Version Control:** Git and GitHub

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/SaniyaKhansa/appwrite-blog.git
```

### 2. Navigate to the Project Directory

```bash
cd appwrite-blog
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory and add the required Appwrite configuration:

```env
VITE_APPWRITE_URL=your_appwrite_endpoint
VITE_APPWRITE_PROJECT_ID=your_project_id
VITE_APPWRITE_DATABASE_ID=your_database_id
VITE_APPWRITE_COLLECTION_ID=your_collection_id
VITE_APPWRITE_BUCKET_ID=your_bucket_id
```

Add any other environment variables required by your project.

### 5. Start the Development Server

```bash
npm run dev
```

Open the local URL displayed in your terminal to access the application.

## 📁 Project Structure

```text
appwrite-blog/
├── public/
├── src/
│   ├── appwrite/
│   ├── assets/
│   ├── components/
│   ├── conf/
│   ├── pages/
│   ├── store/
│   └── main.jsx
├── .env
├── .gitignore
├── index.html
├── package.json
└── vite.config.js
```

*Note: The structure above is illustrative. Adjust it to match your actual repository.*

## 🔐 Security

- Environment-specific configuration is managed through environment variables.
- Do not expose private API keys or credentials in the repository.
- Configure appropriate Appwrite permissions for user authentication and content management.

## 👩‍💻 Author

**Saniya Khansa**

- GitHub: [@SaniyaKhansa](https://github.com/SaniyaKhansa)
- LinkedIn: [Saniya Khansa](https://www.linkedin.com/in/saniya-khansa-b85722329/)

---

⭐ If you find this project useful, consider giving it a star!





# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
