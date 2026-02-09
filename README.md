# Atacadão App

Uma aplicação web moderna de e-commerce desenvolvida com React, TypeScript e Vite. O projeto oferece uma experiência de compra intuitiva com autenticação de usuários, carrinho de compras, navegação por categorias e interface responsiva.

## 📋 Pré-requisitos

- Node.js (versão 16 ou superior)
- npm (versão 7 ou superior) ou yarn

## 🚀 Como Começar

### 1. Instalação

Clone o repositório e instale as dependências:

```bash
git clone <seu-repositorio>
cd atacadao-app
npm install
```

### 2. Executar em Desenvolvimento

Para iniciar o servidor de desenvolvimento com hot reload:

```bash
npm run dev
```

A aplicação estará disponível em `http://localhost:5173`

### 3. Build para Produção

Para compilar e gerar a build otimizada:

```bash
npm run build
```

### 4. Preview da Build

Para visualizar a build de produção localmente:

```bash
npm run preview
```

## 📁 Estrutura do Projeto

```
src/
├── assets/                 # Recursos estáticos (imagens, ícones)
├── pages/                  # Páginas da aplicação
│   ├── auth/              # Página de autenticação
│   │   ├── Auth.tsx
│   │   ├── Auth.css
│   │   └── IAuth.ts
│   └── home/              # Página inicial
│       ├── Home.tsx
│       ├── Home.css
│       ├── components/    # Componentes específicos da página
│       │   ├── Carousel.tsx
│       │   └── Section.tsx
│       ├── interfaces/
│       │   ├── CarouselProps.ts
│       │   └── SectionProps.ts
│       └── styles/
│           ├── Carousel.css
│           └── Section.css
├── shared/                # Componentes reutilizáveis
│   ├── card/             # Componente de card
│   ├── loading/          # Componente de loading
│   ├── modal/            # Componente de modal
│   ├── navbar/           # Barra de navegação
│   └── search/           # Barra de busca
├── providers/            # Context Providers
│   ├── CartProvider.tsx  # Gerenciamento de carrinho
│   ├── ModalProvider.tsx # Gerenciamento de modais
│   ├── ICartContextProps.ts
│   └── IModalContextProps.ts
├── routes/               # Configuração de rotas
│   └── CommunRouter.tsx
├── App.tsx              # Componente raiz
├── main.tsx             # Ponto de entrada
├── App.css
└── index.css
```

## 🛠️ Tecnologias Utilizadas

- **React 19** - Biblioteca UI
- **TypeScript** - Tipagem estática
- **Vite** - Build tool e dev server
- **React Router** - Roteamento da aplicação
- **React Icons** - Ícones
- **Context API** - Gerenciamento de estado global

## 📝 Scripts Disponíveis

| Comando | Descrição |
|---------|-----------|
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Compila o projeto para produção |
| `npm run preview` | Visualiza a build de produção |
| `npm run lint` | Executa o linter ESLint |

## 🎯 Funcionalidades Principais

- ✅ **Sistema de Autenticação** - Páginas dedicadas para login/registro
- 🛒 **Carrinho de Compras** - Gerenciamento com Context API
- 🗂️ **Navegação por Categorias** - Organização de produtos
- 🔍 **Barra de Busca** - Procurar produtos
- 🎨 **Interface Responsiva** - Adaptável a diferentes tamanhos de tela
- 📱 **Componentes Reutilizáveis** - Arquitetura modular

## 🏗️ Arquitetura

A aplicação segue uma arquitetura modular com separação clara de responsabilidades:

- **Pages**: Componentes de página de alto nível
- **Shared**: Componentes reutilizáveis em toda a aplicação
- **Providers**: Gerenciamento de estado global com Context API
- **Routes**: Configuração centralizada de rotas

## 📦 Gerenciamento de Estado

O projeto utiliza **Context API** para gerenciar estado global:
- `CartProvider` - Gerencia o estado do carrinho de compras
- `ModalProvider` - Controla a exibição de modais

## 🔧 Configuração

- **Vite Config**: [vite.config.ts](vite.config.ts)
- **TypeScript Config**: [tsconfig.json](tsconfig.json)
- **ESLint Config**: [eslint.config.js](eslint.config.js)

## 📄 Licença

Este projeto é licenciado sob a MIT License.
