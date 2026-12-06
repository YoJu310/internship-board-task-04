# 🎯 Internship Board - EdVyro

A full-stack Internship Board web application that allows users to browse internship opportunities, search and filter internships, view detailed information, and submit internship applications.

## 📌 Project Overview

The Internship Board provides a simple platform for students and applicants to discover internship opportunities based on domain and working mode.

The application consists of:

* A responsive frontend built using **HTML, CSS and JavaScript**
* A backend API built using **Node.js and Express.js**
* A **SQLite database** for storing internships and applications
* Search, filtering and pagination functionality
* Internship details and application forms
* Input validation and basic security features

## ✨ Features

### Internship Browsing

* Displays internship opportunities as cards.
* Each card shows:

  * Internship title
  * Company
  * Domain
  * Mode
  * Location
  * Stipend
  * Short description
* Users can open an internship to view complete details.

### 🔍 Search

Users can search internships by:

* Internship title
* Company
* Description

### 📚 Domain Filter

Available domains include:

* Full Stack Development
* Frontend Development
* Backend Development
* UI/UX Design
* Data Analytics
* Data Science
* Cyber Security

### 💼 Mode Filter

Users can filter internships by:

* Remote
* On-site
* Hybrid

### 📄 Pagination

The frontend displays **6 internships per page** and provides:

* Previous button
* Next button
* Current page information

The backend supports pagination through `page` and `limit` query parameters.

### 📋 Internship Details

Clicking **View Details** opens a modal containing:

* Internship title
* Company
* Domain
* Location
* Mode
* Stipend
* Duration
* Full description

### 📝 Apply for Internship

Users can apply directly through the application form.

The form collects:

* Full Name
* Email
* Portfolio URL (optional)
* Cover Letter (optional)

The application is sent to the backend and stored in the SQLite database.

### ✅ Application Validation

The backend validates:

* Internship ID
* Applicant name
* Email address
* Portfolio URL

Duplicate applications for the same internship using the same email are also prevented.

### 🔐 Security Features

The backend includes:

* Security headers
* CORS
* Input validation
* Email validation
* URL validation
* Application rate limiting

Applications are limited to **5 submissions per 15 minutes**.

---

## 🛠️ Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript
* Fetch API
* HTML Dialog / Modal

### Backend

* Node.js
* Express.js
* Body Parser
* CORS
* Express Rate Limit

### Database

* SQLite3

---

## 📁 Project Structure

```text
Internship-Board/
│
├── index.html
├── script.js
├── server.js
├── package.json
├── internships.db
└── README.md
```

### `index.html`

Contains the frontend structure, styling and UI components including:

* Header
* Search and filters
* Internship cards container
* Pagination
* Internship details modal
* Application modal

### `script.js`

Handles frontend functionality such as:

* Fetching internships
* Rendering internship cards
* Search
* Filtering
* Pagination
* Opening and closing modals
* Application submission
* Email validation
* HTML escaping

### `server.js`

Handles:

* Express server
* SQLite database
* Database initialization
* Internship seeding
* Internship APIs
* Application APIs
* Validation
* Rate limiting
* Security headers

---

## 🗄️ Database

The application uses SQLite.

### Internships Table

The `internships` table contains:

| Field         | Description               |
| ------------- | ------------------------- |
| `id`          | Unique internship ID      |
| `title`       | Internship title          |
| `company`     | Company name              |
| `domain`      | Internship domain         |
| `mode`        | Remote, On-site or Hybrid |
| `location`    | Internship location       |
| `duration`    | Internship duration       |
| `stipend`     | Monthly stipend           |
| `openings`    | Number of openings        |
| `description` | Internship description    |
| `skills`      | Required skills           |
| `created_at`  | Creation timestamp        |
| `updated_at`  | Last update timestamp     |

### Applications Table

