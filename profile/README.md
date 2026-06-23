# IT 3A Collaborative Organization

Welcome to IT 3A Collaborative Organization for:

* **IT 331 – Application Development and Emerging Technologies (ADET)**
* **IT 332 – Integrative Programming and Technologies**

This organization serves as the collaborative development environment for student capstone projects. It provides a structured workspace where students develop full-stack applications by integrating frontend applications, backend services, automated testing, and professional software development workflows.

The organization follows an industry-inspired software development process where students practice collaborative programming using GitHub repositories, feature branches, pull requests, automated testing, and continuous integration.

---

# Subject Overview

## IT 331 – Application Development and Emerging Technologies

### Frontend Development and Quality Assurance

IT 331 focuses on the development of modern frontend applications using React and Progressive Web Application (PWA) technologies.

Students are expected to:

* Develop responsive and user-centered interfaces
* Implement reusable React components
* Apply Test-Driven Development (TDD)
* Perform component and frontend testing
* Automate frontend quality checks

Primary Technologies:

* React
* Vite
* Progressive Web Application (PWA)
* Vitest
* React Testing Library
* Playwright
* GitHub Actions

---

## IT 332 – Integrative Programming and Technologies

### Backend Development and System Integration

IT 332 focuses on backend application development, API creation, database integration, and server-side programming.

Students are expected to:

* Develop RESTful APIs
* Implement backend business logic
* Integrate databases
* Apply backend testing practices
* Connect frontend and backend applications

Primary Technologies:

* Node.js
* Express.js
* REST API
* Database Management Systems
* API Testing Tools
* Automated Backend Testing
* GitHub Actions

---

# Full-Stack Development Workflow

Student projects follow a complete software development lifecycle:

```text
Requirement Analysis
        |
        v
Task Breakdown
        |
        v
Frontend Development (IT 331)
        |
        |
Backend Development (IT 332)
        |
        v
Testing and Validation
        |
        v
Continuous Integration
        |
        v
Project Deployment
```

---

# GitHub Development Workflow

All projects follow a collaborative Git workflow:

```text
Create Feature Branch
          |
          v
Develop Feature
          |
          v
Write Automated Tests
          |
          v
Create Pull Request
          |
          v
CI Pipeline Executes Tests
          |
          v
Instructor Review
          |
          v
Merge to Main Branch
```

---

# Testing Approach

The organization follows a progressive testing strategy.

## IT 331 Frontend Testing

### Component Testing

Students validate:

* React components
* User interactions
* Form behavior
* Client-side logic

Tools:

* Vitest
* React Testing Library

### Integration Testing

Students validate:

* Component communication
* API interaction
* Data handling

Tools:

* Vitest
* React Testing Library
* Mock Service Worker

### End-to-End Testing

Students validate:

* Complete user workflows
* Application behavior

Tools:

* Playwright

---

## IT 332 Backend Testing

Students validate:

* API endpoints
* Business logic
* Database operations
* Authentication processes

Testing activities include:

* Unit testing
* API testing
* Integration testing
* Automated validation

---

# Pull Request Requirements

Every Pull Request must:

✅ Follow the required branch workflow
✅ Include a clear feature description
✅ Include related automated tests
✅ Pass all CI checks
✅ Maintain acceptable code quality
✅ Receive required review approval

Pull Requests that fail automated tests should not be merged.

---

# Repository Structure

A typical full-stack project should follow:

```text
project-root/

├── frontend/
│   ├── src/
│   ├── tests/
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── src/
│   ├── tests/
│   ├── package.json
│   └── server.js
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── README.md
└── CONTRIBUTING.md
```

---

# Assessment Development Milestones

| Period  | IT 331 Focus                 | IT 332 Focus                        |
| ------- | ---------------------------- | ----------------------------------- |
| Prelim  | Component Testing            | Backend Unit Testing                |
| Midterm | Frontend Integration Testing | API and Service Integration Testing |
| Finals  | End-to-End Testing           | Full System Integration Testing     |

---

# Development Principles

Students are expected to practice:

* Test-Driven Development
* Clean and maintainable code
* Modular software design
* Version control best practices
* Collaborative programming
* Continuous Integration

The guiding principle of this organization is:

> "Quality software is built through collaboration, automation, and continuous validation."

---

# Tools and Technologies

Frontend:

* React
* Vite
* PWA
* Vitest
* React Testing Library
* Playwright

Backend:

* Node.js
* Express.js
* REST APIs
* Database Technologies

Development Tools:

* GitHub
* GitHub Actions
* Pull Requests
* Automated Testing
