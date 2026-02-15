# INITIAL.md - Feature Request Template

> Edit this file to describe what you want to build.
> Then run: `/generate-prp INITIAL.md` to create a comprehensive PRP.

---

## FEATURE:

[Describe what you want to build - be specific about functionality and requirements]

**Example:**
```
Build a complete user authentication system with:
- Email/password registration and login
- Google OAuth integration
- JWT tokens with refresh mechanism
- Protected routes on frontend
- User profile page
```

---

## TECH STACK:

[Specify the technologies to use - or leave default]

- Backend: FastAPI + PostgreSQL
- Frontend: React + TypeScript
- Auth: JWT + Google OAuth
- UI Library: Chakra UI + Framer Motion

---

## EXAMPLES:

[List any example files in the examples/ folder and explain how they should be used]

**Example:**
```
- examples/auth_pattern.py - Follow this pattern for JWT implementation
- examples/api_router.py - Use this structure for routers
- examples/react_component.tsx - Follow this component structure
```

---

## DOCUMENTATION:

[Include links to relevant documentation, APIs, or resources]

**Example:**
```
- FastAPI Security: https://fastapi.tiangolo.com/tutorial/security/
- Google OAuth: https://developers.google.com/identity/protocols/oauth2
- Chakra UI: https://chakra-ui.com/docs/getting-started
```

---

## DATABASE MODELS:

[Describe the data models needed]

**Example:**
```
User:
  - id: int (primary key)
  - email: string (unique)
  - hashed_password: string (nullable for OAuth users)
  - full_name: string
  - google_id: string (nullable)
  - avatar_url: string (nullable)
  - is_active: boolean
  - created_at: datetime
```

---

## API ENDPOINTS:

[List the API endpoints needed]

**Example:**
```
POST /api/v1/auth/register - Register new user
POST /api/v1/auth/login - Login with email/password
POST /api/v1/auth/refresh - Refresh access token
GET  /api/v1/auth/me - Get current user
GET  /api/v1/auth/google - Initiate Google OAuth
GET  /api/v1/auth/google/callback - Google OAuth callback
```

---

## FRONTEND PAGES:

[List the pages/components needed]

**Example:**
```
Pages:
  - /login - Login page with email form + Google button
  - /register - Registration page
  - /dashboard - Protected dashboard page
  - /auth/callback - OAuth callback handler

Components:
  - LoginForm
  - RegisterForm
  - GoogleLoginButton
  - ProtectedRoute
  - UserAvatar
```

---

## OTHER CONSIDERATIONS:

[Mention any gotchas, specific requirements, or things AI assistants commonly miss]

**Example:**
```
- Use httpOnly cookies for refresh tokens in production
- Implement rate limiting on auth endpoints
- Handle Google OAuth state parameter for CSRF protection
- Add proper error messages for invalid credentials
- Frontend should handle token refresh automatically
```

---

## ACCEPTANCE CRITERIA:

[Define what "done" looks like]

**Example:**
```
✅ User can register with email/password
✅ User can login with email/password
✅ User can login with Google
✅ JWT tokens are generated and refreshed
✅ Protected routes redirect unauthenticated users
✅ All endpoints have proper error handling
✅ Tests pass with 80%+ coverage
```

---

## PRIORITY:

[Order of implementation]

1. Database models and migrations
2. Backend auth endpoints
3. Frontend auth pages
4. Protected routes
5. Tests

---

# 🚀 READY TO GENERATE PRP?

After filling this template, run:

```
/generate-prp INITIAL.md
```

This will create a comprehensive PRP in `/PRPs/` folder.

Then execute:

```
/execute-prp PRPs/[feature-name].md
```
