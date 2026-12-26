# ServiceDesk — Customer Complaints & Service Management

A responsive React + Express application for the customer complaint lifecycle. It uses PostgreSQL syntax and runs locally with embedded PGlite by default.

## Run locally
Requirements: Node.js 22.9 or newer.

1. Extract the ZIP.
2. Open the `servicedesk` folder in VS Code.
3. Open Terminal → New Terminal.
4. Run `npm install`
5. Run `npm start`
6. Open http://localhost:3000

The start command builds the React frontend and starts the Express API. On first run, a local `data` folder and demo users are created.

## Demo accounts
All demo accounts use password: `demo1234`

| Role | Email |
|---|---|
| Customer | customer@demo.com |
| Helpdesk agent | agent@demo.com |
| Technician | technician@demo.com |
| Manager | manager@demo.com |
| Second technician | kiran@demo.com |

All account types can register and sign in immediately. Do not use demo credentials in a public deployment.

## Features included

### Required workflow
- Registration for customer, agent, technician and manager roles; sign-in offers a separate choice for each role and verifies it against the database. No account type requires approval.
- Technicians receive a stable `TECH-####` ID that can be used with their password to sign in; IDs appear in manager assignment choices and technician dashboards.
- Responsive peach-and-maroon design system across all dashboards, with an original, locally bundled service-desk illustration on sign-in.
- Customer complaint form with title, description, category, priority, location and optional image.
- Unique ticket IDs, status, category, priority, submission date and SLA due date.
- New tickets require manager approval before assignment or staff work; approval is recorded in status history, notifies the customer, and appears on their dashboard.
- Agent/manager assignment and reassignment of technicians.
- Technician work start, customer-visible updates, internal notes, time spent and resolution notes.
- In-app notifications and status history; ticket assignments notify the technician and helpdesk agents with the job details and deadline.
- Customer 1–5-star feedback after closure and reopening within seven days with a required reason, technician/helpdesk notifications and status-history recording.
- Responsive operations dashboard with live ticket refresh, search and status/priority filters, SLA indicators, manager category chart and CSV export.
- Floating AI support chatbot on every signed-in dashboard, with per-user chat history, secure customer-owned ticket status lookup, typing feedback and clear-chat controls; the Help section uses the supplied image as a light background.
- Responsive mobile layout.

### Additional features
- AI/rule-based complaint category and priority suggestions.
- Sentiment detection (positive / neutral / negative) on ticket creation.
- Smart technician recommendations based on category skill match and active workload.
- Automatic SLA escalation when a ticket passes its due date; agent/manager can also escalate manually.
- Potential duplicate ticket warning for similar active tickets submitted by the same customer.
- Manager/agent Service Intelligence dashboard with category, sentiment, escalation, overdue and resolution metrics; managers can review customer ratings and comments.
- Related-ticket reference displayed when a possible duplicate is detected.

## AI setup (optional)
Copy `.env.example` to `.env` and add a Gemini API key to `GEMINI_API_KEY`. Without a key or when Gemini is unavailable, the chatbot labels its responses as a rule-based fallback. Never put API keys in frontend code or commit `.env`.

## Data / security notes
- Passwords require at least 12 characters with uppercase, lowercase, a number and a symbol; they are hashed with bcrypt.
- API routes require a signed session token and enforce role checks.
- Customer and technician ticket visibility is restricted by ownership/assignment.
- Use synthetic demo data only for presentations.
- Set a strong persistent `JWT_SECRET` and a production `DATABASE_URL` before deployment.
- This is a student prototype, not a production-ready service desk. Add rate limiting, email verification, automated tests, backups, stronger audit controls and secure file storage before real-world use.

## Known limitations
- Notifications are in-app only; email and WhatsApp are not configured.
- Image attachments are stored as data URLs in the database; production systems should use validated object storage.
- Duplicate detection is a simple heuristic, not semantic AI matching, and checks active tickets from the same customer.
- Technician recommendations use skill text and active workload, not GPS or calendar availability.
- SLA escalation runs when ticket lists or the manager dashboard are requested; it is not a background scheduler.
- PDF export, human live-agent chat, multilingual voice entry and automated test suites are not included.

## Suggested five-minute demo
1. Log in as customer and submit a complaint.
2. Show the generated ticket ID, sentiment and possible duplicate warning.
3. Log in as agent and show ticket queue plus technician recommendations; assign the ticket.
4. Log in as technician, start work, add a work log and resolve it.
5. Log in as customer, close and rate the ticket.
6. Log in as manager and show Service Intelligence, overdue/escalation metrics and category/sentiment breakdown.

## AI disclosure
The starter application and its AI-assisted updates use AI-generated code. Team members should understand and disclose any reused libraries, templates and AI-generated code in accordance with the event rules.
