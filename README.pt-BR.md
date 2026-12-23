<h1 align="center">Infográfico Interativo – Livro das Formas de Expressão</h1>

<p align="center">
  Uma aplicação web interativa para explorar e difundir o patrimônio cultural imaterial brasileiro.
</p>

<p align="center">
  <a href="README.md">English</a> | <strong>Português (BR)</strong>
</p>

<p align="center">
  <img src="web/docs/images/home.gif" alt="Prévia do Infográfico Interativo" width="100%">
</p>

Uma aplicação web interativa desenvolvida para promover a difusão do patrimônio cultural imaterial brasileiro por meio da Visualização da Informação, Arquitetura da Informação e Design de Experiência e Interface do Usuário (UX/UI).

O **Infográfico Interativo – Livro das Formas de Expressão** proporciona uma experiência digital para explorar os bens culturais registrados pelo Instituto do Patrimônio Histórico e Artístico Nacional (IPHAN), organizando informações em elementos visuais interativos que facilitam a descoberta e a compreensão dos conteúdos.

O projeto foi desenvolvido como parte de um Trabalho de Conclusão de Curso (TCC) do Bacharelado em Sistemas e Mídias Digitais da Universidade Federal do Ceará (UFC), integrando desenvolvimento de software, design de interação e pesquisa em patrimônio cultural.

## Sobre o Projeto

A aplicação tem como foco o **Livro das Formas de Expressão**, uma das categorias oficiais de registro do patrimônio cultural imaterial brasileiro mantidas pelo IPHAN.

A plataforma apresenta os bens culturais registrados por meio de uma interface interativa, permitindo explorar diferentes manifestações culturais e acessar informações detalhadas em uma experiência visual organizada.

O projeto foi concebido com uma arquitetura extensível, permitindo sua evolução para incorporar outros Livros de Registro do IPHAN.

O repositório utiliza uma **arquitetura monorepo**, reunindo a aplicação frontend e a API backend em um único repositório.

## Funcionalidades

### Exploração Interativa

- **Navegação Interativa:** Explore o infográfico por meio de seções organizadas e elementos visuais.
- **Cards de Bens Culturais:** Navegue pelos bens culturais registrados por meio de cards interativos.
- **Informações Detalhadas:** Acesse informações complementares por meio de overlays interativos.
- **Interface Responsiva:** Utilize a aplicação em diferentes tamanhos de tela.

### Gerenciamento de Conteúdo

- **Autenticação de Usuários:** Acesso seguro às funcionalidades administrativas.
- **Gerenciamento de Bens Culturais:** Cadastro, consulta, atualização e gerenciamento dos bens registrados.
- **Integração com API:** Consulta e gerenciamento de conteúdos por meio de uma API REST.
- **Estrutura de Registro Extensível:** Arquitetura preparada para incorporar outros Livros de Registro do IPHAN.

## Tecnologias

### Frontend

- React
- TypeScript
- Vite
- HTML5
- CSS3
- Tailwind CSS

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose

## Arquitetura

O projeto utiliza uma **arquitetura monorepo**, mantendo as aplicações frontend e backend dentro de um único repositório.

```text
infografico-interativo/
│
├── web/                    # Aplicação frontend
│   ├── src/
│   ├── public/
│   └── docs/
│       └── images/
│
├── api/                    # API REST backend
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── scripts/
│   └── server.js
│
├── README.md
└── README.pt-BR.md
```

### Frontend - Web

Responsável pela interface e experiência interativa, apresentando informações sobre o patrimônio cultural por meio de elementos visuais, seções organizadas e visualizações detalhadas dos conteúdos.

### Backend - API

Responsável pela autenticação, lógica de negócio e gerenciamento dos bens culturais, disponibilizando endpoints REST consumidos pela aplicação frontend.

A API segue uma arquitetura modular, separando responsabilidades entre controllers, models, routes e middleware.

## Visualização da Informação e Design

O projeto aplica princípios de Visualização da Informação para transformar conteúdos culturais em uma experiência digital acessível e interativa.

Entre as principais estratégias utilizadas estão:

- Organização hierárquica das informações.
- Segmentação dos conteúdos em seções temáticas.
- Representação visual por meio de cards interativos.
- Divulgação progressiva de informações através de overlays.
- Navegação contextual.
- Ilustrações como apoio visual aos conteúdos culturais.
- Design de interface responsivo.

O desenvolvimento da interface foi fundamentado nos princípios de:

- Visualização da Informação.
- Arquitetura da Informação.
- Experiência do Usuário (UX).
- Design de Interface (UI).
- Design de Interação.
- Interação Humano-Computador (IHC).
- Acessibilidade.

## Demonstração

**Acesse a aplicação:**

https://infografico-interativo.vercel.app

## Capturas de Tela

| Página Inicial | Cards dos Bens Culturais | Informações Detalhadas |
|:---:|:---:|:---:|
| ![Página Inicial](web/docs/images/home.png) | ![Cards](web/docs/images/cards.png) | ![Overlay](web/docs/images/overlay.png) |

## Status do Projeto

A versão inicial da plataforma está implementada, contemplando o Livro das Formas de Expressão e suas funcionalidades de gerenciamento de conteúdo.

Entre as possibilidades de evolução estão a inclusão de outros Livros de Registro do IPHAN:

- Livro dos Saberes.
- Livro das Celebrações.
- Livro dos Lugares.

## Equipe

| Integrante | Responsabilidades |
|---|---|
| **Mateus de Aquino** | Desenvolvimento Full-Stack, Arquitetura da Aplicação, UX/UI Design, Visualização da Informação e Pesquisa |
| **Pamela de Castro** | Ilustrações e artes |

## Projeto Acadêmico

Este projeto foi desenvolvido como Trabalho de Conclusão de Curso (TCC) do Bacharelado em Sistemas e Mídias Digitais da Universidade Federal do Ceará (UFC).

A pesquisa explora como os princípios de Visualização da Informação e Design de Interação podem contribuir para a difusão digital do patrimônio cultural imaterial brasileiro.

## Licença

Este projeto foi desenvolvido para fins acadêmicos e de pesquisa.
