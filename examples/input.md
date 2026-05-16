# Example Input 1: Create a REST API from Scratch

**User Request:**
> "Create a user management system REST API using Python, supporting user registration, login, and CRUD operations. It needs JWT authentication, PostgreSQL database, and response time under 200ms."

**Expected Agent Behavior:**
1. PM agent parses requirements and generates PRD with User Stories
2. ARCH agent selects FastAPI + SQLAlchemy + PostgreSQL
3. ENG agent implements the full project
4. Five gates verify quality
5. OPS agent generates CI/CD config
6. Sandbox deployment and E2E-RI scoring

---

# Example Input 2: Fix Security Vulnerabilities

**User Request:**
> "Scan this Java project and fix all High-severity security vulnerabilities."

**Expected Agent Behavior:**
1. SEC agent runs CodeQL + SonarQube scan
2. SEC agent generates vulnerability report
3. ENG agent applies fixes
4. QA agent runs regression tests
5. SEC agent re-scans to confirm remediation

---

# Example Input 3: Build a Full-Stack Web App

**User Request:**
> "Build a task management web application with React frontend, Node.js backend, MongoDB database. Support real-time updates via WebSocket, user authentication, and role-based access control."

**Expected Agent Behavior:**
1. PM agent generates comprehensive PRD with 10+ User Stories
2. ARCH agent designs microservices architecture
3. ENG agent implements both frontend and backend
4. Multi-language build orchestration (npm + node)
5. Full five-gate verification
6. Docker Compose for multi-container deployment
