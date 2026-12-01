
<div align="center">

# Conference Event Organization

### A Full-Stack Conference Management & Registration Platform

A responsive, database-driven web application designed to streamline conference planning, attendee management, session registration, proposal approvals, and ticket selection.

![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?logo=mongoose&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)

**Penn State University | IST 256 | Full-Stack Development | Team Project**

</div>

---

## Project Overview

Conference Event Organization is a collaborative full-stack web application developed for IST 256 at The Pennsylvania State University.

The platform provides a centralized environment for conference organizers, speakers, and attendees to manage conference sessions, submit and review session proposals, register participants, and manage ticket selections.

Built using the MERN stack — MongoDB, Express.js, React, and Node.js — the application integrates a responsive frontend with RESTful backend services and a persistent cloud database.

Originally developed using HTML, CSS, Bootstrap, JavaScript, jQuery, JSON, and AJAX, the project evolved through multiple development iterations into a database-driven application featuring reusable React components, asynchronous API communication, CRUD operations, server-side validation, and structured system testing.

### Project Objectives

- Develop a responsive and intuitive conference management platform.
- Implement a maintainable, component-based frontend using React.
- Develop RESTful API services using Node.js and Express.js.
- Integrate MongoDB Atlas for persistent cloud-based data storage.
- Implement Create, Read, Update, and Delete operations across application resources.
- Maintain consistent data between frontend components, backend services, and database collections.
- Validate user input at both the frontend and backend levels.
- Conduct structured functional, integration, and end-to-end testing.
- Collaborate across multiple development responsibilities using Git and GitHub.

---

## Key Features

### 1. Conference Homepage

The homepage introduces the conference and provides centralized navigation to the application's primary features.

**Functionality:**

- Responsive conference landing page.
- Dynamically populated featured sessions retrieved from the backend API.
- Navigation to attendee sign-up, session management, registration, shopping cart, submissions, and approvals.
- Conference information and calls to action.
- Reusable React components.
- Database-driven content rather than hardcoded session information.

### 2. Session Management

The session management interface allows users to create, browse, search, edit, and delete conference sessions.

**Functionality:**

- Create sessions with unique identifiers, titles, descriptions, categories, speakers, formats, and ticket prices.
- Retrieve existing sessions from MongoDB through RESTful API requests.
- Edit existing session information using populated form fields.
- Delete session records from the database.
- Search and filter available conference sessions dynamically.
- Prevent duplicate session identifiers.
- Validate required fields and ticket prices.
- Display sessions through responsive, ticket-style cards.
- Preserve database-backed changes across browser refreshes.

### 3. Attendee Management and Sign-Up

The attendee management system allows participants to create attendee records and manage their information.

**Functionality:**

- Collect attendee names, email addresses, ages, and company information.
- Create and store attendee records in MongoDB.
- Retrieve registered attendees through backend API requests.
- Display attendee information in a searchable table.
- Filter attendees by name, email, or company.
- Edit existing attendee records.
- Delete attendee records.
- Validate email formats, names, ages, and required fields.
- Prevent duplicate attendee email addresses.
- Display success and error feedback based on backend responses.

Attendee information is stored in the shared database rather than relying exclusively on browser-local storage.

### 4. Conference Registration

The conference registration system enables attendees to register for individual conference sessions.

**Functionality:**

- Retrieve available sessions directly from the backend.
- Dynamically populate session selection fields.
- Collect participant information and optional registration notes.
- Support multiple participation types, including in-person, virtual, and VIP.
- Submit registration information through RESTful API requests.
- Store registration records in MongoDB.
- Associate registrations with selected conference sessions.
- Prevent duplicate registrations for the same session.
- Validate session selections and participant information.
- Display registration confirmations and server-generated error messages.

### 5. Shopping Cart and Ticket Management

The shopping cart provides an interactive storefront for selecting conference sessions and managing ticket quantities.

**Functionality:**

- Retrieve available sessions from the MongoDB-backed sessions API.
- Search available sessions.
- Add conference session tickets to the shopping cart.
- Update ticket quantities.
- Remove individual cart items.
- Clear shopping cart contents.
- Automatically calculate individual line totals and overall ticket costs.
- Maintain cart information across page refreshes.
- Add and update session information through a validated form.
- Communicate cart changes with backend services.
- Display responsive layouts and validation feedback.

