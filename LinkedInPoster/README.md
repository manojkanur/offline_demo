# 🚀 Full-Stack Development Template

> Context Engineering + PRP System for building full-stack applications with AI

**Plug-and-Play template** for creating production-ready FastAPI + React applications using Claude Code or any AI coding assistant.

---

## 📋 What is This?

This template combines:
- **Context Engineering** - Providing AI with all the context it needs
- **PRP System** - Product Requirements Prompts for structured implementation
- **Skills** - Reusable instruction files for common patterns
- **Agents** - Specialized AI workers for parallel execution

**Result:** Build full-stack features in minutes, not hours!

---

## 🗂️ Template Structure

```
fullstack-template/
│
├── 📄 CLAUDE.md              ← Global rules (AI reads this FIRST)
├── 📄 INITIAL.md             ← Feature request template
├── 📄 README.md              ← You are here!
│
├── 📁 .claude/
│   └── commands/
│       ├── generate-prp.md   ← /generate-prp command
│       └── execute-prp.md    ← /execute-prp command
│
├── 📁 skills/                ← HOW to do things (SKILL.md files)
│   ├── dev-orchestrator/
│   ├── fastapi-backend/
│   ├── database-schema/
│   ├── jwt-auth/
│   ├── google-oauth/
│   ├── react-frontend/
│   ├── api-integration/
│   ├── error-handling/
│   ├── testing-strategy/
│   ├── deployment/
│   ├── performance/
│   ├── documentation/
│   └── frontend-ui/
│
├── 📁 agents/                ← WHO does the work (SEPARATE from skills!)
│   ├── ORCHESTRATOR.md
│   ├── research-agent.md
│   ├── database-agent.md
│   ├── backend-agent.md
│   ├── frontend-agent.md
│   └── other-agents.md
│
├── 📁 PRPs/                  ← Generated implementation plans
│   └── templates/
│       └── prp_base.md
│
└── 📁 examples/              ← Code examples to follow
```

---

## 🎯 Quick Start

### Step 1: Clone Template
```bash
git clone [your-repo]/fullstack-template.git my-project
cd my-project
```

### Step 2: Describe Your Feature
Edit `INITIAL.md` with what you want to build:

```markdown
## FEATURE:
Build a blog system with:
- Post CRUD operations
- Categories and tags
- User authentication
- Comment system
```

### Step 3: Generate PRP
```bash
# In Claude Code
/generate-prp INITIAL.md
```

### Step 4: Execute PRP
```bash
# In Claude Code
/execute-prp PRPs/blog-system-prp.md
```

### Step 5: Done! 🎉
Your feature is built with:
- ✅ Database models
- ✅ API endpoints
- ✅ React UI
- ✅ Tests
- ✅ Documentation

---

## 📊 Concepts Explained

