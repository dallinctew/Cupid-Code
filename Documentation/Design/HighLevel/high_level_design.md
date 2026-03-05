*Chat GPT was used in the creation of this document.*
# Cupid Code High-Level Design Document
Sprint Leader: Kayden Lancaster

Sprint Followers: Zac Cunningham, Greg Steele, Dallin Tew, Carter Johnson

## Contents
  - [Introduction](#1-introduction)
  - [System Overview](#2-system-overview)
  - [Architecture](#3-architecture)
  - [Major Components](#4-major-components)
  - [External Interfaces](#5-external-interfaces)
  - [User Interface Design](#6-user-interface-design)
  - [Input and Output](#7-input-and-output)
  - [Security](#8-security)
  - [Risks and Mitigations](#9-risks-and-mitigation)
  - [Data Design](#10-data-design)

## 1. Introduction
**Purpose**  
Provide a concise high‑level technical design for the current Cupid Code platform so the team can complete an MVP (Minimum Viable Product) that delivers the Must requirements (MoSCoW) for 2025–2026. This document aligns inherited code (frontend Vue app + Django backend) with the updated requirements specification and guides subsequent detailed design, implementation, and risk mitigation.

**Scope**  
Covers:  
- System context and current vs planned capabilities (AI assist, Gigs, payments, notifications).  
- Architectural style (web client + Django REST backend) and core component boundaries.  
- Roles and data domains (Dater, Cupid, Manager/Admin).  
- High‑level data handling (profiles, Gigs, feedback, authentication, future payments, AI session artifacts).  
- Integration points  Stripe, PayPal, weather **Implementation Reality:** (PayPal, messaging, location, OpenAI).  
Excludes: low‑level class diagrams, detailed endpoint specs, test plans, deployment runbooks (to be documented separately). References: Requirements Specification (requirements.md) for authoritative functional, nonfunctional, business, and user requirements.

**Audience**  
- Engineering team members adding features (AI, payments, notifications).  
- Product/managerial stakeholders validating scope vs requirements.  
- Security/review stakeholders assessing data handling and role boundaries.  
- New contributors needing a structural overview before reading code.

**Goals Alignment (Selected Musts)**  
- Real‑time AI feedback (listen + chat).  
- Multi‑role web access (desktop + mobile browsers).  
- External notifications (email/SMS planned).  
- Secure data handling & age gating.  
- Future payment rails (Stripe/PayPal) for funding and Cupid payouts.  
- Maintain extensibility for couple features and auditability.

**Non‑Goals (Current Release)**  
- Native mobile apps.  
- Full subscription tiering or microtransactions (explicit Won’t).  
- Full multilingual & advanced analytics dashboards (later phases).  

**Implementation Reality:** 
- **Goals Alignment (Selected Musts)**  
    - Real‑time AI feedback (listen + chat).  
    - Multi‑role web access (desktop + mobile browsers).  
    - Notifications (email/Push planned).  
    - Secure data handling.  
    - Future payment rails (PayPal) for funding and Cupid payouts.  

## 2. System Overview
**System Description**  
Cupid Code is a role‑based web application that assists users (primarily socially anxious or inexperienced Daters) with AI‑driven, context‑aware coaching and on‑demand human “Cupid” Gig interventions. The platform delivers:  
- Dater experience: AI chat + (future) passive listening for live guidance; scheduling and Gig request flows.  
- Cupid experience: Manage Gigs, respond to interventions, earnings and availability.  
- Manager/Admin: User oversight, future compliance/reporting, operational dashboards.  
Current stack:  
- Frontend: Vue 3 (Vite) SPA (router, components under src/, role‑specific views).  
- Backend: Django REST style views (api app) with SQLite (to migrate to managed cloud DB).  
- Auth: Username/password (working), role persisted in backend models.  
- AI: Placeholder endpoints; microphone capture pipeline present; logic for real guidance still minimal.  
- Storage: Local DB for users, Gigs, feedback scaffolding (see server/api/models.py). 
- Tests: Selenium UI scripts for login and role flows.  
**Implementation Reality:** 
- Tests: Playwright UI scripts for login, Gig creation, Payments, and role flows.  

**Legacy System Overview**  
Inherited (working or partial):  
- Authentication & role assignment.  
- Basic Vue SPA routing and layout.  
- Gig creation UI (no financial settlement).  
- Audio capture scaffolding + placeholders for AI responses.  
Partial / incomplete (to be delivered):  
- Funds pipeline (balances, deposits via Stripe/PayPal, payouts).  
- Real‑time notifications (web + external email/SMS).  
- AI reasoning + personalized memory (user preference persistence & adaptive coaching).  
- Feedback loops (post‑gig rating, AI reflection).  
- Security hardening (encryption fixes, PII handling, audit trails).  

**Planned Enhancements (Near Term)**  
- Integrate payment providers (abstracted service layer).  
- AI session store referencing user profile + prior Date context.  
- Notification subsystem (queued + provider adapters).  
- Role‑segregated data views and future couple privacy controls.  
- Deployment to Azure (containerized or managed app service).  

**Key Constraints / Assumptions**  
- Must remain mobile-first; performance acceptable for real‑time guidance within latency budgets (<1–2sec AI round trip after backend integration).  
- Incremental migration from SQLite to Azure Postgres/MySQL once payment + audit features start (avoids migration pain later).  
- Privacy: Microphone streaming only opt‑in per session; no permanent raw audio retention (derived features only).  

**High-Level Data Domains**  
- Identity & Roles (User, DaterProfile, CupidProfile, Manager/Admin).  
- Scheduling & Gigs (Gig requests, status, Cupid assignment, intervention notes). 
- AI Interaction (chat transcripts, advice events, memory embeddings—planned).  
- Financial (wallet, transactions, payouts—planned).  
    - **Implementation Reality:**
        - AI Interaction (chat transcripts, advice events, memory embeddings).  
        - Financial (Paypal checkout payment flow).  
- Feedback & Ratings (post‑gig + AI evaluation—planned).  
- Notifications (in-app + external dispatch queue—planned).  

**External / Future Integrations**  
- **Implementation Reality:**
    - these were not implemented
    - Payments: Stripe, PayPal (Must).  
    - Weather API (Could) for contextual planning.  
- Payments: PayPal (Must).  
- Location services (Could) for Cupid tracking.  
- Dating app API linking (Could).  
- Email/SMS provider (Twilio / SendGrid) for push-out notifications (Must for notifications objective).  

**Quality & NFR Priorities (Short Term)**  
- Security remediation (address encryption misuse, card storage via tokenization not raw DB).  
- Accessibility improvements (contrast, screen reader semantics in Vue components).  
- Reliability: Graceful degradation when AI or payment providers unavailable.  

**Architecture Diagram (Placeholder)**  
(Will depict: Browser SPA (Vue) → REST/JSON API (Django) → Data Layer (DB + future cache) → External Services (AI API, PayPal, Email/SMS). Will be added in Section 11.)

**Success Criteria for This Phase**  
- End-to-end flow: Dater logs in → requests AI help → receives contextual response referencing stored preferences.  
- Cupid Gig lifecycle visible (create → assign placeholder → mark complete).  
- Stubs for payment & notification services integrated behind clear service interfaces to enable parallel work streams.  


## 3. Architecture
### Architecture Style
Cupid Code is designed using a **client–server monolithic architecture** centered on **Django**. While the backend currently functions as a monolith for simplicity and rapid development, it is organized into **modular services** (authentication, scheduling, payments, AI integration, notifications). This modular design provides a clear **pathway to evolve into a service-oriented or microservices architecture** in the future if scalability demands increase.  

This style was chosen because:
- It is well-suited to the **team size** and **tight project deadlines**.  
- It allows for **simpler deployment** and maintenance compared to a microservices setup.  
- It leverages the **existing Django codebase** and ecosystem, minimizing onboarding time for developers.  
- It balances the need for quick iteration with long-term maintainability and potential scaling.

### Deployment View
Cupid Code will be deployed in **three environments**: local development, staging/testing, and production. Each environment mirrors the core setup to ensure smooth promotion of code between stages.  

- **Frontend (Vue.js):**  
  Compiled into static assets and served via **Azure App Service** or a **CDN** for fast delivery (Not Implemented).  
- **Backend (Django):**  
  Runs in an **Azure App Service container** with autoscaling enabled for higher loads (Not Implemented). Handles API requests, business logic, and orchestration of external services.  
- **Database (PostgreSQL):**  
  Deployed as a **managed Azure Database for PostgreSQL** instance (Not Implemented). Configured with automatic backups, encryption at rest, and role-based access controls.  
- **Secrets Management:**  
  Sensitive keys (API keys, DB credentials) stored in **Azure Key Vault**, never hardcoded (Not Implemented).  
- **Networking & DNS:**  
  Deployed behind **Azure Application Gateway** with HTTPS termination (Not Implemented). DNS configured via a custom domain with TLS certificates auto-renewed by **Azure Certificate Manager** (Not Implemented).  

This setup ensures **fast iteration for developers**, **secure production hosting**, and **cloud-native scalability**.

### Major Components & Interactions
Cupid Code follows a **three-tier separation of concerns** with clear boundaries between presentation, logic, and storage:

1. **Frontend (Presentation Layer)**  
   - Vue.js single-page application (SPA).  
   - Role-based portals for Daters, Cupids, and Admins.  
   - Communicates with backend solely via HTTPS API calls.  

2. **Backend (Application Layer)**  
   - Django monolith structured into modular apps (auth, scheduling, payments, notifications, AI).  
  - Celery + Redis handle background jobs like reminders, notifications, and AI feedback (Not Implemented).  
  - Integrates with third-party services: PayPal (payments) (Implemented), Stripe (Not Implemented), AI APIs (Not Implemented), email/SMS providers via SendGrid/Twilio (Partially Implemented).  

3. **Database (Data Layer)**  
   - PostgreSQL stores user accounts, schedules, orders, and logs.  
   - Payment methods are never stored directly; only tokens from Stripe/PayPal are persisted.  
   - Strict schema with foreign keys to preserve consistency.  

### Design Rationale
- **Maintainability:** Monolith reduces deployment complexity while modularization ensures clean code boundaries.  
- **Scalability:** Although currently monolithic, service boundaries allow migration to microservices as traffic grows.  
- **Security:** Data separation, managed services, and secure key handling reduce attack surface.  
- **Extensibility:** Easy to add subscription tiers, new AI integrations, or enhanced scheduling features.  
- **Cloud-Native:** Uses Azure-managed services for scalability, security, and monitoring out of the box.  

### Component Diagram
The following diagram illustrates Cupid Code’s architecture and external integrations:

```mermaid
graph TD
    A["User Browser (Vue.js SPA)"] -->|HTTPS API Calls| B["Django Backend (Monolithic Core)"]
    B --> C["PostgreSQL Database (Managed Azure Instance)"]
    B --> D["Celery + Redis (Background Tasks)"]
    B --> E["Payment Gateway (Stripe/PayPal)"]
    B --> F["AI Services (Chat/Coaching APIs)"]
    B --> G["Notification Services (Email/SMS Providers)"]
    H["Azure Key Vault (Secrets Storage)"] --> B
    I["Azure App Service (Hosting Backend)"] --> B
    J["CDN / Static Hosting (Serving Vue Assets)"] --> A
    K["Azure DNS + TLS (Custom Domain + HTTPS)"] --> A
```

## 4. Major Components

#### **Gig Request**
![Sequence-Diagram](./images/Sequence_Diagram.jpg)

### Frontend (Vue 3 + Vite)

- **Responsibilities**  
The frontend is responsible for rendering the user interface and ensuring a smooth, responsive experience across devices. It manages client-side routing, maintains global application state (e.g., authentication, session data, preferences), and enforces accessibility standards such as ARIA roles and keyboard navigation. It communicates with the backend via APIs and, where necessary, establishes WebSocket connections for real-time features like chat or live notifications.  

- **Technologies/Versions**  
Vue 3 (Composition API) provides a modular approach to building reactive components, while Vite handles efficient bundling and hot-module reloading for development. Vue Router manages client-side navigation, and Socket.io or native WebSocket clients support real-time updates.

**implementation reality:**
Vue 3.4.20 (Composition API) provides a modular approach to building reactive components, while Vite 7.2.2 handles efficient bundling and hot-module reloading for development. Vue Router 4.3.0 manages client-side navigation using hash-based routing. Real-time features are handled through polling mechanisms rather than WebSocket connections.  

- **Internal Interfaces**  
Common abstractions include an `apiClient` module for standardized HTTP requests, an `authStore` to track authentication state, a `notificationService` to manage system alerts, and reusable UI components to enforce consistency across the application.   

**implementation reality:**
Common abstractions include a `makeRequest` utility module for standardized HTTP requests, `auth.js` utilities to track authentication state, role-specific Vue component directories (DaterVues, CupidVues, ManagerVues), and reusable UI components (Banner, NavBar, Popup, Heart) to enforce consistency across the application.  



### Backend API (Django + DRF)

- **Responsibilities**  
The backend exposes a RESTful API that supports all client-facing features. It manages authentication and enforces role-based access for different user types (Dater, Cupid, Manager). It implements business logic such as matchmaking, chat storage, and media uploads. It also handles background jobs such as notification dispatch, analytics aggregation, and payment confirmation through asynchronous workers.  

- **Technologies/Versions**  
Django 5.x provides a secure and scalable foundation, while Django REST Framework (DRF) simplifies the creation of API endpoints. 

**Implementation Reality:**
Django 5.0.2+ provides a secure and scalable foundation, with REST API endpoints created using `@api_view` decorators and Django's built-in serialization. Django REST Framework 3.14.0+ is included but used selectively for specific functionality. 

- **Internal Interfaces**  
The backend is structured around `serializers` for data validation and formatting, `services/*` modules to encapsulate domain logic, `signals` for event-driven triggers, and `tasks.py` for asynchronous job execution.  

**Implementation Reality:**
The backend is structured around Django models for data persistence, `serializers.py` for data validation and formatting, `helpers.py` for utility functions, and dedicated service modules like `paypal_service.py` for external integrations. Background job processing is planned but not yet implemented.  



### Database (SQLite → Postgres)

- **Responsibilities**  
The database persists all critical application data, including users, profiles, matches, chat messages, financial transactions, and notification logs. It provides transactional integrity, supports relational queries, and ensures long-term data durability.  

- **Technologies/Versions**  
SQLite is used during development for its simplicity and lightweight setup. 

**Implementation Reality:** 
SQLite is currently used for both development and the current deployment for its simplicity and lightweight setup.

- **Internal Interfaces**  
Django models serve as the primary abstraction for interacting with the database. Repository/service layers may be introduced to separate business logic from persistence logic.  

**Implementation Reality:**
Django models serve as the primary abstraction for interacting with the database, with models defined for User, Dater, Cupid, Gig, Quest, Message, and Feedback entities. Repository/service layers may be introduced to separate business logic from persistence logic.  



### AI Service

- **Responsibilities**  
The AI service supports advanced features such as natural language chat responses, moderation of inappropriate content, and optional voice transcription. It can also rank or filter suggestions based on user context, providing a more personalized experience.  

- **Technologies/Versions**  
Integration with external large language models (OpenAI, Anthropic, etc.) powers text-based AI features. For speech-to-text, services like Whisper or Pyttsx3 equivalents can be used. 

**Implementation Reality:**
Integration with OpenAI API (version 2.6.1+) is configured for text-based AI features. Speech-to-text capabilities using websocket is implemented.

- **Internal Interfaces**  
Clients communicate with the AI service through REST or streaming endpoints such as `/ai/chat` and `/ai/transcribe`. A dedicated API wrapper ensures consistent request formatting and error handling.  

**Implementation Reality:**
AI functionality is integrated into existing API endpoints rather than separate services. The frontend includes audio capture capabilities with websocket, and the backend includes OpenAI client setup for processing chat requests when fully implemented.  



### Payments (Stripe / PayPal)

- **Responsibilities**  
This component manages the full lifecycle of user payments, including subscriptions, one-time transactions, and credits. It ensures that transactions are recorded securely, validates payment status' via webhook callbacks, and generates receipts or invoices for users.  

- **Technologies/Versions**  
Stripe Checkout and PayPal Smart Buttons are used for payment processing. Both provide PCI-compliant hosted flows to reduce security risk. 

**Implementation Reality:**
PayPal Smart Buttons (@paypal/paypal-js version 9.0.1) are implemented for payment processing, providing PCI-compliant hosted flows. 

- **Internal Interfaces**
Webhook processors validate payment events, a payment service module orchestrates subscriptions and credit logic, and a receipt generator prepares transactional records for users.  

**Implementation Reality:**
The `paypal_service.py` module handles PayPal OAuth token management and payout processing. PayPal payment events are processed through the existing gig workflow, with payout functionality implemented for Cupid earnings. Receipt generation and subscription logic are planned for future implementation.  



### Notifications (Email / SMS / Push)

- **Responsibilities**  
Notifications provide timely communication to users outside the app, such as verification emails, password resets, match alerts, or payment confirmations. Channels include email, SMS, and push notifications.

**Implementation Reality:**
Notifications provide timely communication to users outside the app, such as payment confirmations and gig confirmations. Channels include email and push notifications.  

- **Technologies/Versions**  
Twilio handles SMS and voice, while providers such as SendGrid or Firebase may handle email and push delivery. A message queue (e.g., Celery) ensures reliable, asynchronous delivery.  

**Implementation Reality:**
SendGrid (version 6.11.0+) is configured for email delivery. Twilio and sendgrid is used for this.

- **Internal Interfaces**  
Core modules include a `notification_queue` for queuing outbound messages, a template renderer for creating consistent messages, and delivery gateways for dispatching to providers. 

**Implementation Reality:**
In-app notifications are handled through the Vue frontend with polling mechanisms. The backend includes notification models and API endpoints. External notification providers will be integrated through dedicated service modules when implemented.  



### Auth / Identity

- **Responsibilities**  
This component handles all user identity management. It supports user registration, login, session or token issuance, password recovery, and optional two-factor authentication. It also enforces rules like age verification to ensure compliance with platform requirements.  

- **Technologies/Versions**  
Django’s authentication system is extended with JWT (e.g., SimpleJWT) for API token management. OAuth integrations (Google, Apple) may be added for social logins.  

- **Internal Interfaces**  
The system includes a token generator for access/refresh tokens, session middleware for web clients, and validation services for age-gating and security checks.  



### Admin / Manager Dashboard

- **Responsibilities**  
The dashboard provides administrators and managers with tools to oversee platform activity. Features include analytics views for monitoring engagement, moderation panels for handling reports or flagged content, and user management capabilities.  

- **Technologies/Versions**  
Django Admin provides an out-of-the-box management interface. Alternatively, a custom Vue-based admin panel can be built for a richer user experience.  

- **Internal Interfaces**  
Modules include metrics aggregation services for analytics, and privilege enforcement mechanisms to ensure only authorized managers can access sensitive data.  


**Backend Components UML** 

![Components Diagram](images/componentsDiagram.png)




## 5. External Interfaces 
### Third-Party APIs / Services

1. **AI Bot**  
    - **Description:** The AI logic is dependent on and provided by Prof. Falor. It powers the “intelligence” behind AI chat and listening features.  
    - **Used in:** All interactions involving a Cupid, including conversational chat, AI-assisted suggestions, and real-time responses.  
    - **Notes:** The AI bot acts as the core decision-making engine; API reliability and latency are critical for responsive interaction.

2. **Geolocation API**  
    - **Description:** Provides device location data, either via GPS, IP address, or browser geolocation.  
    - **Used in:** Matching users based on proximity and finding nearby Gigs or events.  
    - **Notes:** Requires explicit user permission; must handle location errors or denials gracefully.

3. **Pyttsx3**  
    - **Description:** Python text-to-speech library for converting text into spoken audio.  
    - **Used in:** Accessibility features (for visually impaired users) and optionally for AI voice output during Gigs.  
    - **Notes:** Runs locally and does not require internet access; can be used as a fallback if external TTS services fail.

4. **Twilio API**  
    - **Description:** Cloud communication platform providing SMS, email, and voice messaging services.  
    - **Used in:** Sending notifications, verification codes, and alerts to users.  
    - **Notes:** Includes retry and fallback mechanisms; provider quotas should be monitored to avoid delivery failures.

5. **Yelp Fusion API (via `yelpapi`)**  
    - **Description:** Access to business data, reviews, events, and ratings through the Yelp platform.  
    - **Used in:** Finding Gigs, events, and venues for users based on location and preferences.  
    - **Notes:** Must handle API rate limits and cache results to improve performance and reduce API calls.

6. **Azure REST API**  
    - **Description:** Cloud-based services for hosting, storage, and connecting multiple devices.  
    - **Used in:** Supporting backend infrastructure, real-time device communication, and scalable storage for media or data.  
    - **Notes:** Provides high availability and scalability; secure authentication and endpoint validation are required.


## 6. User Interface Design

### UI/UX Principles

- Cupid codes redesign aims to make users' experience frustration-free by simplifying the overall design.
- Part of the redesign includes making the UI a mobile-first responsive design.                              
- Navigation will adhere to the standard of 2 clicks to get anywhere from the home page.   
- Cupid code aims to be accessible to all, which is why the color palettes were selected with color blindness in mind.

### Rebranding and Color Schemes

As part of the Rebranding for Cupid Code, our team has decided to lean into who our users are and focus the color scheme and logos around them.
Our main users, the Daters, are comprised of tech enthusiasts; for this reason, we have decided to give the app a more techy vibe and style the app around the terminal. 

- The rebranding will feature a new logo designed to resemble intricate code elements.
- Below is an example of what the new logo could look like.

![Logo](images/Logodesign.jpg)

- Buttons that have graphics will also follow the new rebranding and look like code.
- The color scheme we have selected is based on the look of a terminal.
  - Dark background
  - light green words
  - minimal other colors
- The colors we have selected in hex are (from right to left)
  - #FB3640
  - #1F487E
  - #00CCFF
  - #09A129   
  - #000000

![color scheme](images/Default.png)

### Accessibility

- This color scheme aligns with our tech-driven vibe, ensuring the users feel right at home.
- Accessibility is essential to our team, so we have compared our color scheme to the following color blindness types, and we have included an image of that comparison for each.

**Protanopia**

![Protanopia](images/Protanopia.png)

**Deuteranopia** 

![Deuteranopia](images/Deuteranopia.png)

**Tritanopia**

![Tritanopia](images/Tritanopia.png)

**Achromatopsia**

![Achromatopsia](images/Achromatopsia.png)

**Protanomaly**

![Protanomaly](images/Protanomaly.png)

**Deuteranomaly** 

![Deuteranomaly](images/Deuteranomaly.png)

**Tritanomaly**

![Tritanomaly](images/Tritanomaly.png)

**Achromatomaly**

![Achromatomaly](images/Achromatomaly.png)

- Most Color Blindnesses are compatible with our color scheme.
- To ensure all can see and use our app efficiently, we will be adding an Accessibility mode.
- The Accessibility mode will make the following changes.
  - The black background (#000000) will change to a white background (#FFFFFF)
  - The Green Text (#09A129) will be changed to Black (#000000)
- Accessibility mode will be easily accessible from the home screen.
- Below is the color Palette for the accessibility mode.
  
![Accessible.png](images/Accessible.png)

### Navigation Flow

As stated before, we aim to make the user's experience as simple as possible; therefore, we strive to follow the following navigation plan.
Our home page is designed after the layout of the Canvas Mobile app.

- All pages are accessible with just two clicks from the home page.
- Pages:
  
1. **Sign up page**

  - This page will be simple in design
  - A new user will use a toggle to determine whether they are signing up as a cupid or a Dater
  - If they are signing up as a cupid then they will have a  smaller sign up page as not as much information is needed from them
  - If they are signing up as a Dater then a long sign up page will be present as more details information is needed
  - Examples of Dater sign up info 
    - Nerd type 
    - Relationship goals 
    - Intrests 
    - Past dating history 
    - Dating strengths 
  - Both sign up pages will have a create account page
  
2. **Login page**
    
  - Simple normal looking login page
  - Will be the same page for all users (Daters, Cupids, Managers)
  - Button to sign in with at bottom

**Dater**
  
1. **Home Page**

  - Top nav bar (This is on Every page)
    - Logo center 
    - Hamburger button
      - Accessible mode toggle 
      - Link to profile page
      - Link to payment page
      - Logout link
  - Main content card style 
    - Card to link to AI page 
    - Card to link to Plan a Date/ create a Gig page 
    - Card to link to Rate Cupids/Order Status page 
    - Card to link to Calendar 
    - Upcoming Dates Preview
      - 1-3 cards showing upcoming Dates/events 
    - On smaller screen sizes there will be a bottom nav bar with buttons to take you to the different pages
      - On larger screens this nav bar will be at the top underneath the logo
      - Bottom nav bar (This is on every page)
        - link to Home page (disabled when on home page) 
        - Link to AI page 
        - Link to Payment page 
        - Link to Profile page 
        - Link to Notifications Page 

2. **AI Page**

  - Top nav bar (discussed previously)
  - AI chat tab  
    - Chat history ( only available for current chat)
    - User will be able to ask AI questions and recieve responses in real time
    - AI voice button ( changes UI to AI listening tab) 
    - AI listening tab
    - User will be able to start and stop AI recording 
    - user should be able to see an AI response after stoping the recording
    - AI chat button ( changes UI to AI chat tab)
  - Bottom nav bar (discussed previously)  
  
3. **Plan a Date/create Gig page**
    
  - Top nav bar 
  - User will be able to manually plan a Date/ create a Gig
  - Will need to input the What, When, Where, How($$), to create a valid Date/Gig
  - Button to add Gig/create Date 
  - Bottom nav bar 
  
4. **Rate Cupid/ Order Status page**
    
  - Top nav bar  
  - Unclaimed section 
    - Cards for all unclaimed Gigs 
  - Claimed section 
    - Cards for all claimed Gigs 
  - Completed Gigs section 
    - Cards for all completed Gigs 
      - Completed Gigs cards will have a button to rate cupid 
  - Rate cupid popup 
    - Will have a way to describe interaction with cupid 
    - Will have a way to rate the cupid using hearts 
    - Send button 
    - Cancel button 
    - Bottom nav bar
  
5. **Calender page**
 
  - Top nav bar 
  - Upcoming Dates section
    - Cards of upcoming Dates ordered from closest to farthest
      - Date details will include  
        - When
        - Where 
        - What 
        - Budget 
  - Past Dates section 
    - Cards of past Dates ordered from closest to farthest
    - All card details are the same as the upcoming Dates cards
  - Bottom nav bar
  
6. **Payment page**
 
  - Top nav bar 
  - Current account balance 
  - User will be able to select from saved cards 
  - User will be able to input amount they wish to add to account 
  - Deposit button
  - Add card section
  - User will be able to add and save a new card to their account
    - Save button 
  - Bottom nav bar 
  
7. **Profile Page**
  - Top nav bar 
  - User's information will be split up into sections which can be edited
  - Section topics will include the following
    - Personal Information section  
    - User information section 
    - Details about you section
  - Save button
  - Update pasword section 
    - Dater will need to enter old password once, and new password twice.
    - Update password button
  - Bottom nav bar 
  
8. **Notifications page**

  - Top nav bar 
  - Unopened notifications section
  - A user will see there unread notifications at the top in order from newest to oldest
  - Opened notifications
  - A user will see a list of opened notifications in order from newest to oldest

**Cupid**
 
1. **Home page**

  - Because a cupid has less needs, we are able to give them multiple ways to get anywhere they need from the home page
  - Top nav bar 
    - Hamburger side bar 
      - Link to profile page 
      - Link to find Gigs page 
      - Link to completed Gigs page 
      - Link to feeback page 
      - Logout button
  - Main section will have cards that link to all of the same pages
  - Availble Gigs section
    - Here users should be able to see 2-3 availble Gigs in card form to make accepting Gigs faster and easier
  - On smaller screen sizes there will be a bottom nav bar with buttons to take you to the different pages
  - This nav bar will appear on every page
    - On larger screens this nav bar will be at the top underneath the logo
    - Nav bar buttons will link to the following pages
      - Home (if on home disabled) 
      - Find Gigs page 
      - Completed Gigs page 
      - Feedback page 
      - Profile page
      - Notification page 
  
2. **Find Gigs Page**
    
  - Top nav bar
  - Active Gig section 
    - Here a cupid wil be able to see the Gigs they have accepted 
    - Active Gigs should appear in card format with relevant information
    - Each active Gig should have a completed button and a reject button
  - Available Gigs section
    - Here a cupid will be able to see the Gigs they can accept
    - Each available Gig will be shown in card fomat with relevant information
    - Accept buttons should be on each card 
  - Bottom nav bar
  
3. **Completed Gigs page**
    
  - This page allows the cupid to reflect on their completed Gigs
  - All completed Gigs will be in card form with relevant information to the Gig
  - Each card will have a Rate Dater button which create pop up to rate Dater
  - Rate Dater pop up 
    - A cupid will be able to describe interaction with Dater
    - There will be a rating system like 1-5 stars 
    - send and cancel buttons 
  - Bottom nav bar
  
4. **Feedback page**
  
  - Top nav bar 
  - This page will have an overall star ratings at the top
  - all feedback/ ratings from Daters will be shown in card format
  - Each feedback card will show relevant information
  - Bottom nav bar 
  
5. **Profile Page**
    
  - Top nav bar 
  - Profile picture 
  - Cupids will be able to find their account balance, and how many successful Gigs vs the amount of Gigs they have accepted
  - Cupids personal information will be able to be edited 
  - Save button 
  - Bottom Nav bar 
  
6. **Notifications page**
    
  - Top nav bar
  - Unopened notifications section
  - A user will see there unread notifications at the top in order from newest to oldest
  - Opened notifications
  - A user will see a list of opened notifications in order from newest to oldest

**Manager**
  
1. **Home page**

  - Banner at top showing logo and Logout button 
  - 2 cards that link to both Cupids info page, and Daters info page
  - Will have graph to show revenue over time
  - Will have a general stats section which will hold information like: 
    - Total Dater 
    - Total cupids 
    - Active cupids 
    - Active Daters 
  - Gigs stats section will hold information like: 
    - Total Gigs 
    - Gigs per day 
    - Gigs completed 
    - Gigs dropped 
  - Will be a convert to PDF button to take stats and graph and produce a downloadable PDF of that information
  - On smaller screen sizes there will be a bottom nav bar with buttons to take you to the different pages
  - This nav bar will appear on every page
    - On larger screens this nav bar will be at the top underneath the logo
    - Nav bar buttons will link to the following pages
      - Home ( will be disabled when on home page) 
      - Cupids info 
      - Daters info 
  
2. **Cupids info page**

  - Manager will be able to see all cupids in card form 
  - Each cupid card will have relevant information like: 
    - Rating 
    - Name 
    - Completed Gigs 
    - A button to suspend the cupid 
  - Bottom nav bar 
  
3. **Daters info page**

  - Manager will be able to see all Daters in card form 
  - Each Dater card will have relevant information like:   
    - Rating 
    - Name 
    - A button to suspend the Dater
  - Bottom nav bar

### UI Diagrams

**Cupid Sign Up**

![sign up Cupid](images/createCupid.jpg)

**Dater Sign Up** 

![sign up Dater](images/createDater.jpg)

**Implementation Reality (Sign Up Pages):** The sign-up process was simplified based on customer feedback. Instead of collecting extensive profile information during registration, both Cupid and Dater sign-up flows now only collect essential credentials (first name, last name, username, email, password, and PayPal email for Cupids). Profile pictures can be uploaded but are optional. The system sends a notification after registration prompting users to complete their full profile later. This staged onboarding reduces initial friction and improves conversion rates. Field-level validation was added with real-time error messages displayed beneath each input field.

**Login Page** 

![Login](images/login.jpg)

**Implementation Reality (Login):** The login page was implemented without tabbed navigation. Instead of switching between "Login," "Create Account," and "Welcome" tabs, the page now uses a simple router-link to the SignUp page. Password visibility toggle was not implemented. Role-based redirection works as planned but uses localStorage for session management instead of HTTP-only cookies. Suspended users are redirected to a dedicated `/suspended` route rather than showing an inline message.

**Dater Home Page**

![Dater Home](images/daterHome.jpg)

**Implementation Reality (Dater Home):** The Dater Home page (`DaterHome.vue`) was simplified to 3 widget tiles instead of 4: AI Chat, My Gigs, and Create Gig. The Calendar and Feedback widgets were removed from the home page. No "Upcoming Dates Preview" section exists. Users must navigate to specific pages via the hamburger menu for calendar and feedback features. The page uses the same responsive tile layout as CupidHome (2 columns mobile, 4 columns desktop). Navigation uses Material Symbols icons with click handlers.

**AI Chat Tab**

![AI chat](images/AIchat.jpg)

**AI Voice Tab**

![AI Voice](images/AIListen.jpg)

**Implementation Reality (AI Pages):** The AI page (`AiChat.vue`) combines chat and voice input in a single interface. The microphone button toggles recording (uses Web Speech API with 30-second auto-stop timeout). During voice recording, OpenAI keyword detection runs with debouncing (100ms) to identify sellable products. When a product is detected, an AI gig proposal modal appears with Google Places data (name, rating, photo, location). The modal allows budget editing before PayPal payment. A "clear chat" button (icon-only on mobile) resets the display without deleting history. Chat messages display in alternating bubbles with user/AI icons. Voice input updates the text field in real-time. Fixed header bar positioned below banner/navbar with green separator line. Empty state shows robot icon with welcome message.

**Plan Date Page**

![plan date](images/planDate.jpg)

**Implementation Reality (Create Gig):** The Create Gig page (`CreateGig.vue`) includes separate address objects for pickup and dropoff locations with detailed fields (street, apt, city, state, zip). A "same as pickup" checkbox copies the pickup address to dropoff using spread operator. PayPal payment integration is directly on this page - users must complete payment (budget + 10% fee) before the gig is created. The PayPal SDK is loaded dynamically from `/api/paypal/config/`. Payment confirmation triggers gig creation via `/api/gig/create/` with the PayPal order ID. Budget field has a preview showing total cost including 10% fee. Location strings are computed from address objects using filter/join.

**Rate Cupid/ Order Progress Page** 

![rate cupid](images/rateCupid.jpg)

**Implementation Reality (My Gigs):** The page (`DaterGigs.vue`) organizes gigs into three sections (Unclaimed, Claimed, Completed) as designed. Gigs are filtered by status (0=unclaimed, 1=claimed, 2=complete) from `/api/dater/gigs/${user_id}`. The rating modal uses a heart-based system (5 hearts) instead of stars. Clicking the same heart resets the rating to 0. Gigs can be canceled from any status or marked complete from claimed status. The page uses a responsive grid layout (1-2 columns mobile depending on screen size, 3 tablet, 4-5 desktop). Each gig displays via `GigData.vue` showing cupid name (if assigned), items requested, budget, and pickup location. Empty messages display for each section when no gigs exist.

**Calendar Page** 

![calendar](images/calendar.jpg)

**Implementation Reality (Calendar):** The calendar page (`Calendar.vue`) does not filter dates into "Upcoming" and "Past" sections - all dates display in a single dynamically generated list. The add date form includes date/time input, address object (street, apt, city, state, zip), description, and budget fields. Dates are created using direct DOM manipulation (`document.createElement()`, `setAttribute()`, `innerHTML`) rather than Vue reactivity. The "Change Status" button uses inline `onclick` attributes instead of Vue event handlers. No visual distinction is made between future and past dates. Location strings are computed from address objects. Fixed header shows "Calendar" title.

**Payment Page**

![payment](images/Payment.jpg)

**Implementation Reality (Payments):** The standalone Payment page does not exist in the codebase. Payment functionality was integrated entirely into `CreateGig.vue`, where users complete PayPal payment as part of gig creation. There is no account balance tracking, saved card management, or deposit functionality in the frontend. Each gig requires immediate PayPal payment before submission. The 10% service fee is calculated at checkout (budget * 1.10). PayPal configuration is fetched from `/api/paypal/config/` endpoint.

**Dater Profile Page** 

![Dater profile](images/daterProfile.jpg)

**Implementation Reality (Dater Profile):** The profile page (`DaterProfile.vue`) is organized into 4 bordered "form boxes": Personal Information (first name, last name, phone, address, AI assistance level dropdown), User Information (username, email, profile picture upload), Details About You (physical description, nerd type, interests, relationship goals, past dating history, strengths, weaknesses), and Update Password. Password update form exists but the `updatePassword()` method only validates matching passwords without backend integration. The AI assistance level uses a dropdown with 4 hardcoded options. Profile updates POST to `/api/dater/profile/` and redirect after save. The page uses a 2-column CSS grid layout (1 column on mobile) with full-width class for spanning fields. Profile picture preview uses a file input with `previewFile()` handler.

**Dater & Cupid Notifications Page**

![notifications](images/Notification.jpg)

**Implementation Reality (Notifications):** The Notifications page was not implemented as a standalone route or component. Instead, notifications use a **long-polling system** integrated into `App.vue`. The app polls `/api/notifications/${user_id}/?last_check=${timestamp}&timeout=30` every 30 seconds when a user is logged in. When notifications are received, they display in a centered popup modal (using `Popup.vue`) that auto-dismisses after 5 seconds or can be manually closed. The popup shows different Material Symbols icons based on notification type: `star` for feedback, `handshake` for gig_claimed, `check_circle` for gig_completed, `cancel` for gig_dropped, and `notifications` for generic messages. No dedicated Notifications page exists - there is no notification history view, no "Unopened" vs "Opened" sections, no notification cards list, and no deep linking from notifications to related pages. NavBar and CupidNavBar components do not include notification navigation buttons. The notification system only works while the user is actively using the app (stops on beforeunload event).

**Cupid Home Page** 

Note: Although all of the Cupid diagrams do not show the notification button on the bottom nav bar, it will be there.

![Cupid home](images/cupidHome.jpg)

**Implementation Reality (Cupid Home):** The Cupid Home page displays 3 widget tiles (Profile, Active Gigs, Past Gigs). An "Available Gigs" section shows gigs filtered by the cupid's range setting using location-based filtering with Google Maps Distance Matrix API. Location status indicators show whether gigs are being filtered and if location services are available. The page loads Google Maps API dynamically from the backend and uses haversine distance calculations as a fallback. Gig cards include a "Map" button to view routes. Error handling displays all gigs when location services fail.

**Find Gigs Page** 

![find Gigs](images/findGigs.jpg)

**Implementation Reality (Active Gigs):** This page was not implemented as a separate component. The functionality is integrated into `CupidHome.vue`, where available gigs are displayed with location filtering. Cupids can claim gigs directly from the home page. There is no dedicated "Find Gigs" page - the GigDetails.vue file exists but is incomplete with only skeleton code.

**Completed Gigs Page** 

![completed Gigs](images/completedGigs.jpg)

**Implementation Reality (Completed Gigs):** The page (`GigComplete.vue`) uses a heart rating system (5 hearts) instead of stars. Clicking the same heart twice resets the rating to 0. No visual confirmation is shown after rating submission - the rating modal simply closes. The page uses a responsive grid layout (2 columns mobile, 3-4 tablet, 4-5 desktop). Each gig displays via the reusable `GigData.vue` component showing cupid ID, items requested, budget, and pickup location. Rating data posts to `/api/dater/rate/` with gig_id, dater_id, message, and rating fields.

**Feedback Page** 

![feedback](images/feedback.jpg)

**Implementation Reality (Feedback):** The feedback page (`CupidFeedback.vue`) displays individual ratings in a grid layout with square cards (aspect-ratio 1/1). Each card shows hearts (read-only with pointer-events disabled), rating text (e.g., "4/5 Hearts"), and the feedback message in a bordered container. No overall average rating is calculated or displayed. The grid uses auto-fill with minmax(300px, 1fr) for responsive behavior. Empty state shows a feedback icon with a friendly message. Fixed header bar shows "Feedback" title.

**Cupid Profile Page**

![Cupid profile](images/cupidProfile.jpg)

**Implementation Reality (Cupid Profile):** The profile page (`CupidDetails.vue`) displays account balance and gig statistics (successful vs total including failed) in a header card with accent-colored separator. Form fields include first name, last name, phone, range, and PayPal email only. No profile picture upload functionality exists. Password update section is not implemented. The "Update Profile" button submits all changes with a single POST to `/api/cupid/profile/` and redirects to the same page. Gig statistics are fetched on mount and displayed as read-only text showing "X gigs successful of Y".

**Manager Home Page** 

![Manager home](images/managerHome.jpg)

**Implementation Reality (Manager Home):** The manager dashboard (`ManagerHome.vue`) makes multiple API calls on mount to fetch statistics: `/api/manager/dater_count/`, `/api/manager/cupid_count/`, `/api/manager/active_cupids/`, `/api/manager/active_daters/`, `/api/manager/gig_rate/`, `/api/manager/gig_count/`, `/api/manager/gig_complete_rate/`, `/api/manager/gig_drop_rate/`. The revenue graph was replaced with a "Recent Activity (Last 24 Hours)" bar chart built using inline SVG. Chart shows Created Today, Completed Today, and Dropped Today calculated from 24-hour rates. Chart data uses computed properties for Y-axis scaling with automatic min/max calculation. Stats are displayed in colored widgets (users=secondary, active=light-blue, gigs=primary, completed=green, dropped=red). PDF export button exists but jsPDF functionality is incomplete for SVG content. Fixed header bar shows "Manager Dashboard" title with stats displayed below.

**Cupid Info Page** 

![Cupid info](images/cupidInfo.jpg)

**Implementation Reality (Manager Cupid Info):** The page (`Cupid.vue`) fetches data from `/api/manager/cupids/` and displays Cupids in a responsive grid (auto-fill minmax 350px). Each card shows name, ID, email, rating, location, and completed gigs (gigs_failed not displayed). The Suspend button toggles between "Suspend" and "Unsuspend" states, posting to `/api/manager/suspend/` and `/api/manager/unsuspend/` with user_id and role="Cupid". Button text and header class are updated via direct DOM manipulation (`setAttribute`, `innerText`) rather than Vue reactivity. Empty state shows person icon with message. Fixed header displays "Manage Cupids" title with total count badge. Cupid count is calculated using `Object.keys(res).length` to handle object responses.

**Dater Info Page**

![Dater info](images/daterInfo.jpg)

**Implementation Reality (Manager Dater Info):** The page (`Daters.vue`) mirrors Cupid Info structure but fetches from `/api/manager/daters/`. Displayed data includes name, ID, email, rating (as hearts), and location only - no gig statistics are shown. Uses the same grid layout (auto-fill minmax 350px) and suspend logic posting to `/api/manager/suspend/` and `/api/manager/unsuspend/` with role="Dater". Empty state uses favorite (heart) icon instead of person icon. Fixed header shows "Manage Daters" title with total count badge. Same DOM manipulation approach for suspend button state changes.

**Implementation Reality (Suspended Page):** A dedicated Suspended page (`Suspended.vue`) exists for users whose accounts are suspended. The page displays a logo image, suspension message, support email link (support@cupidcode.com), and a "Go back to Home Page" router-link. The login flow (`Login.vue`) checks `results.is_suspended` and redirects to `/suspended` route instead of the user's role-based home page. This prevents suspended users from accessing their accounts.

**Implementation Reality (Common Components):** Several reusable components exist across the app: `Heart.vue` (SVG heart icon with data-active prop for filled/empty states, used in rating systems with hover effects that scale to 1.1 and fill with accent color), `Popup.vue` (centered modal positioned at 30% from top with scale transition animation from 0 to 1, controlled by data-active attribute, uses cubic-bezier easing, secondary background with light-blue border and 12px border-radius), `GigData.vue` (displays gig information with conditional rendering for cupid/dater context - shows cupid name in Dater view or "Dater: {name}" in Cupid view, includes items requested, budget formatted with $, pickup location, and datetime formatted via `formatDateTime()` helper method), `GigMap.vue` (Google Maps integration component with pickup/dropoff markers using PinElement with custom colors and emoji glyphs, DirectionsRenderer for route visualization, geocoding support for address strings, location status indicators, route info display showing duration/distance, error handling with loading/error overlay states, responsive legend and info boxes positioned absolute), `AIGig.vue` (modal for AI-proposed gigs at z-index 1500 with editable budget field, preview total cost computation showing budget + 10% fee, PayPal Buttons integration via PayPal SDK, place information from Google Places API including photo/rating/name, map viewing option that opens GigMap component, accept/decline/map action buttons). NavBar components (Banner, CupidBanner, ManagerBanner, NavBar, CupidNavBar, ManagerNavBar) provide consistent navigation with fixed positioning (Banner at top 60px, NavBar at bottom mobile or top 62px desktop), hamburger menus that open drawer overlays with navigation links and accessibility toggles, logout functionality that calls `/logout/` endpoint and clears localStorage session, and role-specific routes with Material Symbols icons.

**Implementation Reality (Feedback Pages):** Both Cupid and Dater have feedback pages (`CupidFeedback.vue` and `DaterFeedback.vue`) with identical layouts. They fetch ratings from `/api/cupid/ratings/${user_id}` and `/api/dater/ratings/${user_id}` respectively. Feedback displays in a grid of square cards (aspect-ratio 1/1, minmax 300px) showing hearts (read-only), rating text ("X/5 Hearts"), and message. No average rating calculation exists. Empty states show feedback/robot icons with friendly messages. Fixed header bars show "Feedback" title.

## 7. Input and Output
Although most of this was mentioned previously, we have condensed all the the inputs and outputs into single lists.

### Inputs

- User Profile Information 
  - Name 
  - Email 
  - Password 
  - Profile Picture (optional)
  - Phone Number
  - Address (street, apt, city, state, zip)
  - PayPal Email (Cupid only)
  - Preferences 
    - Budget
    - Range (Cupid only)
    - AI Assistance Level (Dater only)
    - Physical Description (Dater only)
    - Nerd Type (Dater only)
    - Interests (Dater only)
    - Relationship Goals (Dater only)
    - Dating History (Dater only)
    - Strengths/Weaknesses (Dater only)
- Authentication 
  - Email (not username)
  - Password 
- Gig Creation
  - Items Requested
  - Budget
  - Pickup Address (street, apt, city, state, zip)
  - Dropoff Address (street, apt, city, state, zip)
  - "Same as Pickup" checkbox
- AI Interactions 
  - Text chat prompts
  - Voice input (via Web Speech API)
  - Questions 
  - Commands 
- Calendar Date Creation
  - Date/Time
  - Address (street, apt, city, state, zip)
  - Description
  - Budget
- Payment Details
  - PayPal payment via SDK (not card details)
  - Budget amount + 10% fee
- Ratings
  - Heart-based rating (1-5 hearts, resettable to 0)
  - Text message/feedback
  - Gig ID and User ID
- Navigation Actions 
  - Button clicks
  - Tile/card taps
  - Hamburger menu selections
  - Router navigation
- Location Data
  - Geolocation coordinates (lat/lng)
  - Address strings for geocoding
  - Range filtering preferences

### Outputs 
 
- AI Responses
  - Text-based chat replies
  - Voice transcription display
  - AI gig proposals with Google Places data
  - Product keyword detection
- Notifications
  - Long-polling popup notifications (not push notifications)
  - Email notifications (server-side)
  - Notification icons based on type (feedback, gig status)
  - 5-second auto-dismiss popups
- Gig Management
  - Gig creation confirmations
  - Gig status updates (unclaimed/claimed/completed)
  - Location-filtered gig lists
  - Map visualizations with routes
- Date Plans
  - Dynamically generated date cards
  - DOM-manipulated calendar entries
- Calendar Views 
  - Single unified date list (not separated by upcoming/past)
  - Date details with status
- Payment Confirmations
  - PayPal order completion
  - Total cost preview (budget + 10%)
  - Gig creation after payment
- Profile Updates 
  - Profile save confirmations
  - Router redirects after updates
- Rating Displays
  - Heart-based rating visualizations
  - Feedback cards in grid layouts
  - Rating text (e.g., "4/5 Hearts")
- Map Outputs
  - Google Maps with pickup/dropoff markers
  - Route directions and visualizations
  - Distance and duration calculations
  - Location status indicators
- Manager Statistics
  - User counts (total/active Daters and Cupids)
  - Gig metrics (created/completed/dropped)
  - Recent activity charts (24-hour data)
  - SVG-based data visualizations
- Theme Changes
  - Light/dark mode toggles
  - Accessibility mode updates
  - CSS variable updates
- Session Management
  - Role-based route redirects
  - localStorage session data
  - Logout confirmations

### Expected Volume
To anticipate load and scalability needs, we project the following average volumes at launch:

- Daily Active Users: 100, scaling to 1,000 in later phases. 
- Notifications: 1-3 per user per day (gig updates, date reminders, feedback notifications)
- Long-polling requests: Continuous 30-second intervals while app is active
- AI Requests: 1-5 per user per session (text chat, voice queries, keyword detection)
- Gig Operations: 2-5 gig actions per active Cupid per day (claim/complete/drop)
- Payment Transactions: 1 PayPal transaction per gig creation
- Location API Calls: 1-2 per Cupid session for gig filtering
- Map Renders: 1-3 per gig interaction (view routes, check distances)
- Calendar Events: 2-3 new or updated events per Dater per month
- Profile Updates: 1-2 per user per week
- Rating Submissions: 1 per completed gig (both Cupid and Dater)

## 8. Security
### Overview — Defense in Depth
Cupid Code adopts a **defense-in-depth** approach: multiple independent controls are applied across the stack (client, server, data, and infrastructure).  Security is treated as a property of the entire system (architecture, code, build pipeline, and operations) rather than a single checkbox.  Controls are layered so that failure of one layer does not immediately expose sensitive data or critical functions.

---

### Threat Model — Summary & Key Mitigations
This section summarizes the highest-priority threats for Cupid Code and concrete mitigations.  The focus reflects your app’s features (real-time AI listening, payments, gig-worker access, shared couple data).

#### High-level threats
- **Unauthorized access / authN / authZ bypass**  
  *Mitigations:* strong password hashing (Argon2 preferred; PBKDF2 as fallback), email/phone verification, MFA for sensitive roles, short-lived access tokens + refresh tokens, OAuth2/OpenID Connect for external SSO, RBAC with least-privilege enforcement, require step-up auth for destructive operations (refunds, bans, data exports). Log and alert suspicious login patterns (IP/geolocation anomalies, impossible travel).

- **Injection (SQL, command, template)**  
  *Mitigations:* use Django ORM and parameterized queries only; avoid raw SQL. Validate and sanitize all inputs server-side. Static analysis and dependency scanning to catch vulnerable libraries. Apply a deny-by-default input validation policy for endpoints that accept free text.

- **Cross-Site Scripting (XSS)**  
  *Mitigations:* rely on Vue template auto-escaping; enforce CSP headers, sanitize any user HTML before rendering (if rich text is allowed), use HttpOnly cookies for session tokens when appropriate, and encode untrusted data placed into attributes or script contexts.

- **Cross-Site Request Forgery (CSRF)**  
  *Mitigations:* enable Django CSRF middleware for all form/API interactions that use cookies; require CSRF tokens on state-changing endpoints. For token-based API auth (Bearer/JWT), prefer header-based auth instead of cookies to avoid CSRF vectors.

- **Secret leakage (keys, tokens)**  
  *Mitigations:* never commit secrets to source control. Store secrets in Azure Key Vault (or equivalent KMS) and access them via managed identities. Enforce automated secret scanning for PRs and CI. Apply least-privilege to service accounts and rotate keys regularly.

- **Sensitive data exposure (PII, addresses, payment info)**  
  *Mitigations:* do not store raw payment card data — use Stripe/PayPal tokenization; encrypt PII at rest (field-level/envelope encryption for addresses); minimize retention; anonymize or redact logs; implement strict access controls and audit trails for PII access.

- **Denial of Service (DoS)**  
  *Mitigations:* rate limiting at API gateway, use Azure DDoS protection, autoscaling rules for legitimate traffic spikes, and circuit breakers for heavy third-party calls (AI, payment providers).

- **Privilege escalation / insider misuse**  
  *Mitigations:* RBAC, least privilege, separation of duties, require 2FA for admin actions, restrict DB and Key Vault access to ephemeral credentials and approved service principals, and log all privileged actions for review.

---

### Layered Controls (by layer)
#### Frontend (Vue)
- Enforce HTTPS everywhere (HSTS).  
- CSP headers; subresource integrity for critical third-party scripts (Not Implemented).  
- Input validation on UI (but do not rely on it — always validate server side).  
- Use secure storage patterns: avoid persistent storage of sensitive tokens in localStorage; prefer short-lived tokens in memory, or HttpOnly cookies with proper SameSite settings for session cookies (Not Implemented).  
- Obfuscate (never "securely hide") sensitive UI elements for couples (e.g., “surprise” flags) until consent reveals them.

#### Backend (Django)
- Use Django’s security middleware: CSRF, X-Frame-Options, XSS protections.  
- Centralized auth using Django + OAuth2/OIDC for SSO options (Google, GitHub) with verified email (Not Implemented).  
- Granular RBAC enforcement at both view and object level (row-level checks where necessary) (Not Implemented).  
- Use parameterized queries exclusively; restrict any raw SQL to reviewed, tested code.  
- All background workers run with limited permissions; service accounts scoped to required resources.

#### Data Layer (Postgres, blob storage)
- Encryption at rest (DB-managed or Azure-managed AES-256) (Not Implemented).  
- Encrypted backups and snapshots (Not Implemented).  
- Field-level encryption for PII such as addresses; use envelope encryption keys stored in Key Vault (Not Implemented).  
- Tokenize payment instruments: store only processor tokens (Stripe PaymentMethod IDs) and transaction metadata (Not Implemented).  

#### Infrastructure / Cloud
- Secrets in Azure Key Vault; access with managed identities and RBAC (Not Implemented).  
- TLS 1.3 across all endpoints; strict cipher suites (Not Implemented).  
- Azure-native logging and monitoring (integrate with SIEM / Azure Sentinel) (Not Implemented).  
- Network-level controls: private subnets for DB, limited inbound rules, and API gateway rate limiting (Not Implemented).  

---

### Data Protection: specifics & best practices
- **At-rest encryption:** enforce Azure-managed encryption (AES-256) for Postgres, Blob storage, and backups. Use database-level Transparent Data Encryption (TDE) where supported.  
- **In-transit encryption:** require TLS 1.2+ (prefer TLS 1.3) for all communications (client↔API, API↔DB, API↔third-party). Certificate management handled by Azure Certificates/Key Vault or Let’s Encrypt via automation.  
- **Secrets & Key Rotation:** store all secrets/keys in Azure Key Vault. Enforce automated rotation policies for keys and credentials (e.g., 90-day rotation or as required by policy). Use short-lived service tokens where possible. Monitor Key Vault access logs.  
- **Addresses & Calendar data:** treat addresses as sensitive PII. Use field-level encryption (envelope encryption) for these fields; decrypt only in server memory and only when needed by a business flow (e.g., displaying to the user or sharing with an assigned Cupid, with user consent). For couple-shared data, honor per-partner consent flags before decryption.  
- **Payment/Card handling:** do not store PANs or CVV. Use Stripe Elements / Payment Intents to collect card data directly and receive a token/PaymentMethod id that can be used server-side. Keep PCI scope minimal by delegating card capture and storage to the payment processor. Log only non-sensitive transaction metadata.  
- **Token scopes and lifetime:** use OAuth2 scopes for granular API tokens (e.g., `read:profile`, `write:gigs`, `admin:billing`). Keep access tokens short-lived (minutes to hours) and use refresh tokens with rotation and revocation. Implement token revocation lists and immediate session invalidation after password changes or account deletion.
 (Not Implemented for: At-rest encryption, Secrets & Key Rotation via Key Vault, Field-level encryption for addresses, Stripe tokenization, OAuth2 scopes/short-lived tokens.)

---

### Role-Based Access Control (RBAC) — model & enforcement
Define clear roles and least-privilege permissions. Enforce both coarse-grained (API-level) and fine-grained (resource/object-level) rules.

#### Roles & typical permissions
- **Dater (end-user)**  
  - Create/update own profile and preferences.  
  - Initiate payments (via Stripe/PayPal token flow), schedule dates, enable/disable in-date listening.  
  - View own transaction history, AI interaction logs (anonymized), and delete own account.

- **Cupid (gig worker)**  
  - View assigned gigs/orders and non-sensitive contextual info needed to fulfill tasks (approximate address, time window) — only after user's explicit consent where required.  
  - Update gig status, send messages to assigned dater, request reimbursements.  
  - No access to user's full financial history or private couple notes unless explicitly authorized.

- **Manager / Admin**  
  - System telemetry, safety/moderation tools (flagging, bans), dispute resolution (refunds), and compliance reporting.  
  - Sensitive actions (e.g., refunds, account takeovers, data exports) require two-person approval or step-up authentication.  
  - Admin accesses are logged, time-limited sessions with enforced MFA.

#### Enforcement patterns
- Use object-level permissions (Django Guardian-style or similar) for resources that must be shared selectively (couple timelines, surprise gifts).  
- All privileged endpoints require an `admin` scope and step-up MFA.  
- Periodic automated audits of role assignments; revoke stale privileges.  
- Implement consent flags for couples: features like “hide surprise gift” are enforced in the authorization layer — decryption and display logic check consent before revealing.
 (Not Implemented for: object-level permissions, admin scopes with step-up MFA, automated audits of role assignments, consent flags enforcement.)

---

### Compliance & Governance
- **Age gating:** require DOB at registration and validate via email/phone verification. Deny or lock accounts under 18. Keep dob validation logs for audit.  
- **Data subject rights:** support export (machine-readable format) and permanent deletion of user data. Provide an admin workflow to comply with verified deletion requests and a method to redact backups per policy.  
- **Audit logs:** immutable, tamper-evident logs of authentication events, role changes, payment events, admin actions, and data accesses. Centralize logs in a SIEM and retain according to regulatory requirements (e.g., 1 year for routine logs, longer for financial events). Log access must itself be audited.  
- **PII minimization:** collect only required attributes. Where possible, store derived or hashed values instead of raw PII (e.g., hashed addresses for deduplication). Anonymize AI logs used for model improvement; retain raw transcripts only when explicitly approved by the user.  
- **Payments / PCI:** remain out of PCI-scope by relying on Stripe/PayPal for card storage and processing. Ensure server interactions with payment APIs follow recommended best practices (server-side verification of webhooks, idempotency keys).  
- **Legal & privacy policy:** publish a clear privacy policy describing data use, retention, and sharing. Provide opt-outs for marketing and telemetry. Maintain a data processing addendum if working with processors in GDPR jurisdictions.  
- **Testing & audits:** plan regular security scans (SAST/DAST), quarterly dependency vulnerability scans, and at least annual penetration testing. Consider a bug-bounty or coordinated vulnerability disclosure program as the product grows.
 (Not Implemented for: age gating verification, data export/deletion tooling, immutable audit logs/SIEM integration, Stripe/PayPal PCI out-of-scope setup, formal privacy policy, SAST/DAST and vulnerability scanning.)

---

### Operational Security Practices & Incident Response
- **Secure SDLC:** require code reviews, SAST in CI, dependency vulnerability checks (dependabot/renovate), and secret scanning for pull requests.  
- **CI/CD:** separate pipelines and credentials for dev/staging/prod. Use ephemeral deploy tokens and require approvals for production deploys.  
- **Access management:** enforce MFA for all developer and admin accounts; use role-based access to Azure resources; periodic access reviews.  
- **Monitoring & alerting:** integrate application logs and Azure activity logs into a SIEM (Azure Sentinel recommended). Create runbooks for critical alerts.  
- **Incident response:** maintain an incident response playbook (containment, forensics, user notification timelines), contacts for legal/regulatory obligations, and pre-defined communication templates for breach notifications. Test the IR playbook with tabletop exercises.
 (Not Implemented for: SAST/secret scanning in CI, environment-separated pipelines with approvals, MFA for developers/admins, SIEM integration/runbooks, incident response playbook.)

## 9. Risks and Mitigation

### Explanation of Risk Mitigation Table
The table below summarizes the key risks identified for the AI-assisted dating help app, across critical categories such as Technology, Security, Data, and Schedule. Each risk is described with its causal factors, potential impact, and likelihood of occurrence. To support proactive management, specific preventative mitigations are outlined that aim to reduce the chance or severity of each risk. Contingency or fallback plans describe actions to be taken if a risk materializes despite these safeguards.

Triggers and early warning indicators provide measurable signals or thresholds that help detect when a risk is emerging or escalating, enabling rapid response. The residual risk denotes the remaining exposure after applying mitigations, while the status tracks the current risk handling state (e.g., Open, Monitoring).

This structured approach ensures clarity, accountability, and readiness to handle uncertainties, helping safeguard the project’s success and user trust in our app.

#### Risk Table Key
- **L (Low):** Rare/Minor (unlikely or easily handled)
- **M (Medium):** Possible/Moderate (would disrupt but manageable)
- **H (High):** Likely/Critical (seriously affects project or business)
- **Status:** Open = active/unresolved; Monitoring = being tracked; Closed = fully mitigated/resolved
- **Exposure:** Combines likelihood and impact for overall risk attention
- **Trigger/Indicator:** Metric or event that flags a risk may materialize


| ID  | Category         | Risk Statement                                                  | Likelihood | Impact | Exposure | Preventative Mitigation                | Contingency / Fallback             | Trigger/Indicator                   | Status    |
|-----|------------------|-----------------------------------------------------------------|------------|--------|----------|-----------------|----------------------------------------|-------------------------------------|-------------------------------------|
| R1  | Payments/Webhooks| Webhook failures/job overlaps → Revenue loss, user impact       | Medium     | High   | High      | Sandbox-first, idempotency keys        | Circuit breaker, manual audit, retry| Failure rate >2%/day                | Monitoring |
| R2  | AI Latency/Cost  | AI slow/costly → Bad experience, unscalable costs               | Medium     | Medium | Medium   | Observability, rate limiting           | Disable costly features, fallback   | Latency p95 >1.2s for 3 days         | Monitoring |
| R3  | Notification     | Non-delivery → Missed connections, retention drop               | Low        | High   | Medium   | Retry logic, multiple providers        | Alert users, manual notification    | Notification failures >1%/day        | Monitoring |
| R4  | Auth/SSO         | SSO/auth errors → Users locked out, increased support            | Low        | High   | Low      | Feature flags, error logging           | Switch to local login, escalate     | Auth error spikes >100/hr            | Monitoring |
| R5  | Data Migration   | Migration loss → Data integrity compromised, app downtime        | Low        | High   | Medium         | Sandbox/backup, rollback plan          | Restore backup, freeze changes      | Audit fails, missing records         | Monitoring |
| R6  | Schedule         | ML/data delays → Missed launch/revenue                          | Medium     | Medium | Medium   |  Milestone review, cadence checks       | Shift resources, move deadlines     | Milestone slip, unresolved blockers  | Monitoring |
| R7  | Security  | Bank info unencrypted → Data breach → Legal, financial, and reputation damage | Medium        | High      | High        | Implement AES-256 encryption, limit access, audit regularly | Immediate full encryption, user & regulator notification | Audit reveals unencrypted bank info, or breach occurs | Open     |

#### Implementation Reality:
**Risk monitoring active.** R1 (PayPal webhooks) mitigated - integration tested and functional. R2 (AI latency) partially addressed through location filtering optimization. R3 (notifications) deferred - email implemented but SMS not done. R4 (auth) stable - local login working. R5 (data migration) not applicable yet. R6 (schedule) on track. R7 (security) requires attention - PayPal integration secure but general encryption audit needed.

## 10. Data Design
### 10.1 Scope & Goals
Current schema (SQLite) implements merged role+profile patterns (Dater, Cupid) and an early Gig workflow. Several security‑sensitive financial storage models (PaymentCard, BankAccount) exist that must be deprecated before production. Goal: Stabilize current entities, schedule refactors (AI session separation, payment tokenization, assignment abstraction), and remove unsafe PCI data.

### 10.2 Entity Inventory: Implemented vs Planned
| Entity (Code Name) | Implemented? | Purpose (Current) | Planned Change / Future Name |
|--------------------|-------------|-------------------|------------------------------|
| User               | Yes         | Auth + role + phone_number | Add UUID PK (optional), audit fields |
| Dater (OneToOne User) | Yes      | Extended Dater attributes & metrics | Rename to DaterProfile; trim large free‑text fields; encrypt selected PII |
| Cupid (OneToOne User) | Yes      | Cupid state & performance stats | Rename to CupidProfile; add availability & payout token (no raw banking) |
| Gig                | Yes         | Match Dater to Cupid + status | Extract GigAssignment (separate Cupid link + timestamps) |
| Quest              | Yes         | Requested items / context for a Gig | Fold into Gig (JSON) or keep normalized; evaluate |
| Message            | Yes         | Mixed user + AI chat entries (from_ai flag) | Split into AISession + AIMessage (session metadata, tokens) |
| Date               | Yes         | Scheduled date event (planning) | Keep; may relate to future couple/shared features |
| Feedback           | Yes         | Star rating + message for a Gig (owner→target) | Add XOR validation (only one target type later) |
| PaymentCard        | Yes (Unsafe) | Stores raw card PAN + CVV (PCI scope) | REMOVE: Replace with PayPal SDK |
| BankAccount        | Yes (Unsafe) | Stores raw routing/account numbers | REMOVE: External payout provider token only |
| Subscription       | No          | Future recurring access | Add after payment rails established |
| Transaction        | No          | Ledger / wallet accounting | Add with payments (PayPal webhooks) |
| Payment (Intent)   | No          | Track provider intent/status | Add before enabling real payments |
| Notification       | No          | Queue of outbound messages | Add (email/SMS + in‑app) |
| AuditLog           | No          | Immutable security/business events | Add (append‑only) |
| FeatureFlag        | No          | Runtime configuration | Add (simple key/value) |
| KeyRotationEvent   | No          | Track encryption key usage | Add with encryption rollout |

### 10.3 Current Entity Details (from /code/server/api/models.py)
![DatabaseERD](./images/cupidERD.png)

(Fields summarized; omit Django implicit id unless primary key overridden.)

User  
- Fields: id (int PK), username, email, password, role (Dater|cupid|manager), phone_number (unique, length=10).  
- Gaps: No created_at/updated_at audit timestamps; no soft delete; no MFA.

Dater  
- PK: user (OneToOne).  
- Key Fields: budget, communication_preference, multiple narrative TextFields (description, strengths, weaknesses, interests, past, nerd_type, relationship_goals), ai_degree, location, rating_sum/rating_count, is_suspended, profile_picture.  
- Observations: Many large free‑text fields (potential PII/behavioral); no structured enums; separate rating_sum/count used for aggregation.

Cupid  
- PK: user (OneToOne).  
- Fields: accepting_gigs, gigs_completed/failed, status (enum int), cupid_cash_balance, location, gig_range, rating_sum/count, is_suspended.  
- Issue: save() mutates self.user via username lookup (fragile) — prefer direct FK reference already present.

Message  
- Fields: owner (FK User), text, from_ai (bool).  
- Limitation: No session correlation, no token counts, no ordering index, no retention label.

Quest  
- Fields: budget, items_requested, pickup_location.  
- Single OneToOne on Gig; potentially mergeable.

Gig  
- Fields: Dater (FK Dater), cupid (FK Cupid nullable), status (UNCLAIMED|CLAIMED|COMPLETE), date_time_of_request (auto), date_time_of_claim, date_time_of_completion, Quest (OneToOne), dropped_count, accepted_count.  
- Missing: Explicit monetary, title/description, cancellation reason, normalized assignment audit.

Date  
- Fields: Dater, date_time, location, description, status (planned|occurring|past|canceled), budget.  

Feedback  
- Fields: owner (nullable, SET_NULL), target (User), Gig, message, star_rating, date_time.  
- Missing: Constraints on rating range (validation), no uniqueness (duplicate ratings possible).

PaymentCard (To Remove)  
- Raw card_number, cvv, expiration stored as TextField. HIGH RISK.

BankAccount (To Remove)  
- Raw routing_number, account_number stored in cleartext. HIGH RISK.

### 10.4 Required Refactors & Tickets
| Priority | Action | Rationale |
|----------|--------|-----------|
| Critical | Remove PaymentCard & BankAccount before prod; migrate to external tokenization (PayPal) | Eliminate PCI scope & breach risk |
| High | Introduce AISession & AIMessage; migrate existing Message rows | Enables retention limits & analytics |
| High | Add created_at/updated_at (auto timestamps) to core entities | Auditing & troubleshooting |
| High | Replace gig.cupid nullable with gigAssignment (Gig FK + Cupid FK + timestamps) | Normalizes lifecycle events |
| Medium | Consolidate / structure large Dater narrative fields (enum + JSON) | Queryability & privacy |
| Medium | Add soft delete or active flags (User, Dater, Cupid) | Regulatory deletes |
| Medium | Add Feedback constraints (rating 1–5, unique (owner,Gig) ) | Data integrity |
| Medium | Add indexes (gig.status, Message.owner + id) | Query performance |
| Low | Add AuditLog table | Security visibility |
| Low | Introduce FeatureFlag table | Safe gradual rollout |

### 10.5 Interim vs Target Model Mapping
| Conceptual (Original Doc) | Current Model | Gap / Plan |
|---------------------------|---------------|------------|
| UserProfile               | (Absent)      | Either add minimal profile table or keep fields in role models |
| DaterProfile              | Dater         | Rename + field review & encryption |
| CupidProfile              | Cupid         | Rename + availability expansion |
| gigAssignment             | (Inline cupid FK on Gig) | Create new table; move timestamps |
| AISession/AIMessage       | Message       | Split & migrate |
| Payment/Transaction       | (Absent)      | Add with PayPal integration |
| Notification              | (Absent)      | Add queue table + outbox pattern |
| AuditLog                  | (Absent)      | Add append-only table |

### 10.6 Sensitive Data & Protection 
| Field / Data | Location Now | Issue | Action |
|--------------|--------------|-------|--------|
| password (hashed) | User.password | OK (Django default PBKDF2) | Consider Argon2 config |
| phone_number | User.phone_number | PII (no format validation) | Add normalization + E.164 future |
| card_number / cvv / expiration | PaymentCard | Plaintext storage | DROP model; no raw card data |
| routing_number / account_number | BankAccount | Plaintext storage | DROP model; external payout token |
| location (text) | Dater/Cupid | Potential PII granularity | Define granularity or geocode tokenization |
| description / strengths / weaknesses / past / interests | Dater | Sensitive narrative | Consider classification + optional encryption |
| Message.text | Message | Sensitive conversation | Apply retention limit & later anonymization |
| rating_sum / rating_count | Dater/Cupid | Low sensitivity | OK |
| Gig timestamps | Gig | OK | Ensure timezone UTC |

Planned Protection Additions:
- Application-layer field encryption (select narrative or location fields if stored long term).
- Tokenization for payouts (provider-managed).
- Retention jobs for Message (purge or anonymize after X days).

### 10.7 Data Flows (Tagging Current vs Planned)
1. Dater requests Gig (Implemented) → Gig row (status=UNCLAIMED).  
2. Cupid claims Gig (Implemented) → status=CLAIMED; future: create gigAssignment row.  
3. AI Chat (Partial) → Message rows (from_ai bool) — future: create AISession then AIMessage rows.  
4. Feedback submitted (Implemented) → Feedback row (no validation on duplicates).  
5. Payments & Notifications (Planned) → No current persistence (remove earlier implication).  

### 10.8 Constraints & Integrity (Current vs Needed)
Current Enforced:
- OneToOne (User ↔ Dater / Cupid).
- Foreign keys cascade (Gig→Dater/Cupid, Feedback→Gig/User).
- Unique phone_number.

Needed / Planned:
- CHECK rating 1–5 (Feedback).
- UNIQUE (owner, Gig) on Feedback.
- UNIQUE (gigAssignment.gig_id) when introduced.
- NOT NULL defaults for gig.status (already via choices).
- DB index additions (see 10.9).

### 10.9 Index & Performance Plan
Immediate (add migrations):
- Gig: index_together (status, date_time_of_request).
- Message: (owner_id, id) for chronological user queries.
- Feedback: (gig_id).
Post-Refactor:
- AIMessage: (session_id, created_at).
- gigAssignment: (cupid_id, created_at).
- Partial indexes (Postgres) for active Gigs once migrated.

### 10.10 Migration / Refactor Strategy
Phase A (Pre-security hardening):
- Create migrations to add timestamps (auto_now_add / auto_now) where missing.
- Add indexes above.

Phase B (Security Remediation):
- Create new PaymentMethodToken model (provider, user FK, last4, brand, exp_month/year, provider_token).  
- Migrate (export + securely delete) then DROP PaymentCard & BankAccount tables.  
- Commit architecture doc update referencing PayPal checkout.

Phase C (AI Session Separation):
- Add AISession + AIMessage tables.
- Backfill: For each unique (owner) contiguous Message block create session.

Phase D (Gig Assignment):
- Create gigAssignment; migrate existing cupid/time fields.
- Remove cupid FK from Gig (or keep nullable for fast access, but ensure consistency).

### 10.11 Retention & Deletion
| Data | Interim Policy | Target Policy |
|------|----------------|---------------|
| Message.text | Stored indefinitely | 90 day retention / anonymize older |
| PaymentCard/BankAccount | Remove ASAP | Not stored (provider tokens only) |
| Dater narrative fields | Indefinite | Review & redact after 1 year inactivity |
| Gig lifecycle timestamps | Indefinite | Keep (low sensitivity) |
| Feedback | Indefinite | 1 year (anonymize author if user deleted) |

### 10.12 Backup & Restore
Current: Local SQLite (manual copy only).  
Target (pre-payments): Migrate to managed Postgres + daily logical backup + WAL. (Original backup plan retained but not yet applicable.)