| Field             | Description            |
| ----------------- | ---------------------- |
| `id`              | Application ID         |
| `internship_id`   | Applied internship ID  |
| `applicant_name`  | Applicant's name       |
| `applicant_email` | Applicant's email      |
| `portfolio_url`   | Portfolio URL          |
| `cover_letter`    | Applicant cover letter |
| `status`          | Application status     |
| `created_at`      | Application timestamp  |

The database also prevents duplicate applications for the same internship and email address.

---

## 📊 Internship Data

The application seeds **12 internships** into the database when the database is empty:

1. Frontend Intern - TechCorp
2. Backend Engineer - DataFlow Systems
3. UI/UX Designer - CreativeStudio
4. Data Analyst - InsightLabs
5. Cybersecurity Specialist - SecureNet
6. Data Science Intern - ML Innovations
7. Full Stack Developer - WebForce
8. Frontend Developer - PixelStudio
9. Quality Assurance Engineer - QualityFirst
10. Product Manager - InnovateTech
11. Mobile App Developer - AppCrafters
12. DevOps Engineer - CloudOps

---

## 🔗 API Endpoints

### Get Internships

```http
GET /api/internships
```

Supports:

```text
page
limit
search
domain
mode
```

Example:

```text
/api/internships?page=1&limit=6
```

### Get Single Internship

```http
GET /api/internships/:id
```

Example:

```text
/api/internships/INT-001
```

### Submit Application

```http
POST /api/applications
```

Request body:

```json
{
  "internship_id": "INT-001",
  "applicant_name": "John Doe",
  "applicant_email": "john@example.com",
  "portfolio_url": "https://example.com",
  "cover_letter": "I am interested in this internship."
}
```

### Get Applications

```http
GET /api/applications/:internship_id
```

Example:

```text
/api/applications/INT-001
```

### Health Check

```http
GET /api/health
```

Returns the current API status.

---

## ⚙️ Installation

### 1. Clone or download the project

Open the project folder in VS Code or another code editor.

### 2. Install dependencies

Open a terminal inside the project folder and run:

```bash
npm install
```

### 3. Start the backend server

Run:

```bash
node server.js
```

The server runs on:

```text
http://localhost:3000
```

### 4. Open the application

Open:

```text
http://localhost:3000
```

The Express server serves the frontend files from the project directory.

---

## 🔄 Application Flow

```text
User
  │
  ▼
Internship Board
  │
  ├── Search
  ├── Domain Filter
  ├── Mode Filter
  └── Pagination
        │
        ▼
   Internship Cards
        │
        ▼
   View Details
        │
        ▼
     Apply Now
        │
        ▼
  Application Form
        │
        ▼
   POST /api/applications
        │
        ▼
     Validation
        │
        ▼
   SQLite Database
        │
        ▼
Application Submitted
```

---

## 🔒 Validation & Error Handling

The application handles:

* Missing applicant name
* Invalid email address
* Invalid portfolio URL
* Missing internship ID
* Non-existent internship
* Duplicate applications
* Server/database errors
* Failed internship requests

The frontend also displays loading, empty and error states while fetching internship data.

---

## 🎨 User Interface

The interface includes:

* Responsive internship card grid
* Gradient header
* Search and filter section
* Internship detail modal
* Application modal
* Loading state
* Empty state
* Error state
* Pagination controls

The layout is responsive and adapts to smaller screen sizes.

---

## 🚀 Future Enhancements

Possible future improvements include:

* User authentication
* Admin dashboard
* Admin ability to add/edit/delete internships
* Application status tracking
* Resume upload
* Applicant profile
* Sorting by stipend or duration
* More advanced search
* Email notifications
* Cloud database
* Deployment to a production server

---

## 👩‍💻 Project Purpose

This project demonstrates the development of a full-stack web application with frontend-backend integration, REST APIs, database management, form handling, validation, filtering, pagination and basic security.

---

## 📄 License

This project is created for educational and project-development purposes.