Shopping cart data is persisted through backend services rather than being limited to temporary React component state.

Payment processing is not currently implemented.

### 6. Session Proposal Submissions

The submissions page allows prospective speakers to submit conference session proposals for review.

**Functionality:**

- Submit session titles, speaker names, email addresses, categories, and abstracts.
- Validate required proposal information.
- Validate speaker email addresses and abstract content.
- Send proposal data to the Node.js backend through asynchronous API requests.
- Store submitted proposals in MongoDB.
- Automatically assign a pending review status to new proposals.
- Display submission confirmations and validation messages.

### 7. Proposal Approval and Review System

The approvals page provides an organizer-facing interface for reviewing submitted conference proposals.

**Functionality:**

- Retrieve submitted proposals dynamically from MongoDB.
- Display proposal titles, speaker information, categories, and abstracts.
- Approve or reject submitted proposals.
- Filter proposals by review status.
- Display proposal counts by status.
- Edit existing proposal information.
- Delete submitted proposals.
- Persist review decisions through backend API updates.
- Maintain proposal status across browser refreshes.

**Proposal statuses:**

- Pending
- Approved
- Rejected

---

## Technology Stack

### Frontend

| Technology | Implementation |
|------------|----------------|
| React | Component-based frontend architecture |
| JavaScript ES6+ | Application logic, validation, and event handling |
| JSX | Declarative component markup |
| HTML5 | Semantic structure and form elements |
| CSS3 | Custom styling and interface design |
| Bootstrap | Responsive layouts and UI components |
| React Router | Client-side application navigation |
| Vite | Development server and build tooling |
| Fetch API | Asynchronous frontend-to-backend communication |

### Backend and Database

| Technology | Implementation |
|------------|----------------|
| Node.js | Server-side JavaScript runtime |
| Express.js | RESTful API development and routing |
| MongoDB | NoSQL document-based database |
| MongoDB Atlas | Cloud-hosted database infrastructure |
| Mongoose | Database schemas, models, and operations |
| dotenv | Environment variable configuration |
| CORS | Cross-origin communication between frontend and backend |
| JSON | API request and response formatting |

### Development and Testing

| Technology | Implementation |
|------------|----------------|
| Git | Source control and version management |
| GitHub | Collaborative development |
| npm | Dependency and package management |
| Oxlint | JavaScript static analysis |
| Chrome DevTools | Network inspection and frontend debugging |
| MongoDB Atlas Data Explorer | Database inspection and persistence verification |
| Test Plan Spreadsheet | Structured test execution and documentation |

---

## System Architecture

The application follows a three-tier architecture that separates the presentation layer, application logic, and database storage.

```text
┌────────────────────────────────────────────┐
│              PRESENTATION LAYER            │
│                                            │
│     React · JSX · Bootstrap · CSS          │
│          React Router · Fetch API          │
└─────────────────────┬──────────────────────┘
                      │
              HTTP / JSON Requests
                      │
                      ▼
┌────────────────────────────────────────────┐
│              APPLICATION LAYER             │
│                                            │
│          Node.js · Express.js              │
│      RESTful APIs · Validation · CRUD      │
└─────────────────────┬──────────────────────┘
                      │
                 Mongoose ODM
                      │
                      ▼
┌────────────────────────────────────────────┐
│                 DATA LAYER                 │
│                                            │
│               MongoDB Atlas                │
│                                            │
│  Attendees · Sessions · Submissions        │
│       Registrations · Shopping Cart        │
└────────────────────────────────────────────┘
```

### Application Data Flow

1. A user interacts with a React component.
2. The frontend validates the input and sends an HTTP request using the Fetch API.
3. Express.js routes the request to the appropriate backend service.
4. The backend validates the request and performs a database operation through Mongoose.
5. MongoDB stores, retrieves, updates, or deletes the corresponding document.
6. The backend returns a JSON response and HTTP status code.
7. React updates the interface based on the response.

This architecture separates user interface logic from database operations and supports maintainable full-stack development.

---

## Database Integration

The application uses MongoDB Atlas as its primary database, with Mongoose providing schema definitions and database interaction.

