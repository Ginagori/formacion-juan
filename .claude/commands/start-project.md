# Start New Project

**Automated project initialization with AI Project Playbook**

---

## What This Command Does

Initializes a new project with:
1. CLAUDE.md global rules file
2. Project structure (directories)
3. Basic slash commands (.claude/commands/)
4. Validation setup (linting, formatting, type checking)
5. Git repository initialization

---

## Instructions

You are helping the user start a new project using the AI Project Playbook.

Follow these steps:

### Phase 1: Discovery Questions

Ask the user:

1. **Project name**: What is the name of this project?
2. **Project type**: Is this a web app, mobile app, API, CLI tool, or something else?
3. **Tech stack preference**: Do you have a preferred tech stack? (e.g., Python + FastAPI, React + Next.js, etc.)
4. **Is this multi-tenant?**: Will this project serve multiple customers/organizations? (Yes/No)
5. **Starting point**: Are you starting from scratch, or do you have existing code (e.g., Lovable.dev export)?

### Phase 2: Tech Stack Selection

Based on the user's answers, recommend a tech stack using the decision tree from `ai-project-playbook/01-discovery/tech-stack-selector.md`.

If the user is unsure, ask these follow-up questions:
- What is the primary use case? (Web app, API, data processing, etc.)
- Do you need real-time features? (WebSockets, live updates)
- Do you need AI/ML capabilities? (LLMs, embeddings, vector search)
- What is your deployment preference? (Serverless, VPS, Kubernetes)

### Phase 3: Create Project Structure

Create the following files and directories:

```
project-name/
├── CLAUDE.md                    # Global rules
├── README.md                    # Project overview
├── .gitignore                   # Git ignore rules
├── .claude/
│   └── commands/
│       ├── prime.md             # Load project context
│       ├── planning.md          # Create feature plans
│       ├── execute.md           # Execute plans
│       ├── validate.md          # Run validation pyramid
│       └── commit.md            # Git commit automation
├── reference/                   # Reference guides (load on-demand)
│   └── .gitkeep
├── .agents/                     # Agent artifacts
│   ├── plans/                   # Feature plans
│   ├── code-reviews/            # Code review reports
│   └── logs/                    # Execution logs
└── src/                         # Source code (structure depends on tech stack)
```

### Phase 4: Generate CLAUDE.md

Use the template from `ai-project-playbook/templates/CLAUDE.md.template`.

Fill in these sections based on user's answers:
1. **Core Principles**: Add TYPE_SAFETY, VERBOSE_NAMING, AI_FRIENDLY_LOGGING
2. **Tech Stack**: List specific technologies and versions
3. **Architecture**: Recommend architecture pattern (VSA for new projects, Three-Layer for simple projects)
4. **Code Style**: Add naming conventions and file structure
5. **Testing**: Add testing strategy (pytest/vitest + coverage thresholds)
6. **Common Patterns**: Add 2-3 starter patterns for the tech stack

### Phase 5: Copy Slash Commands

Copy the following commands from `ai-project-playbook/templates/`:
- `validate-command.md` → `.claude/commands/validate.md`
- Copy `/prime`, `/planning`, `/execute`, `/commit` from examples

Adapt each command to the project's tech stack (e.g., replace `pytest` with `vitest` for JS projects).

### Phase 6: Initialize Validation Tools

Based on the tech stack, set up:

**For Python projects:**
```bash
# Install dev dependencies
uv add --dev pytest mypy ruff black

# Create pyproject.toml with tool configs
# (Add linting, formatting, type checking rules)
```

**For JavaScript/TypeScript projects:**
```bash
# Install dev dependencies
npm install --save-dev eslint prettier typescript vitest

# Create config files
# (eslint.config.js, .prettierrc, tsconfig.json)
```

### Phase 7: Git Initialization

```bash
git init
git add .
git commit -m "Initial commit: Project setup with AI Project Playbook"
```

### Phase 8: Final Summary

Show the user:

```
✅ Project initialized successfully!

📂 Structure created:
   - CLAUDE.md (global rules)
   - .claude/commands/ (5 slash commands)
   - reference/ (for future guides)
   - .agents/ (for plans and logs)

🛠️ Tech stack configured:
   - [List technologies]

📋 Next steps:
   1. Review CLAUDE.md and customize as needed
   2. Run /prime to verify setup
   3. Start building! Use /planning <feature> to plan your first feature
   4. Use /validate after implementing to check quality

🔗 Resources:
   - AI Project Playbook: ai-project-playbook/00-overview/quick-start.md
   - First PIV Loop: ai-project-playbook/04-implementation/piv-loop-workflow.md
```

---

## Notes

- This command automates the tedious setup from the Playbook's 01-discovery/ and 02-planning/ sections
- The user can still customize everything after initialization
- For existing projects (e.g., Lovable exports), skip Phase 3 and focus on adding CLAUDE.md + commands
- If the user is migrating from Lovable.dev, reference `06-advanced/lovable-to-production.md`

---

**Invoke:** `/start-project`
**Arguments:** None (interactive prompts)
**Time:** 5-10 minutes of back-and-forth
