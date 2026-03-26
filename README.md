# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default tseslint.config({
  extends: [
    // Remove ...tseslint.configs.recommended and replace with this
    ...tseslint.configs.recommendedTypeChecked,
    // Alternatively, use this for stricter rules
    ...tseslint.configs.strictTypeChecked,
    // Optionally, add this for stylistic rules
    ...tseslint.configs.stylisticTypeChecked,
  ],
  languageOptions: {
    // other options...
    parserOptions: {
      project: ['./tsconfig.node.json', './tsconfig.app.json'],
      tsconfigRootDir: import.meta.dirname,
    },
  },
})
```

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default tseslint.config({
  plugins: {
    // Add the react-x and react-dom plugins# 💬 Random Phrase Generator

A simple web application that generates random phrases for users. Built with React, TypeScript, and Vite.

---

## 🚀 About the Project

This project was developed to practice front-end development using modern tools and to simulate real user interactions.

Users can generate random phrases dynamically through the interface.

---

## 🛠️ Technologies Used

- React  
- TypeScript  
- Vite  
- HTML & CSS  

---

## ⚙️ Features

- Generate random phrases  
- Interactive UI  
- Fast and responsive interface  

---

## 🧪 QA Perspective

This project can be used to practice:

- Functional testing  
- UI validation  
- Button interaction testing  
- Edge case testing (e.g., repeated phrases, empty states)  
- Usability testing  

---

## 📸 Preview

(Add a screenshot here)

---

## 📂 How to Run

```bash
npm install
npm run dev
    'react-x': reactX,
    'react-dom': reactDom,
  },
  rules: {
    // other rules...
    // Enable its recommended typescript rules
    ...reactX.configs['recommended-typescript'].rules,
    ...reactDom.configs.recommended.rules,
  },
})
```
## 📌 Purpose

This project is part of my journey into Quality Assurance (QA), where I combine development knowledge with a strong focus on software quality and user experience.
---

## 👩‍💻 Author

Fernanda Marques  
GitHub: https://github.com/NandaTechLabs
