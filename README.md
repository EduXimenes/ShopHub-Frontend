# 🛒 ShopHub Frontend

<div align="center">
  <img src="https://img.shields.io/badge/Angular-19-red?style=for-the-badge&logo=angular" alt="Angular 19">
  <img src="https://img.shields.io/badge/TypeScript-5.0-blue?style=for-the-badge&logo=typescript" alt="TypeScript">
  <img src="https://img.shields.io/badge/TailwindCSS-3.4-blue?style=for-the-badge&logo=tailwindcss" alt="TailwindCSS">
  <img src="https://img.shields.io/badge/NgRx-19-purple?style=for-the-badge&logo=ngrx" alt="NgRx">
</div>

## 📋 Sobre o Projeto

Frontend moderno e responsivo da plataforma de e-commerce **ShopHub**, desenvolvido com Angular 19+ usando as melhores práticas enterprise e arquitetura escalável.

## ✨ Funcionalidades

- 🔐 **Autenticação JWT** com guards e interceptors
- 🛍️ **Catálogo de produtos** com busca e filtros avançados
- 🛒 **Carrinho de compras** com persistência
- 📊 **Dashboard administrativo** completo
- 👤 **Perfil do usuário** com histórico de pedidos
- 🌓 **Tema escuro/claro** dinâmico
- 🌐 **PWA** com funcionalidades offline
- 📱 **Design responsivo** mobile-first

## 🚀 Stack Tecnológica

### Core
- **Angular 19** - Framework principal
- **TypeScript 5.0** - Linguagem
- **RxJS** - Programação reativa

### UI/UX
- **Angular Material 19** - Componentes base
- **TailwindCSS 3.4** - Styling utilitário
- **PrimeNG 18** - Componentes avançados
- **Angular Animations** - Animações suaves

### Estado & Data
- **NgRx 19** - Gerenciamento de estado
- **Angular HTTP Client** - Comunicação com API
- **Angular Reactive Forms** - Formulários reativos

### Desenvolvimento
- **Angular CLI 19** - Tooling
- **ESLint + Prettier** - Code quality
- **Jest** - Testes unitários
- **Cypress** - Testes E2E

## 🛠️ Instalação e Configuração

### Pré-requisitos
- Node.js 18+
- npm 9+
- Angular CLI 19+

### Instalação
```bash
# Clone o repositório
git clone https://github.com/[seu-usuario]/shophub-frontend.git
cd shophub-frontend

# Instale as dependências
npm install

# Execute em modo desenvolvimento
ng serve
```

A aplicação estará disponível em `http://localhost:4200`

## 📁 Estrutura do Projeto

```
src/
├── app/
│   ├── core/                    # Singleton services, guards
│   │   ├── guards/
│   │   ├── interceptors/
│   │   └── services/
│   ├── shared/                  # Shared components, pipes, directives
│   │   ├── components/
│   │   ├── pipes/
│   │   ├── directives/
│   │   ├── models/
│   │   └── utils/
│   ├── features/                # Feature modules
│   │   ├── auth/
│   │   ├── products/
│   │   ├── shopping/
│   │   ├── admin/
│   │   └── profile/
│   ├── layout/                  # Layout components
│   │   ├── header/
│   │   ├── footer/
│   │   ├── sidebar/
│   │   └── navigation/
│   └── store/                   # NgRx store
│       ├── auth/
│       ├── products/
│       ├── shopping/
│       └── ui/
├── assets/                      # Static assets
├── environments/                # Environment configs
└── styles/                      # Global styles
```

## 🧪 Testes

```bash
# Testes unitários
npm run test

# Testes unitários com coverage
npm run test:coverage

# Testes E2E
npm run e2e

# Lint
npm run lint
```

## 🚀 Build e Deploy

```bash
# Build para produção
npm run build

# Build com análise de bundle
npm run build:stats

# Preview do build de produção
npm run preview
```

## 🔧 Scripts Disponíveis

| Script | Descrição |
|--------|-----------|
| `ng serve` | Executa em modo desenvolvimento |
| `ng build` | Build para produção |
| `ng test` | Executa testes unitários |
| `ng e2e` | Executa testes E2E |
| `ng lint` | Executa linting |
| `ng generate` | Gera componentes, services, etc. |

## 📈 Performance

- ⚡ **Lazy Loading** de módulos
- 📦 **Code Splitting** automático
- 🗂️ **Virtual Scrolling** para listas grandes
- 💾 **Service Worker** para cache
- 🔄 **Preloading Strategies** otimizadas

## 🎨 Customização

### Temas
O projeto suporta temas claro e escuro. Para customizar:

```scss
// src/styles/themes.scss
$custom-primary: mat.define-palette(mat.$blue-palette, 600);
```

### Tailwind
Configure cores e tokens em `tailwind.config.js`:

```js
theme: {
  extend: {
    colors: {
      primary: { /* suas cores */ }
    }
  }
}
```

## 🤝 Contribuição

1. Fork o projeto
2. Crie sua feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add: Amazing feature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 🔗 Links Relacionados

- [Backend Repository](https://github.com/[seu-usuario]/shophub-backend)
- [Design System](https://www.figma.com/[link-do-design])
- [API Documentation](https://api.shophub.com/docs)

## 📞 Contato

- **GitHub**: [@seu-usuario](https://github.com/seu-usuario)
- **LinkedIn**: [Seu Nome](https://linkedin.com/in/seu-perfil)
- **Email**: seu.email@example.com

---

<div align="center">
  Desenvolvido com ❤️ por [Seu Nome]
</div>