### Database Collections

| Collection | Purpose |
|------------|---------|
| `attendees` | Stores attendee information and account records |
| `sessions` | Stores conference sessions, descriptions, speakers, formats, and prices |
| `submissions` | Stores speaker proposals and approval statuses |
| `registrations` | Stores participant registrations and selected sessions |
| `carts` | Stores shopping cart information and ticket selections |

### Mongoose Models

| Model | Responsibility |
|-------|----------------|
| `Attendee.js` | Attendee information and validation |
| `Session.js` | Conference session records |
| `Submission.js` | Session proposals and review decisions |
| `Registration.js` | Conference registration records |
| `Cart.js` | Shopping cart data |

### Database Capabilities

- Persistent cloud-based data storage.
- Schema-based document organization.
- Unique record identification.
- Database-backed CRUD operations.
- Duplicate record validation.
- Shared data access across application pages.
- Environment-based database connection configuration.
- Initial session seeding and proposal migration scripts.
- Database inspection and persistence verification.

The migration from static JSON and browser storage to MongoDB represents a major development milestone, enabling application data to remain consistent across refreshes and backend requests.

---

## RESTful API and CRUD Operations

The Express.js backend provides RESTful services for communication between the React frontend and MongoDB database.

### CRUD Method Overview

| HTTP Method | Operation | Purpose |
|-------------|-----------|---------|
| `GET` | Read | Retrieve existing records |
| `POST` | Create | Create new records |
| `PUT` | Update | Modify existing records |
| `PATCH` | Partial Update | Modify specific record properties |
| `DELETE` | Delete | Remove existing records |

### API Resources

| Resource | Base Endpoint | Responsibility |
|----------|---------------|----------------|
| Attendees | `/attendees` | Attendee creation, retrieval, editing, and deletion |
| Sessions | `/sessions` | Conference session management |
| Submissions | `/submissions` | Proposal submission and review |
| Registrations | `/registrations` | Conference registration management |
| Cart | `/cart` | Shopping cart management |

### Attendee Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/attendees` | Retrieve attendee records |
| POST | `/attendees` | Create an attendee |
| PUT | `/attendees/:id` | Update attendee information |
| DELETE | `/attendees/:id` | Delete an attendee |

### Session Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/sessions` | Retrieve conference sessions |
| POST | `/sessions` | Create a session |
| PUT | `/sessions/:id` | Update a session |
| DELETE | `/sessions/:id` | Delete a session |

### Submission Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/submissions` | Retrieve submitted proposals |
| GET | `/submissions?status=pending` | Filter proposals by status |
| POST | `/submissions` | Create a session proposal |
| PUT | `/submissions/:id` | Edit proposal information |
| PATCH | `/submissions/:id` | Update proposal review status |
| DELETE | `/submissions/:id` | Delete a proposal |

### Registration Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/registrations` | Retrieve registration records |
| POST | `/registrations` | Create a registration |
| PUT | `/registrations/:id` | Update a registration |
| DELETE | `/registrations/:id` | Delete a registration |

### HTTP Response Handling

The backend uses HTTP response codes to communicate operation results and validation errors.

| Status Code | Meaning |
|-------------|---------|
| 200 | Successful request |
| 201 | Record successfully created |
| 400 | Invalid request or validation failure |
| 404 | Requested resource not found |
| 409 | Duplicate record or data conflict |
| 500 | Internal server error |

---

## Application Pages

| Route | Component | Description |
|-------|-----------|-------------|
| `/` | `Home.jsx` | Conference homepage and featured sessions |
| `/signup` | `Signup.jsx` | Attendee sign-up and management |
| `/sessions` | `Sessions.jsx` | Conference session CRUD and browsing |
| `/cart` | `Cart.jsx` | Shopping cart and ticket management |
| `/register` | `Register.jsx` | Conference session registration |
| `/submissions` | `Submissions.jsx` | Speaker proposal submission |
| `/approvals` | `Approvals.jsx` | Proposal review and management |

---

## Project Structure

