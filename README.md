<h1 align="center">Infográfico Interativo - Livro das Formas de Expressão</h1>

<p align="center">   An interactive web application for exploring and promoting Brazilian intangible cultural heritage. </p>

<p align="center">   <strong>English</strong> | <a href="README.pt-BR.md">Português (BR)</a> </p>

<p align="center">
<img src="web/docs/images/home.gif" alt="Interactive Infographic Preview" width="100%">
</p>

An interactive web application designed to promote Brazilian intangible cultural heritage through Information Visualization, Information Architecture, and User Experience and User Interface Design (UX/UI).

The **Interactive Infographic – Book of Forms of Expression** provides an engaging digital experience for exploring cultural heritage registered by the National Institute of Historic and Artistic Heritage (IPHAN), organizing information into interactive visual elements that facilitate content discovery and understanding.

The project was developed as part of an undergraduate thesis in Digital Systems and Media at the Federal University of Ceará (UFC), combining software development, interaction design, and cultural heritage research.

## About the Project

The application focuses on the **Book of Forms of Expression**, one of the official registration categories for Brazilian intangible cultural heritage maintained by IPHAN.

It presents registered cultural assets through an interactive interface, allowing users to explore cultural manifestations and access detailed information through a structured visual experience.

The project was designed with an extensible architecture, allowing the platform to evolve and incorporate other IPHAN registration books in the future.

The repository follows a **monorepo architecture**, bringing together the frontend application and backend REST API.

## Features

### Interactive Exploration

- **Interactive Navigation:** Explore the infographic through organized sections and visual elements.
- **Cultural Heritage Cards:** Browse registered cultural assets through interactive cards.
- **Detailed Information:** Access additional information through interactive overlays.
- **Responsive Interface:** Explore the application across different screen sizes.

### Content Management

- **User Authentication:** Secure access to administrative features.
- **Cultural Asset Management:** Create, view, update, and manage registered cultural assets.
- **API Integration:** Retrieve and manage content through a REST API.
- **Extensible Registration Structure:** Architecture prepared to support additional IPHAN registration books.

## Technologies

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

## Architecture

The project uses a **monorepo architecture**, keeping the frontend and backend applications within a single repository.

```text
infografico-interativo/
│
├── web/                    # Frontend application
│   ├── src/
│   ├── public/
│   └── docs/
│       └── images/
│
├── api/                    # Backend REST API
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

Responsible for the user interface and interactive experience, presenting cultural heritage information through visual elements, organized sections, and detailed content views.

### Backend - API

Responsible for authentication, business logic, and cultural asset management, providing REST endpoints consumed by the frontend application.

The API follows a modular architecture, separating responsibilities across controllers, models, routes, and middleware.

## Information Visualization and Design

The project applies Information Visualization principles to transform cultural information into an accessible and interactive digital experience.

Key approaches include:

- Hierarchical information organization.
- Content segmentation into thematic sections.
- Visual representation through interactive cards.
- Progressive disclosure of information using overlays.
- Contextual navigation.
- Illustrations as visual support for cultural content.
- Responsive interface design.

The interface was developed based on principles of:

- Information Visualization.
- Information Architecture.
- User Experience (UX).
- User Interface Design (UI).
- Interaction Design.
- Human-Computer Interaction (HCI).
- Accessibility.

## Demonstration

**Live application:**

[https://infografico-interativo.vercel.app](https://infografico-interativo.vercel.app)

## Screenshots

| Home | Cultural Heritage Cards | Detailed Information |
| :--: | :---------------------: | :------------------: |
|      |                         |                      |

## Project Status

The initial version of the platform is implemented, featuring the Book of Forms of Expression and its content management functionality.

Future development may include additional IPHAN registration books:

- Book of Knowledge.
- Book of Celebrations.
- Book of Places.

## Team

| Member               | Responsibilities                                                                                        |
| -------------------- | ------------------------------------------------------------------------------------------------------- |
| **Mateus de Aquino** | Full-Stack Development, Application Architecture, UX/UI Design, Information Visualization, and Research |
| **Pamela de Castro** | Illustrations and Artwork                                                                               |

## Academic Project

This project was developed as an undergraduate thesis for the Bachelor's Degree in Digital Systems and Media at the Federal University of Ceará (UFC).

The research explores how Information Visualization and Interaction Design principles can contribute to the digital dissemination of Brazilian intangible cultural heritage.

## License

This project was developed for academic and research purposes.