### Skills vs Agents vs Commands vs PRPs

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  📄 SKILLS (skills/*.md)                                        │
│  ─────────────────────                                          │
│  • HOW to do specific things                                    │
│  • Patterns, code templates, best practices                     │
│  • Read by AI before writing code                               │
│                                                                 │
│  Example: skills/jwt-auth/SKILL.md                              │
│  "Here's how to implement JWT authentication..."                │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  🤖 AGENTS (agents/*.md)                                        │
│  ───────────────────────                                        │
│  • WHO does specific work                                       │
│  • Specialized roles with responsibilities                      │
│  • Can work in parallel                                         │
│                                                                 │
│  Example: agents/backend-agent.md                               │
│  "I create API endpoints, services, schemas..."                 │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ⌨️ COMMANDS (.claude/commands/*.md)                            │
│  ─────────────────────────────────────                          │
│  • Shortcuts for common actions                                 │
│  • /generate-prp, /execute-prp                                  │
│  • Trigger complex workflows                                    │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  📋 PRPs (PRPs/*.md)                                            │
│  ───────────────────                                            │
│  • WHAT to build (implementation blueprint)                     │
│  • Generated from INITIAL.md                                    │
│  • Contains tasks, validation, deliverables                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔄 The Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. INITIAL.md                                                  │
│     "I want to build X with features Y, Z..."                   │
│                                                                 │
│                    ↓  /generate-prp                             │
│                                                                 │
│  2. PRP Created                                                 │
│     "Here's the complete implementation plan..."                │
│     • Tasks for each agent                                      │
│     • Files to create                                           │
│     • Validation steps                                          │
│                                                                 │
│                    ↓  /execute-prp                              │
│                                                                 │
│  3. ORCHESTRATOR Coordinates                                    │
│     ┌──────────┐ ┌──────────┐ ┌──────────┐                     │
│     │ database │ │ backend  │ │ frontend │                     │
│     │  agent   │ │  agent   │ │  agent   │                     │
│     └────┬─────┘ └────┬─────┘ └────┬─────┘                     │
│          │            │            │                            │
│          └────────────┼────────────┘                            │
│                       ↓                                         │
│                                                                 │
│  4. Feature Complete! ✅                                        │
│     • All files created                                         │
│     • Tests passing                                             │
│     • Ready to use                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📚 Available Skills

| Skill | Purpose |
|-------|---------|
| `dev-orchestrator` | Project structure and coordination |
| `fastapi-backend` | API endpoints, routing, services |
| `database-schema` | SQLAlchemy models, migrations |
| `jwt-auth` | JWT authentication |
| `google-oauth` | Google OAuth 2.0 |
| `react-frontend` | React components, hooks |
| `api-integration` | Axios, React Query |
| `error-handling` | Exception handling |
| `testing-strategy` | pytest, React Testing Library |
| `deployment` | Docker, CI/CD |
| `performance` | Optimization |
| `documentation` | OpenAPI, READMEs |
| `frontend-ui` | Chakra UI, Framer Motion |

---

## 🤖 Available Agents

| Agent | Role |
|-------|------|
| `ORCHESTRATOR` | Coordinates all agents |
| `research-agent` | Research best practices |
| `database-agent` | Create models, migrations |
| `backend-agent` | Build API endpoints |
| `frontend-agent` | Create UI components |
| `test-agent` | Write tests |
| `review-agent` | Code review |
| `devops-agent` | Deployment |

---

## ⚡ Commands

### Generate PRP
```bash
/generate-prp INITIAL.md
```
Creates a comprehensive PRP from your feature request.

### Execute PRP
```bash
/execute-prp PRPs/feature-name-prp.md
```
Implements the feature following the PRP.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | FastAPI, Python 3.11+, SQLAlchemy |
| Frontend | React 18+, TypeScript, Vite |
| Database | PostgreSQL 15+ |
| Auth | JWT, Google OAuth 2.0 |
| UI | Chakra UI / TailwindCSS, Framer Motion |
| Testing | pytest, React Testing Library |
| DevOps | Docker, GitHub Actions |

---

## 📖 Usage Examples

### Example 1: User Authentication
```markdown
# INITIAL.md
## FEATURE:
Complete authentication with email/password and Google OAuth
```
```bash
/generate-prp INITIAL.md
/execute-prp PRPs/user-authentication-prp.md
```

### Example 2: Blog CRUD
```markdown
# INITIAL.md
## FEATURE:
Blog system with posts, categories, tags, and comments
```
```bash
/generate-prp INITIAL.md
/execute-prp PRPs/blog-system-prp.md
```

### Example 3: E-commerce
```markdown
# INITIAL.md
## FEATURE:
Product catalog with cart, checkout, and order management
```
```bash
/generate-prp INITIAL.md
/execute-prp PRPs/ecommerce-prp.md
```

---

## 🎓 Why This Works

1. **Context is King** - AI gets all the patterns, examples, and rules upfront
2. **Skills = Consistency** - Same patterns every time
3. **Agents = Specialization** - Each agent does one thing well
4. **PRPs = Structure** - Clear implementation blueprints
5. **Validation Gates** - Catch issues early

---

## 🚀 Get Started Now!

1. Clone this template
2. Edit `INITIAL.md` with your feature
3. Run `/generate-prp INITIAL.md`
4. Run `/execute-prp PRPs/your-feature-prp.md`
5. Ship it! 🎉

---

## 📄 License

MIT License - Use freely for any project!

---

**Built with ❤️ for AI-assisted development**