```text
ConferenceEventOrganization/
│
├── README.md
│
└── conference-app/
    │
    ├── public/
    │   └── sessions.json
    │
    ├── server/
    │   │
    │   ├── data/
    │   │   └── submissions.json
    │   │
    │   ├── models/
    │   │   ├── Attendee.js
    │   │   ├── Cart.js
    │   │   ├── Registration.js
    │   │   ├── Session.js
    │   │   └── Submission.js
    │   │
    │   ├── routes/
    │   │   ├── attendees.js
    │   │   ├── cart.js
    │   │   ├── registrations.js
    │   │   ├── sessions.js
    │   │   └── submissions.js
    │   │
    │   ├── migrateSubmissions.js
    │   ├── seedSessions.js
    │   ├── server.js
    │   ├── package.json
    │   └── .gitignore
    │
    ├── src/
    │   │
    │   ├── assets/
    │   │   ├── image1.jpg
    │   │   └── image2.jpg
    │   │
    │   ├── components/
    │   │   └── Navbar.jsx
    │   │
    │   ├── pages/
    │   │   ├── Approvals.jsx
    │   │   ├── Cart.jsx
    │   │   ├── Home.jsx
    │   │   ├── Register.jsx
    │   │   ├── Sessions.jsx
    │   │   ├── Signup.jsx
    │   │   └── Submissions.jsx
    │   │
    │   ├── styles/
    │   │   ├── Approvals.css
    │   │   ├── Cart.css
    │   │   ├── Home.css
    │   │   ├── Navbar.css
    │   │   ├── Register.css
    │   │   ├── Sessions.css
    │   │   ├── Signup.css
    │   │   ├── Submissions.css
    │   │   └── global.css
    │   │
    │   ├── App.jsx
    │   └── main.jsx
    │
    ├── index.html
    ├── package.json
    ├── package-lock.json
    └── vite.config.js
```

### Application Organization

- **Components:** Reusable frontend interface elements.
- **Pages:** Individual React components responsible for application features.
- **Styles:** Page-specific CSS and shared global styling.
- **Models:** Mongoose schemas defining database document structures.
- **Routes:** Express.js routes handling API requests and database operations.
- **Server:** Backend configuration, middleware, database connection, and route integration.
- **Seed and Migration Scripts:** Utilities for populating the database and migrating existing JSON data.

---

## Getting Started

### Prerequisites

Before running the application, ensure the following are available:

