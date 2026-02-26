# 🩺 Plataforma Connect — Médicos & Dentistas

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white" alt="Sass" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
</p>

> **Desafio Front-end:** Desenvolvimento de uma aplicação moderna e acolhedora para apresentar informações, serviços e especialidades relacionadas à saúde geral e bucal.
---

**Deploy:** https://projeto-medicos.vercel.app/

---

## 📝 Sobre o Projeto

O objetivo deste projeto é criar o portal **Médicos & Dentistas**, um ambiente fluido e agradável que ajude o usuário a navegar entre especialidades médicas. A interface foi desenhada para transmitir confiança, profissionalismo e bem-estar.

Este é um projeto focado em **código puro e autoral**, sem o uso de frameworks de UI prontos, priorizando a lógica de componentes e estilização manual.

---

## 🎯 Objetivos Principais

* **Navegação Fluida:** Implementação de rotas dinâmicas para uma experiência SPA (Single Page Application).
* **UI/UX Saudável:** Paleta de cores baseada em Azul (Saúde 💙), Branco (Higiene 🦷) e Verde (Bem-estar 💚).
* **Componentização:** Divisão da interface em unidades reutilizáveis e fáceis de manter.

---

## 🧩 Regras do Desafio

### ✅ Tecnologias & Ferramentas
* **React.js (Vite):** Estrutura base da aplicação.
* **React Router DOM:** Gerenciamento de rotas (`/` para Home e `/voluntario` para Cadastro).
* **Sass (SCSS):** Uso obrigatório de variáveis, aninhamento e módulos.
* **Responsividade:** Uso estratégico de `rem`, `%`, `vh/vw` e **Flexbox**.
* **Tipografia:** Fonte *Inter* (Google Fonts).

### ❌ Restrições (O Desafio)
* Proibido o uso de **CSS Grid**.
* Proibido o uso de **Position** (absolute, relative, sticky).
* Proibido frameworks de estilo (Bootstrap, Tailwind, etc.).
* Proibido bibliotecas de componentes prontos.

---

## 📂 Estrutura de Pastas

```text
src/
├── assets/          # Ícones e imagens (.png, .svg).
├── components/      # Componentes globais (Header, Footer, InfoCard).
├── hook/            # Hooks customizados (useClickOutside).
├── pages/           # Views principais (Home, Voluntario, Mentoria, etc).
├── App.jsx          # Configuração de Rotas e lógica principal.
├── main.jsx         # Ponto de entrada do React.
└── globalStyles.scss # Variáveis e resets globais.
```
## 🚀 Como Rodar o Projeto

Siga os passos abaixo para configurar o ambiente localmente:
Acesse a pasta do projeto:
```bash
cd Projeto-Medicos-VaiNaWeb-
```

Instale as dependências (incluindo as bibliotecas necessárias):
```bash
npm install
npm install react-router-dom sass
```

Inicie o servidor de desenvolvimento:
```bash
npm run dev
```