- [Node.js](https://nodejs.org/)
- npm
- Git
- [MongoDB Atlas](https://www.mongodb.com/atlas)
- Access to a MongoDB database and connection string

### 1. Clone the Repository

```bash
git clone https://github.com/avasmolls/ConferenceEventOrganization.git
```

### 2. Navigate to the Application

```bash
cd ConferenceEventOrganization/conference-app
```

### 3. Install Frontend Dependencies

```bash
npm install
```

### 4. Install Backend Dependencies

```bash
cd server
npm install
```

### 5. Configure Environment Variables

Create a `.env` file inside the `conference-app/server/` directory.

```env
MONGODB_URI=your_mongodb_connection_string
PORT=3001
```

Replace the placeholder with a valid MongoDB connection string.

Ensure the MongoDB database user has the necessary permissions and that the appropriate network access settings are configured in MongoDB Atlas.

**Never commit database credentials or your `.env` file to GitHub.**

### 6. Initialize Database Data (Optional)

The repository includes scripts for seeding conference sessions and migrating existing proposal data.

```bash
node seedSessions.js
node migrateSubmissions.js
```

Review the scripts before running them against an existing database.

### 7. Start the Backend Server

From the `conference-app/server/` directory:

```bash
node server.js
```

The backend API runs on:

```text
http://localhost:3001
```

A successful database connection should be reported in the server console.

### 8. Start the Frontend

Open a second terminal and navigate to the `conference-app/` directory.

```bash
npm run dev
```

Open the development URL displayed in the terminal, typically:

```text
http://localhost:5173
```

Keep both the frontend and backend servers running while using the application.

### Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Starts the Vite development server |
| `npm run build` | Generates a production frontend build |
| `npm run preview` | Previews the production build |
| `npm run lint` | Runs JavaScript static analysis |
| `node server.js` | Starts the Express.js backend |
| `node seedSessions.js` | Populates initial session data |
| `node migrateSubmissions.js` | Migrates existing proposal data |

Run frontend commands from `conference-app/` and backend commands from `conference-app/server/`.

---

## Technical Implementation

### React Component Architecture

The frontend uses React functional components and Hooks to manage application behavior and dynamically render information.

- `useState` manages form values, application data, loading states, validation errors, and user interactions.
- `useEffect` handles asynchronous data retrieval and component synchronization.
- React Router enables client-side navigation.
- Reusable components reduce duplicated markup.
- Page-specific stylesheets improve organization and maintainability.

### Asynchronous API Communication

The frontend communicates with Express.js services through the Fetch API.

Application components send HTTP requests to retrieve or modify database-backed resources and process returned JSON responses.

This approach allows interface updates to be driven by backend data rather than static files or manual DOM manipulation.

### Frontend and Backend Validation

Validation is implemented throughout the application to improve data integrity and provide meaningful user feedback.

Validation includes:

- Required fields.
- Email address formatting.
- Attendee names and ages.
- Unique session identifiers.
- Duplicate attendee email addresses.
- Valid ticket prices and quantities.
- Valid conference session selections.
- Duplicate conference registrations.
- Proposal categories and abstract requirements.
- Valid proposal review statuses.

Backend validation provides an additional layer of protection when requests bypass frontend form validation.

### Persistent Data Management

Application information is stored in MongoDB instead of relying exclusively on React state, static JSON files, or browser storage.

This enables:

- Persistent attendee records.
- Persistent conference sessions.
- Persistent proposal submissions and approval decisions.
- Database-backed registration information.
- Shopping cart persistence.
- Consistent data retrieval across application pages.

### Error Handling

Frontend components and backend services communicate operation results through HTTP status codes, JSON responses, validation messages, and confirmation alerts.

Error handling addresses invalid input, duplicate records, missing resources, unsuccessful API requests, and database connection failures.

---

## Testing and Quality Assurance

A structured project test plan was developed to systematically evaluate frontend functionality, RESTful services, database connectivity, validation, and end-to-end application behavior.

Testing was coordinated across the six-member development team, with assigned test cases and documented evidence for individual application components.

### Testing Categories

| Category | Testing Focus |
|----------|---------------|
| Database Connectivity | Successful MongoDB connections and connection failure handling |
| Attendee Management | Attendee CRUD, duplicate emails, and field validation |
| Session Management | Session CRUD, duplicate identifiers, and invalid prices |
| Proposal Submissions | Proposal creation, retrieval, editing, and deletion |
| Approval Workflow | Approval and rejection status updates |
| Registration | Successful registration, duplicate prevention, and session selection |
| Shopping Cart | Adding, updating, removing, and persisting cart items |
| API Integration | HTTP methods, JSON responses, and error handling |
| Data Integrity | Consistency between frontend data and MongoDB records |
| End-to-End Testing | Complete workflows across React, Express.js, and MongoDB |
| Responsive Design | Interface behavior across different screen sizes |

### Test Plan Documentation

The shared testing spreadsheet organizes test cases by responsibility, execution steps, expected results, actual results, pass/fail status, and supporting evidence.

Testing documentation includes:

- Frontend screenshots.
- Backend server console output.
- Browser network requests and responses.
- MongoDB collection screenshots.
- Positive and negative validation scenarios.
- Before-and-after persistence verification.
- Documented defects and bug fixes.

### Example Test Cases

| Test Scenario | Expected Result |
|---------------|----------------|
| Start backend with valid MongoDB credentials | Successful database connection |
| Start backend with an invalid database URI | Connection failure is reported |
| Create an attendee | Attendee appears in the UI and database |
| Submit a duplicate attendee email | Request is rejected with an error |
| Create a conference session | Session becomes available through the API |
| Submit an invalid session price | Validation prevents the operation |
| Submit a session proposal | Proposal is stored with pending status |
| Approve a proposal | Updated status is persisted in MongoDB |
| Register for a conference session | Registration record is created |
| Submit a duplicate registration | Duplicate registration is rejected |
| Add a ticket to the shopping cart | Cart contents and total are updated |
| Refresh the shopping cart | Previously saved selections remain available |
| Remove a cart item | Cart contents and total reflect the removal |

---

## Development Process

The project was completed through multiple development iterations, progressively expanding its architecture and functionality.

### Phase 1 — Frontend Development

- Developed the initial conference website using HTML, CSS, and Bootstrap.
- Implemented JavaScript and jQuery interactions.
- Introduced JSON-based session data.
- Developed attendee sign-up, session management, registration, and shopping cart interfaces.
- Implemented client-side validation and responsive layouts.

### Phase 2 — React Migration

- Converted existing HTML pages into React components.
- Replaced direct DOM manipulation with declarative rendering.
- Migrated jQuery interactions to React event handlers.
- Introduced component state and React Hooks.
- Implemented client-side routing using React Router.
- Preserved existing functionality during the migration.

### Phase 3 — RESTful Services and Proposal Management

- Introduced a Node.js and Express.js backend.
- Developed session proposal submission functionality.
- Implemented proposal approval and rejection workflows.
- Established asynchronous frontend-to-backend communication.
- Introduced RESTful API routes and JSON responses.

### Phase 4 — MongoDB Database Integration

- Configured a MongoDB Atlas cluster.
- Established the database connection using Mongoose.
- Developed database schemas and models.
- Migrated application data away from static JSON storage.
- Implemented persistent attendee, session, and proposal operations.
- Connected React components to database-backed services.

### Phase 5 — Full-Stack Integration and Testing

- Expanded CRUD functionality across application resources.
- Integrated conference registration with MongoDB.
- Developed persistent shopping cart functionality.
- Strengthened frontend and backend validation.
- Improved application styling and responsiveness.
- Conducted structured functional and integration testing.
- Documented test evidence, database operations, and development contributions.

---

## Team and Contributions

Conference Event Organization was developed collaboratively by six students at The Pennsylvania State University.

| Team Member | Role and Primary Contributions |
|-------------|-------------------------------|
| **Ava Smolley** | **Team Lead, Database & Connection Lead, Testing & Documentation Lead** — React migration, MongoDB Atlas configuration, Mongoose connection, backend integration, session frontend development, proposal submission implementation, testing coordination, documentation, and presentation development |
| **Griffin Crothers** | **Attendee Backend & Database Developer** — attendee CRUD operations, backend validation, JavaScript functionality, database verification, and testing |
| **Anatoly DelGuercio** | **Sign-Up Frontend & Registration Backend Developer** — attendee editing and deletion, registration models and routes, JSON/AJAX integration, proposal approvals, and frontend/backend testing |
| **Chetan Konathala** | **Session & Proposal Backend Developer** — session CRUD operations, proposal API reliability, backend validation, database integrity, and CSS development |
| **Julianna Schwartz** | **Shopping Cart & Styling Developer** — persistent shopping cart functionality, cart API integration, responsive layouts, Bootstrap, and interface styling |
| **Caiden Young** | **Registration & Frontend Integration Developer** — registration API integration, dynamic homepage content, proposal backend development, HTML/JSX, and frontend testing |

### Team Leadership and Integration

The project required coordination across frontend development, backend services, database architecture, validation, and testing.

Team leadership responsibilities included:

- Establishing development priorities and dividing project responsibilities.
- Coordinating frontend and backend integration.
- Managing MongoDB Atlas configuration and shared database connectivity.
- Overseeing database models and API route integration.
- Troubleshooting connection and persistence issues.
- Developing and managing the shared testing plan.
- Coordinating test execution and supporting evidence.
- Consolidating technical documentation and presentation materials.

---

## Development Challenges and Solutions

### Migrating an Existing Application to React

The original application relied on traditional JavaScript and jQuery interactions.

Migrating to React required restructuring existing functionality around component state, Hooks, declarative rendering, and client-side routing while preserving previously implemented features.

The migration established a more maintainable frontend architecture and supported subsequent feature expansion.

### Integrating MongoDB with the Backend

Transitioning from static JSON and browser-local storage to a persistent cloud database required changes throughout the application.

This included:

- Configuring MongoDB Atlas.
- Establishing Mongoose connections.
- Defining database schemas.
- Developing RESTful routes.
- Updating frontend data retrieval and submission logic.
- Verifying database persistence.
- Troubleshooting environment configuration and connectivity.

### Maintaining Consistent Application Data

As additional features were integrated, maintaining consistency between frontend components, API responses, and database records became increasingly important.

Centralized backend services allowed application pages to retrieve information from a common database rather than independently maintaining static data.

### Coordinating Full-Stack Development

Because team members worked on different frontend and backend features, successful integration required consistent endpoint conventions, request formats, database structures, and Git workflows.

Structured task assignments and collaborative testing helped identify integration issues and verify application behavior.

### Testing and Debugging

The addition of persistent storage introduced new testing requirements beyond frontend functionality.

Testing included validating database records, inspecting HTTP requests, examining server logs, testing invalid inputs, and verifying that application changes remained available after browser refreshes.

---

## Skills and Learning Outcomes

This project provided practical experience in:

### Frontend Engineering

- React component architecture
- JavaScript and JSX development
- React Hooks and state management
- Client-side routing
- Responsive web design
- Form handling and validation
- Asynchronous data fetching
- Interface organization and maintainability

### Backend Engineering

- Node.js and Express.js development
- RESTful API architecture
- HTTP request and response handling
- CRUD implementation
- Server-side validation
- Error handling
- Environment variable management

### Database Engineering

- MongoDB Atlas configuration
- NoSQL database architecture
- Mongoose schema development
- Database connection management
- Document-based data modeling
- Persistent data storage
- Data migration and seeding
- Data integrity verification

### Software Engineering and Collaboration

- Full-stack system integration
- Functional and integration testing
- End-to-end workflow verification
- Technical documentation
- Git and GitHub collaboration
- Project leadership and task delegation
- Debugging and troubleshooting
- Collaborative software development

---

## Current Limitations

Conference Event Organization is an academic full-stack application and is not intended to function as a production-ready conference management service.

Current limitations include:

- No complete authentication or authorization system.
- Organizer-facing features are not protected by production-level role-based access controls.
- No integrated payment processing or completed checkout workflow.
- No automated email confirmation or notification system.
- No verified production deployment.
- Testing primarily relies on structured manual execution and documented evidence.

---

## Future Improvements

- [x] Migrate the frontend to React.
- [x] Implement RESTful backend services.
- [x] Integrate MongoDB Atlas.
- [x] Implement database-backed CRUD operations.
- [x] Develop proposal submission and approval workflows.
- [x] Implement persistent attendee registration.
- [x] Integrate shopping cart persistence.
- [x] Develop a structured project testing plan.
- [ ] Implement secure user authentication.
- [ ] Add role-based access control for organizers, speakers, and attendees.
- [ ] Integrate checkout and payment processing.
- [ ] Develop automated email confirmations.
- [ ] Introduce conference scheduling and calendar functionality.
- [ ] Develop an organizer analytics dashboard.
- [ ] Add automated unit, integration, and end-to-end tests.
- [ ] Establish continuous integration and deployment workflows.
- [ ] Deploy the application to a production hosting environment.
- [ ] Conduct comprehensive accessibility and performance evaluations.

---

## Project Takeaways

Conference Event Organization demonstrates the progression of a traditional frontend website into a full-stack, database-driven application.

Through multiple development iterations, the project expanded from static web pages and browser-based data handling to a component-based React frontend supported by Node.js, Express.js, MongoDB Atlas, and RESTful APIs.

The project demonstrates practical experience in full-stack software engineering, database integration, persistent data management, CRUD operations, responsive interface development, system testing, and collaborative project leadership.

A significant outcome was learning how independently developed application components can be integrated into a cohesive system while maintaining consistent data, reliable communication, and maintainable application architecture.

---

## Project Information

| Information | Details |
|-------------|---------|
| Institution | The Pennsylvania State University |
| Course | IST 256 |
| Project | Conference Event Organization |
| Project Type | Collaborative Full-Stack Web Application |
| Development Team | Six Members |
| Architecture | MERN Stack |
| Database | MongoDB Atlas |
| Status | Academic Project — Full-Stack Prototype |

**Repository:** [Conference Event Organization](https://github.com/avasmolls/ConferenceEventOrganization)

---

<div align="center">

**Developed collaboratively for IST 256 at Penn State University.**

Built with React, Node.js, Express.js, and MongoDB.

</div>
