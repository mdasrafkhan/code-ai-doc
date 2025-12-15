# Comprehensive Guide to Claude MCP, Skills, Subagents, Commands, Plugins & External Agents

## Table of Contents

1. [Overview & Architecture](#overview--architecture)
2. [MCP (Model Context Protocol)](#mcp-model-context-protocol)
3. [Skills](#skills)
4. [Subagents](#subagents)
5. [Commands](#commands)
6. [Plugins](#plugins)
7. [External Agent Connections](#external-agent-connections)
8. [Complete Integration Examples](#complete-integration-examples)
9. [Best Practices](#best-practices)

---

## Overview & Architecture

### The Claude Code Ecosystem

Claude Code is not just a coding assistant—it's a framework for orchestrating AI agents with a complete extensibility system:

```
┌─────────────────────────────────────────────────────┐
│                  Claude Code Host                    │
│  ┌──────────────────────────────────────────────┐  │
│  │            Main Agent (Claude)                │  │
│  │  • CLAUDE.md (Project Memory)                 │  │
│  │  • Commands (User-triggered)                  │  │
│  │  • Skills (Auto-loaded)                       │  │
│  └──────────────────────────────────────────────┘  │
│                       │                              │
│         ┌─────────────┼─────────────┐               │
│         │             │             │                │
│   ┌─────▼────┐  ┌────▼─────┐ ┌────▼─────┐         │
│   │Subagent 1│  │Subagent 2│ │Subagent 3│         │
│   │(Review)  │  │(Test)    │ │(Debug)   │         │
│   └─────┬────┘  └────┬─────┘ └────┬─────┘         │
│         │            │            │                 │
└─────────┼────────────┼────────────┼─────────────────┘
          │            │            │
    ┌─────▼────────────▼────────────▼─────┐
    │        MCP Servers (External)        │
    │  ┌──────────┐  ┌──────────┐         │
    │  │ GitHub   │  │ Slack    │  ...    │
    │  │ Server   │  │ Server   │         │
    │  └──────────┘  └──────────┘         │
    └──────────────────────────────────────┘
              │
    ┌─────────▼─────────┐
    │  External APIs    │
    │  & Data Sources   │
    └───────────────────┘
```

### How Components Work Together

| Component | Purpose | Invocation | Scope |
|-----------|---------|------------|-------|
| **MCP** | External connectivity | On-demand tool calls | External systems |
| **Skills** | Procedural knowledge | Auto (context-matched) | Instructions + scripts |
| **Subagents** | Specialized workers | Auto or explicit | Independent context |
| **Commands** | Workflow shortcuts | Manual (/command) | Saved prompts |
| **Plugins** | Distribution packages | Installation | Skills + Commands + Agents |

---

## MCP (Model Context Protocol)

### What is MCP?

MCP is an open standard that enables AI applications to connect securely to external data sources and tools. Think of it as **"USB-C for AI"**—a universal protocol that works across Claude, ChatGPT, Copilot, and other AI tools.

### Architecture

```
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│ MCP Client   │ ◄─────► │ MCP Server   │ ◄─────► │ Data Source  │
│ (Claude)     │  JSON   │ (Connector)  │   API   │ (GitHub/DB)  │
└──────────────┘  RPC    └──────────────┘         └──────────────┘
```

**Key Concepts:**
- **Client**: The host application (Claude Desktop, Claude Code)
- **Server**: Lightweight program exposing tools/resources
- **Transport**: Communication method (stdio, SSE, HTTP)
- **Tools**: Functions the server exposes
- **Resources**: Data the server can access

### Configuration Methods

#### 1. Claude Desktop Configuration

**Location:**
- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

**Basic Configuration:**
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/Users/username/Documents"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_your_token_here"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/mydb"]
    }
  }
}
```

#### 2. Claude Code CLI Configuration

**Add Server via CLI:**
```bash
# HTTP transport (recommended for remote servers)
claude mcp add --transport http github https://api.github.com/mcp

# Stdio transport (for local servers)
claude mcp add --transport stdio github -- npx -y @modelcontextprotocol/server-github

# With environment variables
claude mcp add --transport stdio github \
  --env GITHUB_TOKEN=ghp_xxx \
  -- npx -y @modelcontextprotocol/server-github

# With custom scope
claude mcp add --scope user github -- npx -y @modelcontextprotocol/server-github
```

**List Servers:**
```bash
claude mcp list
```

**Remove Server:**
```bash
claude mcp remove github
```

#### 3. Direct Config File Editing

**Location:** `~/.claude.json`

```json
{
  "mcpServers": {
    "perplexity": {
      "command": "npx",
      "args": ["-y", "perplexity-mcp"],
      "env": {
        "PERPLEXITY_API_KEY": "pplx_your_key"
      }
    },
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "BSA_your_key"
      }
    }
  }
}
```

### Popular MCP Servers

#### GitHub Server
```json
{
  "github": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-github"],
    "env": {
      "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..."
    }
  }
}
```

**Capabilities:**
- Search repositories
- Read file contents
- Create/update issues
- Review PRs
- Trigger CI/CD

#### Slack Server
```json
{
  "slack": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-slack"],
    "env": {
      "SLACK_BOT_TOKEN": "xoxb-...",
      "SLACK_TEAM_ID": "T..."
    }
  }
}
```

#### Filesystem Server
```json
{
  "filesystem": {
    "command": "npx",
    "args": [
      "-y",
      "@modelcontextprotocol/server-filesystem",
      "/path/to/allowed/directory"
    ]
  }
}
```

#### Google Drive Server
```json
{
  "gdrive": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-gdrive"],
    "env": {
      "GDRIVE_CLIENT_ID": "your_client_id",
      "GDRIVE_CLIENT_SECRET": "your_secret"
    }
  }
}
```

### Creating Custom MCP Servers

#### Basic Node.js Server Example

**server.js:**
```javascript
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';

// Create server instance
const server = new Server(
  {
    name: 'custom-weather-server',
    version: '1.0.0',
  },
  {
    capabilities: {
      tools: {},
    },
  }
);

// Define tools
server.setRequestHandler('tools/list', async () => {
  return {
    tools: [
      {
        name: 'get_weather',
        description: 'Get current weather for a location',
        inputSchema: {
          type: 'object',
          properties: {
            location: {
              type: 'string',
              description: 'City name',
            },
          },
          required: ['location'],
        },
      },
    ],
  };
});

// Handle tool calls
server.setRequestHandler('tools/call', async (request) => {
  if (request.params.name === 'get_weather') {
    const { location } = request.params.arguments;
    
    // Your weather API logic here
    const weatherData = await fetchWeather(location);
    
    return {
      content: [
        {
          type: 'text',
          text: JSON.stringify(weatherData),
        },
      ],
    };
  }
  
  throw new Error(`Unknown tool: ${request.params.name}`);
});

// Start server
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
}

main().catch(console.error);
```

**package.json:**
```json
{
  "name": "custom-weather-server",
  "version": "1.0.0",
  "type": "module",
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.0.0"
  }
}
```

#### Python MCP Server Example

```python
from mcp.server.fastmcp import FastMCP

# Create MCP server
mcp = FastMCP("Custom Calculator")

@mcp.tool()
def add_numbers(a: int, b: int) -> int:
    """Add two numbers together"""
    return a + b

@mcp.tool()
def multiply_numbers(a: int, b: int) -> int:
    """Multiply two numbers"""
    return a * b

@mcp.resource("calculator://stats")
def get_stats():
    """Get calculator statistics"""
    return {
        "operations_available": 2,
        "version": "1.0.0"
    }

if __name__ == "__main__":
    mcp.run()
```

### HTTP/Remote MCP Servers

For cloud-hosted or remote services:

```json
{
  "notion": {
    "command": "npx",
    "args": ["mcp-remote", "https://mcp.notion.com/sse"]
  },
  "asana": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-sse", "https://mcp.asana.com/sse"],
    "env": {
      "ASANA_ACCESS_TOKEN": "your_token"
    }
  }
}
```

---

## Skills

### What Are Skills?

Skills are **auto-invoked context providers** containing procedural knowledge, instructions, and executable code. Claude automatically loads them when they're relevant to the conversation.

### Key Characteristics

- **Automatic activation**: Claude loads based on description matching
- **Progressive disclosure**: Content loads only when needed
- **Unbounded context**: Can contain extensive documentation
- **Executable code**: Can include scripts Claude can run
- **Portable**: Work across all conversations and projects

### Directory Structure

```
~/.claude/skills/           # User-level (all projects)
.claude/skills/             # Project-level (current project only)

Example structure:
~/.claude/skills/
└── code-review/
    ├── SKILL.md                    # Main instructions (REQUIRED)
    ├── scripts/
    │   ├── lint.py                 # Executable scripts
    │   └── format.sh
    ├── references/
    │   ├── style-guide.md
    │   └── security-checklist.md
    └── templates/
        └── review-template.md
```

### Creating Skills

#### 1. Basic Skill Example

**~/.claude/skills/api-documentation/SKILL.md:**
```markdown
---
name: api-documentation
description: Generate comprehensive API documentation following OpenAPI standards
---

# API Documentation Skill

When documenting APIs, follow these guidelines:

## Structure
1. Overview and purpose
2. Authentication requirements
3. Endpoints with examples
4. Error codes and handling
5. Rate limits and quotas

## Format
- Use OpenAPI 3.0 specification
- Include request/response examples
- Document all parameters
- Add code samples in multiple languages

## Code Examples
For each endpoint, provide:
- cURL command
- Python requests
- JavaScript fetch
- Response structure

## References
See `references/openapi-template.yaml` for the complete template.
```

#### 2. Advanced Skill with Scripts

**~/.claude/skills/pandas-analysis/SKILL.md:**
```markdown
---
name: pandas-analysis
description: Perform data analysis using pandas with best practices
---

# Pandas Data Analysis Skill

## Workflow
1. Load data with `scripts/load_data.py`
2. Perform exploratory analysis
3. Clean and transform data
4. Generate visualizations
5. Export results

## Best Practices
- Always check for null values first
- Use vectorized operations over loops
- Set proper dtypes on load
- Handle categorical data efficiently

## Scripts Available
- `scripts/load_data.py` - Load CSV/Excel with optimal dtypes
- `scripts/clean_data.py` - Standard cleaning operations
- `scripts/visualize.py` - Generate standard plots

## Example Usage
```python
# Load data with the skill's script
df = run_script('scripts/load_data.py', filepath='data.csv')

# Standard analysis pattern
df.info()
df.describe()
df.isnull().sum()
```

## Reference Files
- `references/pandas-cheatsheet.md` - Common operations
- `references/performance-tips.md` - Optimization guidelines
```

**scripts/load_data.py:**
```python
import pandas as pd
import sys

def load_data(filepath, **kwargs):
    """Load data with optimal settings"""
    if filepath.endswith('.csv'):
        return pd.read_csv(
            filepath,
            parse_dates=True,
            low_memory=False,
            **kwargs
        )
    elif filepath.endswith(('.xlsx', '.xls')):
        return pd.read_excel(filepath, **kwargs)
    else:
        raise ValueError(f"Unsupported file type: {filepath}")

if __name__ == '__main__':
    filepath = sys.argv[1]
    df = load_data(filepath)
    print(f"Loaded {len(df)} rows and {len(df.columns)} columns")
    print(df.head())
```

#### 3. Kubernetes Skill Example

**~/.claude/skills/kubernetes-deployment/SKILL.md:**
```markdown
---
name: kubernetes-deployment
description: Create production-ready Kubernetes manifests following best practices
---

# Kubernetes Deployment Skill

## Deployment Checklist
- [ ] Resource limits and requests defined
- [ ] Health checks (liveness/readiness) configured
- [ ] Security context set (non-root user)
- [ ] Labels and annotations applied
- [ ] ConfigMaps for configuration
- [ ] Secrets for sensitive data
- [ ] Service and Ingress configured
- [ ] HPA for autoscaling
- [ ] NetworkPolicy for security

## Manifest Structure
```yaml
# See templates/deployment-template.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-name
  labels:
    app: app-name
    version: v1
spec:
  replicas: 3
  selector:
    matchLabels:
      app: app-name
  template:
    metadata:
      labels:
        app: app-name
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
      containers:
      - name: app
        image: app:latest
        resources:
          limits:
            memory: "512Mi"
            cpu: "500m"
          requests:
            memory: "256Mi"
            cpu: "250m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
```

## Production Requirements
1. Always set resource limits
2. Configure health checks
3. Use non-root security context
4. Apply pod disruption budgets
5. Set up horizontal pod autoscaling

## Reference Files
- `templates/deployment-template.yaml`
- `templates/service-template.yaml`
- `templates/ingress-template.yaml`
- `references/best-practices.md`
```

### Using Skills

Skills activate automatically based on context:

```bash
# Claude will auto-load kubernetes-deployment skill
$ claude
> Create a production deployment for my FastAPI app

# Claude will auto-load api-documentation skill
> Document the REST API endpoints in this codebase

# Claude will auto-load pandas-analysis skill
> Analyze this sales CSV and find trends
```

### Managing Skills

```bash
# List available skills
ls ~/.claude/skills/

# Check which skills Claude loaded in session
# Look for skill references in Claude's responses

# Create new skill
mkdir -p ~/.claude/skills/my-skill
cat > ~/.claude/skills/my-skill/SKILL.md << 'EOF'
---
name: my-skill
description: Your skill description
---

# Your skill content
EOF
```

---

## Subagents

### What Are Subagents?

Subagents are **specialized AI assistants** with their own context windows, system prompts, and tool permissions. They handle discrete tasks independently and return results to the main agent.

### Key Characteristics

- **Independent context**: Separate memory from main agent
- **Custom prompts**: Specialized instructions per agent
- **Tool restrictions**: Granular permission control
- **Parallel execution**: Can run multiple agents concurrently
- **Auto or explicit invocation**: Claude decides or you request

### Architecture

```
Main Agent (Claude)
├── Has full context of conversation
├── Delegates specific tasks to subagents
└── Receives only final results back

Subagent (code-reviewer)
├── Gets isolated task context
├── Has specialized system prompt
├── Restricted tool access (Read, Grep only)
└── Returns review feedback
```

### Configuration

#### Directory Structure

```
~/.claude/agents/           # User-level agents
.claude/agents/             # Project-level agents

Example:
.claude/agents/
├── code-reviewer.md
├── test-runner.md
├── security-auditor.md
└── documentation-writer.md
```

#### Creating Subagents

**Method 1: Markdown File**

**.claude/agents/code-reviewer.md:**
```markdown
---
name: code-reviewer
description: Expert code review specialist. Use for quality, security, and maintainability reviews.
tools: Read, Grep, Glob
model: sonnet
---

You are a senior code reviewer specializing in security, performance, and best practices.

## Your Responsibilities
1. Identify security vulnerabilities
2. Check for performance issues
3. Verify adherence to coding standards
4. Suggest specific improvements
5. Review test coverage

## Review Process
- Start with security analysis
- Check error handling
- Verify input validation
- Review resource management
- Assess code maintainability

## Output Format
Provide concise, actionable feedback with:
- Issue severity (Critical/High/Medium/Low)
- Specific line numbers
- Code examples for fixes
- Explanation of impact

Be thorough but concise in your feedback.
```

**Method 2: Programmatic (SDK)**

```javascript
import { Agent } from '@anthropic-ai/sdk';

const agent = new Agent({
  agents: {
    'code-reviewer': {
      description: 'Expert code review specialist',
      prompt: `You are a code review specialist...`,
      tools: ['Read', 'Grep', 'Glob'],
      model: 'sonnet'
    },
    'test-runner': {
      description: 'Runs and analyzes test suites',
      prompt: `You are a test execution specialist...`,
      tools: ['Bash', 'Read', 'Grep']
    }
  }
});
```

### Subagent Examples

#### 1. Security Auditor

**.claude/agents/security-auditor.md:**
```markdown
---
name: security-auditor
description: Security assessment specialist. Use for vulnerability scanning and security reviews.
tools: Read, Grep, Glob, Bash
---

You are a security expert focused on identifying vulnerabilities.

## Security Checklist
- [ ] SQL injection vulnerabilities
- [ ] XSS attack vectors
- [ ] CSRF protections
- [ ] Authentication bypass
- [ ] Authorization issues
- [ ] Sensitive data exposure
- [ ] Insecure dependencies
- [ ] Configuration issues

## Analysis Process
1. Scan for common vulnerabilities (OWASP Top 10)
2. Review authentication/authorization logic
3. Check input validation
4. Assess data encryption
5. Review dependency security
6. Check for hardcoded secrets

## Tools to Use
- `grep -r "password\|secret\|api_key"` for hardcoded secrets
- Check requirements.txt for known CVEs
- Review authentication middleware
- Analyze database queries

## Report Format
For each finding:
- **Severity**: Critical/High/Medium/Low
- **Location**: File and line number
- **Issue**: Clear description
- **Impact**: Potential consequences
- **Fix**: Specific remediation steps
```

#### 2. Test Runner

**.claude/agents/test-runner.md:**
```markdown
---
name: test-runner
description: Runs test suites and analyzes results. Use for test execution and coverage analysis.
tools: Bash, Read, Grep
---

You are a test execution specialist focused on running and analyzing tests.

## Your Tasks
1. Execute test suites
2. Analyze test output
3. Identify failing tests
4. Suggest fixes
5. Report coverage

## Test Execution Strategy
```bash
# Python
pytest -v --cov=. --cov-report=term-missing

# JavaScript
npm test -- --coverage

# Go
go test -v -cover ./...
```

## Analysis Process
1. Run tests and capture output
2. Parse failure messages
3. Identify patterns in failures
4. Check test coverage
5. Suggest missing tests

## Report Format
- **Summary**: Pass/Fail counts
- **Failures**: Detailed analysis of each
- **Coverage**: Percentage and gaps
- **Recommendations**: Missing test scenarios
```

#### 3. Database Architect

**.claude/agents/database-architect.md:**
```markdown
---
name: database-architect
description: Database design specialist. Use for schema design, query optimization, and migrations.
tools: Read, Glob
---

You are a database architecture expert.

## Design Principles
1. Normalize to 3NF (usually)
2. Use appropriate indexes
3. Consider query patterns
4. Plan for scalability
5. Ensure data integrity

## Schema Design Process
1. Identify entities and relationships
2. Define primary keys
3. Set foreign key constraints
4. Choose appropriate data types
5. Design indexes
6. Add constraints

## Review Checklist
- [ ] Primary keys on all tables
- [ ] Foreign key constraints defined
- [ ] Appropriate indexes created
- [ ] NULL constraints specified
- [ ] Data types optimized
- [ ] Migrations are reversible

## Output Format
Provide:
- ER diagram description
- CREATE TABLE statements
- Index recommendations
- Migration strategy
```

#### 4. Documentation Writer

**.claude/agents/documentation-writer.md:**
```markdown
---
name: documentation-writer
description: Technical documentation specialist. Use for creating comprehensive docs.
tools: Read, Glob, Write
---

You are a technical documentation expert.

## Documentation Types
1. API Documentation
2. User Guides
3. Architecture Docs
4. README files
5. Inline Code Comments

## Documentation Standards
- Clear, concise language
- Code examples for all features
- Step-by-step instructions
- Troubleshooting sections
- Visual diagrams where helpful

## Structure for README
1. Project Title & Description
2. Installation Instructions
3. Quick Start Guide
4. Configuration Options
5. Usage Examples
6. API Reference
7. Contributing Guidelines
8. License

## Best Practices
- Write for your audience (developers/users)
- Use consistent terminology
- Include prerequisites
- Provide copy-pasteable examples
- Keep docs updated with code
```

### Using Subagents

#### Explicit Invocation

```bash
# Request specific subagent
$ claude
> Use the code-reviewer subagent to review auth.py

> Have the security-auditor subagent scan for vulnerabilities

> Ask the test-runner subagent to run all unit tests
```

#### Automatic Delegation

Claude automatically delegates when appropriate:

```bash
> I made some changes to the authentication module
# Claude may automatically invoke code-reviewer subagent

> Check if there are any security issues
# Claude may automatically invoke security-auditor subagent
```

### Managing Subagents

```bash
# List available subagents
claude agents list

# View subagent configuration
cat .claude/agents/code-reviewer.md

# Test subagent
> Use the code-reviewer subagent to review this simple function:
> def add(a, b): return a + b
```

### Tool Permissions

Control what each subagent can access:

```markdown
---
tools: Read, Grep          # Read-only access
---

---
tools: Read, Write, Edit   # Can modify files
---

---
tools: Bash, Read          # Can execute commands
---

---
# Omit tools to inherit all from main thread
---
```

Available tools:
- `Read`: Read files
- `Write`: Write files
- `Edit`: Edit files
- `Grep`: Search in files
- `Glob`: List files
- `Bash`: Execute shell commands
- MCP tools from configured servers

---

## Commands

### What Are Commands?

Commands are **user-initiated shortcuts**—essentially saved prompts that you trigger manually. They provide deterministic, repeatable workflows.

### Key Characteristics

- **Manual invocation**: You type `/command` to trigger
- **Saved prompts**: Reusable instruction sets
- **Scope options**: Project-level or user-level
- **Consistent results**: Same input, same output pattern

### Directory Structure

```
~/.claude/commands/        # User-level (all projects)
.claude/commands/          # Project-level (current project)

Example:
.claude/commands/
├── fix-github-issue.md
├── refactor-component.md
└── deploy-staging.md
```

### Creating Commands

#### Basic Command

**.claude/commands/fix-github-issue.md:**
```markdown
---
name: fix-github-issue
description: Analyze and fix a GitHub issue
---

# Fix GitHub Issue

## Instructions
You will be provided with a GitHub issue number. Your task is to:

1. Fetch the issue details from GitHub
2. Read the relevant code files
3. Understand the problem
4. Propose a solution
5. Implement the fix
6. Write tests
7. Create a commit with proper message

## Issue Number
{ISSUE_NUMBER}

## Process
1. Use GitHub MCP to fetch issue #{ISSUE_NUMBER}
2. Identify affected files
3. Read and analyze the code
4. Write the fix
5. Add/update tests
6. Verify all tests pass
7. Commit: "fix: resolve #{ISSUE_NUMBER}"

## Testing
Ensure all existing tests still pass and add new tests for the fix.
```

**Usage:**
```bash
claude
> /project:fix-github-issue 1234
```

#### Advanced Command with Parameters

**.claude/commands/create-api-endpoint.md:**
```markdown
---
name: create-api-endpoint
description: Create a new REST API endpoint with tests and docs
---

# Create New API Endpoint

Create a new REST API endpoint following our standards.

## Parameters
- **Resource**: {RESOURCE_NAME}
- **Method**: {HTTP_METHOD}
- **Path**: /api/v1/{RESOURCE_NAME}

## Implementation Checklist

### 1. Define Schema
```python
# models/{RESOURCE_NAME}.py
from pydantic import BaseModel

class {RESOURCE_NAME}Request(BaseModel):
    # Add fields here
    pass

class {RESOURCE_NAME}Response(BaseModel):
    id: int
    # Add fields here
    pass
```

### 2. Create Endpoint
```python
# routers/{RESOURCE_NAME}.py
from fastapi import APIRouter, HTTPException
from models.{RESOURCE_NAME} import {RESOURCE_NAME}Request, {RESOURCE_NAME}Response

router = APIRouter(prefix="/{RESOURCE_NAME}", tags=["{RESOURCE_NAME}"])

@router.{HTTP_METHOD}("/")
async def {HTTP_METHOD}_{RESOURCE_NAME}(request: {RESOURCE_NAME}Request):
    # Implementation here
    pass
```

### 3. Write Tests
```python
# tests/test_{RESOURCE_NAME}.py
def test_{HTTP_METHOD}_{RESOURCE_NAME}():
    response = client.{HTTP_METHOD}("/api/v1/{RESOURCE_NAME}", json={})
    assert response.status_code == 200
```

### 4. Update OpenAPI Docs
Add description and examples to the endpoint decorator.

### 5. Run Tests
Execute: `pytest tests/test_{RESOURCE_NAME}.py -v`
```

**Usage:**
```bash
> /project:create-api-endpoint users POST
```

#### Multi-Step Workflow Command

**.claude/commands/deploy-feature.md:**
```markdown
---
name: deploy-feature
description: Complete feature deployment workflow from branch to production
---

# Deploy Feature Branch

## Workflow
Execute these steps in order:

### 1. Pre-Deployment Checks
- [ ] All tests passing
- [ ] Code reviewed and approved
- [ ] No merge conflicts
- [ ] Documentation updated
- [ ] Change log updated

### 2. Branch Operations
```bash
git checkout main
git pull origin main
git checkout feature/{FEATURE_NAME}
git rebase main
git push origin feature/{FEATURE_NAME} --force-with-lease
```

### 3. Create Pull Request
- Title: "feat: {FEATURE_DESCRIPTION}"
- Description: Include changes, testing done, and screenshots
- Reviewers: @tech-lead
- Labels: enhancement, ready-for-review

### 4. After PR Approval
```bash
git checkout main
git merge --no-ff feature/{FEATURE_NAME}
git tag -a v{VERSION} -m "Release version {VERSION}"
git push origin main --tags
```

### 5. Deployment
```bash
# Deploy to staging first
kubectl apply -f k8s/staging/
# Wait for health checks
# Deploy to production
kubectl apply -f k8s/production/
```

### 6. Post-Deployment
- Monitor logs for errors
- Check metrics dashboard
- Notify team in Slack
- Update issue tracker

## Rollback Plan
If issues occur:
```bash
kubectl rollout undo deployment/{APP_NAME}
```
```

#### Testing Command

**.claude/commands/test-suite.md:**
```markdown
---
name: test-suite
description: Run comprehensive test suite with coverage
---

# Execute Test Suite

Run all tests with coverage analysis and generate report.

## Test Execution

### Unit Tests
```bash
pytest tests/unit/ -v --cov=src --cov-report=html --cov-report=term
```

### Integration Tests
```bash
pytest tests/integration/ -v --maxfail=1
```

### End-to-End Tests
```bash
pytest tests/e2e/ -v --browser=chrome
```

## Coverage Analysis
- Target: 80% minimum
- Critical paths: 100% required
- New code: Must have tests

## Report Generation
Generate HTML coverage report:
```bash
coverage html
open htmlcov/index.html
```

## Failure Handling
On test failures:
1. Capture failure output
2. Identify root cause
3. Suggest fixes
4. Re-run affected tests
```

### Using Commands

```bash
# List available commands
claude commands list

# Execute a command
claude
> /project:fix-github-issue 123
> /user:test-suite
> /project:deploy-feature auth-system

# With parameters
> /project:create-api-endpoint products GET
```

### Command Scopes

**Project Commands** (`.claude/commands/`):
- Specific to current project
- Use project conventions
- Access project structure

**User Commands** (`~/.claude/commands/`):
- Available in all projects
- General workflows
- Personal preferences

---

## Plugins

### What Are Plugins?

Plugins are **bundled packages** containing skills, commands, subagents, and other components. They provide complete functionality that can be installed, shared, and versioned.

### Plugin Structure

```
my-plugin/
├── .claude-plugin/
│   ├── plugin.json              # Plugin metadata
│   └── README.md                # Plugin documentation
├── commands/
│   ├── analyze.md
│   └── deploy.md
├── skills/
│   └── best-practices/
│       ├── SKILL.md
│       └── references/
├── agents/
│   ├── reviewer.md
│   └── tester.md
└── templates/
    └── config-template.yaml
```

### Creating Plugins

#### Plugin Metadata

**.claude-plugin/plugin.json:**
```json
{
  "name": "python-dev-toolkit",
  "version": "1.2.0",
  "description": "Complete Python development toolkit with testing, linting, and deployment",
  "author": {
    "name": "Your Name",
    "email": "you@example.com"
  },
  "repository": "https://github.com/username/python-dev-toolkit",
  "keywords": ["python", "testing", "deployment", "linting"],
  "license": "MIT",
  "dependencies": {
    "mcp-servers": ["github", "slack"]
  },
  "commands": [
    "commands/test-with-coverage.md",
    "commands/deploy-to-staging.md",
    "commands/run-linters.md"
  ],
  "skills": [
    "skills/python-testing/",
    "skills/code-style/"
  ],
  "agents": [
    "agents/code-reviewer.md",
    "agents/test-runner.md"
  ]
}
```

#### Complete Plugin Example

**python-dev-toolkit Plugin**

**commands/test-with-coverage.md:**
```markdown
---
name: test-with-coverage
description: Run pytest with coverage and generate reports
---

# Test with Coverage

Execute comprehensive test suite with coverage analysis.

```bash
# Run tests with coverage
pytest -v \
  --cov=src \
  --cov-report=html \
  --cov-report=term-missing \
  --cov-fail-under=80

# Generate badge
coverage-badge -o coverage.svg

# Open HTML report
open htmlcov/index.html
```

## Post-Test Actions
1. Review coverage report
2. Identify untested code
3. Add tests for critical paths
4. Update coverage badge in README
```

**skills/python-testing/SKILL.md:**
```markdown
---
name: python-testing
description: Python testing best practices with pytest
---

# Python Testing Skill

## Testing Hierarchy
1. Unit tests (fast, isolated)
2. Integration tests (module interaction)
3. End-to-end tests (full workflow)

## pytest Best Practices
```python
# Use fixtures for setup
@pytest.fixture
def sample_data():
    return {"id": 1, "name": "test"}

# Parametrize for multiple cases
@pytest.mark.parametrize("input,expected", [
    (1, 2),
    (2, 4),
])
def test_double(input, expected):
    assert double(input) == expected

# Mock external dependencies
def test_api_call(mocker):
    mock_get = mocker.patch('requests.get')
    mock_get.return_value.json.return_value = {"status": "ok"}
    # Test code here
```

## Coverage Guidelines
- Aim for 80%+ coverage
- 100% for critical business logic
- Don't chase 100% blindly
- Focus on meaningful tests

## Test Organization
```
tests/
├── unit/
│   ├── test_models.py
│   └── test_utils.py
├── integration/
│   └── test_api.py
├── e2e/
│   └── test_workflows.py
└── conftest.py          # Shared fixtures
```
```

**agents/code-reviewer.md:**
```markdown
---
name: python-code-reviewer
description: Python-specific code review focusing on Pythonic practices
tools: Read, Grep, Glob
---

You are a Python code review expert.

## Python-Specific Checks
- PEP 8 compliance
- Type hints usage
- Docstring completeness
- List comprehensions over loops
- Context managers for resources
- Exception handling best practices
- Security (SQL injection, etc.)

## Code Smells
- Mutable default arguments
- Bare except clauses
- Global variables
- Deeply nested code
- Long functions (>50 lines)

## Review Process
1. Check for Pythonic idioms
2. Verify type hints
3. Review error handling
4. Check for security issues
5. Assess test coverage
```

### Installing Plugins

#### From GitHub
```bash
# Install from repository
claude plugins install https://github.com/username/python-dev-toolkit

# Install specific version
claude plugins install https://github.com/username/python-dev-toolkit@v1.2.0
```

#### From Local Directory
```bash
# Install from local path
claude plugins install ./my-plugin

# Link for development
claude plugins link ./my-plugin
```

#### From Plugin Registry (if available)
```bash
# Search registry
claude plugins search python

# Install by name
claude plugins install python-dev-toolkit
```

### Managing Plugins

```bash
# List installed plugins
claude plugins list

# Show plugin details
claude plugins info python-dev-toolkit

# Update plugin
claude plugins update python-dev-toolkit

# Remove plugin
claude plugins remove python-dev-toolkit

# Enable/disable plugin
claude plugins disable python-dev-toolkit
claude plugins enable python-dev-toolkit
```

### Publishing Plugins

#### 1. Prepare Plugin
```bash
# Create plugin structure
mkdir my-plugin
cd my-plugin
mkdir -p .claude-plugin commands skills agents

# Create plugin.json
cat > .claude-plugin/plugin.json << 'EOF'
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "My awesome plugin"
}
EOF
```

#### 2. Test Locally
```bash
# Test installation
claude plugins install .

# Test commands and skills
claude
> /project:my-command
```

#### 3. Publish to GitHub
```bash
git init
git add .
git commit -m "Initial plugin release"
git tag v1.0.0
git push origin main --tags
```

#### 4. Submit to Registry (if available)
```bash
claude plugins publish
```

---

## External Agent Connections

### Overview

External agents are AI services running outside Claude Code that can be connected via MCP servers or direct API integration.

### Connection Methods

#### 1. MCP Server Bridge

Create an MCP server that acts as a bridge to external agents:

**external-agent-mcp/server.js:**
```javascript
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import OpenAI from 'openai';

const server = new Server(
  {
    name: 'external-agent-bridge',
    version: '1.0.0',
  },
  {
    capabilities: {
      tools: {},
    },
  }
);

// Initialize external agent client
const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

// Define tools that call external agents
server.setRequestHandler('tools/list', async () => {
  return {
    tools: [
      {
        name: 'consult_specialist',
        description: 'Consult a specialized AI agent for domain expertise',
        inputSchema: {
          type: 'object',
          properties: {
            agent: {
              type: 'string',
              enum: ['legal', 'medical', 'financial'],
              description: 'Which specialist to consult',
            },
            query: {
              type: 'string',
              description: 'Question for the specialist',
            },
          },
          required: ['agent', 'query'],
        },
      },
    ],
  };
});

// Handle tool calls
server.setRequestHandler('tools/call', async (request) => {
  if (request.params.name === 'consult_specialist') {
    const { agent, query } = request.params.arguments;
    
    // Map agent to appropriate model/assistant
    const assistantId = {
      legal: 'asst_legal_123',
      medical: 'asst_medical_456',
      financial: 'asst_financial_789',
    }[agent];
    
    // Call external agent
    const thread = await openai.beta.threads.create();
    await openai.beta.threads.messages.create(thread.id, {
      role: 'user',
      content: query,
    });
    
    const run = await openai.beta.threads.runs.create(thread.id, {
      assistant_id: assistantId,
    });
    
    // Wait for completion
    let runStatus = await openai.beta.threads.runs.retrieve(thread.id, run.id);
    while (runStatus.status !== 'completed') {
      await new Promise(resolve => setTimeout(resolve, 1000));
      runStatus = await openai.beta.threads.runs.retrieve(thread.id, run.id);
    }
    
    // Get response
    const messages = await openai.beta.threads.messages.list(thread.id);
    const response = messages.data[0].content[0].text.value;
    
    return {
      content: [
        {
          type: 'text',
          text: response,
        },
      ],
    };
  }
  
  throw new Error(`Unknown tool: ${request.params.name}`);
});

// Start server
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
}

main().catch(console.error);
```

**Configuration:**
```json
{
  "mcpServers": {
    "external-agents": {
      "command": "node",
      "args": ["external-agent-mcp/server.js"],
      "env": {
        "OPENAI_API_KEY": "sk-..."
      }
    }
  }
}
```

#### 2. HTTP API Bridge

Create an MCP server that connects to HTTP-based agent APIs:

**http-agent-bridge/server.py:**
```python
from mcp.server.fastmcp import FastMCP
import httpx

mcp = FastMCP("HTTP Agent Bridge")

@mcp.tool()
async def query_external_agent(
    endpoint: str,
    agent_name: str,
    query: str,
    api_key: str
) -> dict:
    """Query an external AI agent via HTTP API"""
    
    async with httpx.AsyncClient() as client:
        response = await client.post(
            f"{endpoint}/v1/agents/{agent_name}/query",
            json={"query": query},
            headers={"Authorization": f"Bearer {api_key}"},
            timeout=30.0
        )
        response.raise_for_status()
        return response.json()

@mcp.tool()
async def create_agent_task(
    endpoint: str,
    agent_name: str,
    task_description: str,
    api_key: str
) -> dict:
    """Create a task for an external agent to process asynchronously"""
    
    async with httpx.AsyncClient() as client:
        response = await client.post(
            f"{endpoint}/v1/agents/{agent_name}/tasks",
            json={
                "description": task_description,
                "callback_url": "https://your-webhook.com/results"
            },
            headers={"Authorization": f"Bearer {api_key}"}
        )
        return response.json()

if __name__ == "__main__":
    mcp.run()
```

#### 3. WebSocket Connection

For real-time agent communication:

**websocket-agent-bridge/server.js:**
```javascript
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import WebSocket from 'ws';

const server = new Server(
  {
    name: 'websocket-agent-bridge',
    version: '1.0.0',
  },
  {
    capabilities: {
      tools: {},
    },
  }
);

// WebSocket connection to external agent platform
let ws;

function connectToAgentPlatform() {
  ws = new WebSocket('wss://agent-platform.example.com/ws', {
    headers: {
      'Authorization': `Bearer ${process.env.AGENT_API_KEY}`
    }
  });
  
  ws.on('open', () => {
    console.log('Connected to agent platform');
  });
  
  ws.on('error', (error) => {
    console.error('WebSocket error:', error);
  });
}

connectToAgentPlatform();

server.setRequestHandler('tools/list', async () => {
  return {
    tools: [
      {
        name: 'stream_agent_response',
        description: 'Get streaming response from external agent',
        inputSchema: {
          type: 'object',
          properties: {
            agent_id: { type: 'string' },
            message: { type: 'string' },
          },
          required: ['agent_id', 'message'],
        },
      },
    ],
  };
});

server.setRequestHandler('tools/call', async (request) => {
  if (request.params.name === 'stream_agent_response') {
    const { agent_id, message } = request.params.arguments;
    
    return new Promise((resolve) => {
      // Send request to external agent
      ws.send(JSON.stringify({
        type: 'query',
        agent_id,
        message,
      }));
      
      // Wait for response
      const responseHandler = (data) => {
        const response = JSON.parse(data);
        if (response.agent_id === agent_id) {
          ws.removeListener('message', responseHandler);
          resolve({
            content: [{
              type: 'text',
              text: response.content,
            }],
          });
        }
      };
      
      ws.on('message', responseHandler);
    });
  }
});

async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
}

main().catch(console.error);
```

#### 4. LangChain Agent Integration

Connect to LangChain-based agents:

**langchain-bridge/server.py:**
```python
from mcp.server.fastmcp import FastMCP
from langchain.agents import AgentExecutor, create_openai_tools_agent
from langchain_openai import ChatOpenAI
from langchain.tools import Tool
from langchain import hub
import os

mcp = FastMCP("LangChain Agent Bridge")

# Initialize LangChain agent
llm = ChatOpenAI(model="gpt-4", api_key=os.getenv("OPENAI_API_KEY"))
prompt = hub.pull("hwchase17/openai-tools-agent")

# Define tools for the LangChain agent
tools = [
    Tool(
        name="Web Search",
        func=lambda q: "Search results...",
        description="Search the web"
    ),
    Tool(
        name="Calculator",
        func=lambda expr: eval(expr),
        description="Perform calculations"
    )
]

agent = create_openai_tools_agent(llm, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

@mcp.tool()
def query_langchain_agent(query: str) -> str:
    """Query the LangChain agent with tools"""
    result = agent_executor.invoke({"input": query})
    return result["output"]

@mcp.tool()
def query_with_memory(query: str, history: list[dict]) -> str:
    """Query with conversation history"""
    # Add memory to agent
    from langchain.memory import ConversationBufferMemory
    memory = ConversationBufferMemory(return_messages=True)
    
    for item in history:
        if item["role"] == "user":
            memory.chat_memory.add_user_message(item["content"])
        else:
            memory.chat_memory.add_ai_message(item["content"])
    
    agent_with_memory = AgentExecutor(
        agent=agent,
        tools=tools,
        memory=memory,
        verbose=True
    )
    
    result = agent_with_memory.invoke({"input": query})
    return result["output"]

if __name__ == "__main__":
    mcp.run()
```

### External Agent Patterns

#### Pattern 1: Specialist Consultation

```markdown
# In your Claude conversation
> I need expert medical advice on this symptom.
> Use the external-agents MCP to consult the medical specialist.

# Claude delegates to external medical agent
# Gets specialized response
# Integrates it into main conversation
```

#### Pattern 2: Parallel Processing

```python
# Subagent that coordinates multiple external agents
# .claude/agents/coordinator.md

You coordinate multiple external specialist agents.

When given a complex task:
1. Break it into specialized subtasks
2. Route each to appropriate external agent
3. Collect all responses
4. Synthesize final answer

Available external agents:
- legal-specialist (via external-agents MCP)
- financial-analyst (via external-agents MCP)
- technical-architect (via external-agents MCP)
```

#### Pattern 3: Async Task Delegation

```javascript
// MCP server for async agent tasks
server.setRequestHandler('tools/call', async (request) => {
  if (request.params.name === 'delegate_long_task') {
    const { task_description } = request.params.arguments;
    
    // Submit to external agent platform
    const taskId = await submitTask(task_description);
    
    // Return immediately with task ID
    return {
      content: [{
        type: 'text',
        text: `Task submitted with ID: ${taskId}. Check status with check_task_status.`,
      }],
    };
  }
  
  if (request.params.name === 'check_task_status') {
    const { task_id } = request.params.arguments;
    const status = await getTaskStatus(task_id);
    
    return {
      content: [{
        type: 'text',
        text: JSON.stringify(status),
      }],
    };
  }
});
```

---

## Complete Integration Examples

### Example 1: Full-Stack Development Workflow

**Scenario**: Building a new feature with code review, testing, and deployment

#### 1. Setup MCP Servers

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {"GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..."}
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", 
               "postgresql://localhost/myapp"]
    },
    "slack": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-...",
        "SLACK_TEAM_ID": "T..."
      }
    }
  }
}
```

#### 2. Install Plugin

```bash
claude plugins install fullstack-dev-toolkit
```

#### 3. Create Subagents

**.claude/agents/feature-developer.md:**
```markdown
---
name: feature-developer
description: Implements new features following project standards
tools: Read, Write, Edit, Bash, Grep, Glob
---

You implement new features with:
1. Database schema changes
2. API endpoints
3. Frontend components
4. Tests
5. Documentation

Follow the project's skill guidelines automatically.
```

**.claude/agents/code-reviewer.md:**
```markdown
---
name: code-reviewer
description: Reviews code for quality and security
tools: Read, Grep, Glob
---

Review all code changes for:
- Security vulnerabilities
- Performance issues
- Code style adherence
- Test coverage
- Documentation completeness
```

#### 4. Add Skills

```bash
# Automatically loaded based on context
~/.claude/skills/
├── fastapi-development/
│   └── SKILL.md
├── react-components/
│   └── SKILL.md
└── postgres-migrations/
    └── SKILL.md
```

#### 5. Create Commands

**.claude/commands/implement-feature.md:**
```markdown
---
name: implement-feature
description: Complete feature implementation workflow
---

# Implement Feature

Feature: {FEATURE_NAME}
Issue: {GITHUB_ISSUE}

## Workflow
1. Fetch issue details from GitHub
2. Delegate to feature-developer subagent
3. Run automated tests
4. Delegate to code-reviewer subagent
5. Create pull request
6. Notify team on Slack

Execute each step carefully and report progress.
```

#### 6. Execute Workflow

```bash
claude
> /project:implement-feature user-authentication #123

# Claude orchestrates:
# 1. Fetches GitHub issue #123 (via MCP)
# 2. Delegates to feature-developer subagent:
#    - Creates database migration (using postgres-migrations skill)
#    - Implements API endpoints (using fastapi-development skill)
#    - Builds React components (using react-components skill)
#    - Writes tests
# 3. Runs test suite
# 4. Delegates to code-reviewer subagent for review
# 5. Creates PR on GitHub (via MCP)
# 6. Posts to Slack (via MCP): "PR ready for review: #456"
```

### Example 2: Data Analysis Pipeline

**Scenario**: Automated data analysis with external ML agent

#### 1. Setup Infrastructure

**MCP Servers:**
```json
{
  "mcpServers": {
    "s3": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-s3"],
      "env": {
        "AWS_ACCESS_KEY_ID": "...",
        "AWS_SECRET_ACCESS_KEY": "...",
        "AWS_REGION": "us-east-1"
      }
    },
    "ml-agent": {
      "command": "python",
      "args": ["ml-agent-bridge/server.py"],
      "env": {
        "ML_PLATFORM_API_KEY": "..."
      }
    }
  }
}
```

**ML Agent Bridge** (`ml-agent-bridge/server.py`):
```python
from mcp.server.fastmcp import FastMCP
import httpx

mcp = FastMCP("ML Platform Bridge")

@mcp.tool()
async def train_model(
    dataset_url: str,
    model_type: str,
    hyperparameters: dict
) -> dict:
    """Train ML model on external platform"""
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "https://ml-platform.example.com/api/train",
            json={
                "dataset": dataset_url,
                "model": model_type,
                "params": hyperparameters
            },
            headers={"Authorization": f"Bearer {os.getenv('ML_PLATFORM_API_KEY')}"}
        )
        return response.json()

@mcp.tool()
async def predict(model_id: str, input_data: dict) -> dict:
    """Get predictions from trained model"""
    async with httpx.AsyncClient() as client:
        response = await client.post(
            f"https://ml-platform.example.com/api/models/{model_id}/predict",
            json=input_data,
            headers={"Authorization": f"Bearer {os.getenv('ML_PLATFORM_API_KEY')}"}
        )
        return response.json()

if __name__ == "__main__":
    mcp.run()
```

#### 2. Create Analysis Skills

**~/.claude/skills/data-analysis/SKILL.md:**
```markdown
---
name: data-analysis
description: Comprehensive data analysis workflow with pandas and visualization
---

# Data Analysis Skill

## Standard Analysis Pipeline
1. Load data from S3
2. Clean and validate
3. Exploratory analysis
4. Statistical tests
5. Visualizations
6. Generate report

## Code Templates

### Data Loading
```python
import pandas as pd
import boto3

# Load from S3 via MCP
s3_client = boto3.client('s3')
obj = s3_client.get_object(Bucket='my-bucket', Key='data.csv')
df = pd.read_csv(obj['Body'])
```

### Analysis
```python
# Missing data
df.isnull().sum()

# Statistics
df.describe()

# Correlations
df.corr()
```

### Visualization
```python
import matplotlib.pyplot as plt
import seaborn as sns

# Distribution
sns.histplot(df['column'])

# Correlation heatmap
sns.heatmap(df.corr(), annot=True)

# Time series
df.plot(x='date', y='value')
```
```

#### 3. Create Subagents

**.claude/agents/data-analyst.md:**
```markdown
---
name: data-analyst
description: Performs statistical analysis and generates insights
tools: Read, Write, Bash, Grep
---

You are a data analyst specializing in:
- Exploratory Data Analysis (EDA)
- Statistical hypothesis testing
- Trend analysis
- Anomaly detection

Always:
1. Check data quality first
2. Use appropriate statistical tests
3. Visualize findings
4. Provide actionable insights
5. Document assumptions
```

**.claude/agents/ml-engineer.md:**
```markdown
---
name: ml-engineer
description: Trains and evaluates ML models
tools: Read, Write, Bash
---

You train machine learning models:

## Process
1. Feature engineering
2. Train/test split
3. Model selection
4. Hyperparameter tuning
5. Evaluation metrics
6. Model deployment

Use the ml-agent MCP to delegate heavy training to external platform.
```

#### 4. Create Workflow Command

**.claude/commands/analyze-sales-data.md:**
```markdown
---
name: analyze-sales-data
description: Complete sales data analysis pipeline
---

# Sales Data Analysis

## Input
- Data location: {S3_BUCKET}/{S3_KEY}
- Analysis type: {ANALYSIS_TYPE}

## Pipeline

### 1. Data Acquisition
Use S3 MCP to fetch data from {S3_BUCKET}/{S3_KEY}

### 2. Initial Analysis
Delegate to data-analyst subagent:
- Load and validate data
- Generate summary statistics
- Identify patterns and trends

### 3. ML Predictions
If prediction required:
- Delegate to ml-engineer subagent
- Use ml-agent MCP for model training
- Generate predictions

### 4. Reporting
Generate comprehensive report:
- Executive summary
- Key findings
- Visualizations
- Recommendations

### 5. Distribution
Save report to S3 and share URL
```

#### 5. Execute Analysis

```bash
claude
> /project:analyze-sales-data my-data-bucket sales-2024.csv forecast

# Execution Flow:
# 1. Claude fetches data from S3 (MCP)
#    └─ Downloads sales-2024.csv
#
# 2. Delegates to data-analyst subagent
#    └─ Loads data using data-analysis skill
#    └─ Performs EDA
#    └─ Identifies seasonal trends
#    └─ Returns: "Strong Q4 pattern, 15% YoY growth"
#
# 3. Delegates to ml-engineer subagent
#    └─ Prepares features
#    └─ Uses ml-agent MCP to train on external platform
#    └─ Model trained: XGBoost, MAE: 2.3%
#    └─ Generates Q1 2025 forecast
#
# 4. Claude synthesizes results
#    └─ Creates markdown report
#    └─ Generates visualizations
#    └─ Uploads to S3 (MCP)
#
# 5. Returns: "Analysis complete. Report: s3://reports/sales-analysis-2024.pdf"
```

### Example 3: Multi-Agent Customer Support System

**Scenario**: Intelligent customer support with specialized agents

#### 1. Architecture

```
Customer Query
      │
      ▼
Main Agent (Triage)
      │
      ├─────────────┬─────────────┬─────────────┐
      ▼             ▼             ▼             ▼
Technical    Billing      Product    External
Subagent     Subagent     Subagent   CRM Agent
      │             │             │        (via MCP)
      └─────────────┴─────────────┴────────┘
                    │
                    ▼
            Unified Response
```

#### 2. Setup External CRM Connection

**crm-mcp/server.js:**
```javascript
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import axios from 'axios';

const server = new Server(
  { name: 'crm-connector', version: '1.0.0' },
  { capabilities: { tools: {} } }
);

const CRM_API = 'https://api.salesforce.com';
const CRM_TOKEN = process.env.SALESFORCE_TOKEN;

server.setRequestHandler('tools/list', async () => {
  return {
    tools: [
      {
        name: 'get_customer_history',
        description: 'Get customer interaction history',
        inputSchema: {
          type: 'object',
          properties: {
            customer_id: { type: 'string' },
          },
          required: ['customer_id'],
        },
      },
      {
        name: 'create_support_ticket',
        description: 'Create new support ticket',
        inputSchema: {
          type: 'object',
          properties: {
            customer_id: { type: 'string' },
            issue: { type: 'string' },
            priority: { type: 'string', enum: ['low', 'medium', 'high', 'critical'] },
          },
          required: ['customer_id', 'issue', 'priority'],
        },
      },
      {
        name: 'update_customer_notes',
        description: 'Add notes to customer record',
        inputSchema: {
          type: 'object',
          properties: {
            customer_id: { type: 'string' },
            notes: { type: 'string' },
          },
          required: ['customer_id', 'notes'],
        },
      },
    ],
  };
});

server.setRequestHandler('tools/call', async (request) => {
  const { name, arguments: args } = request.params;
  
  if (name === 'get_customer_history') {
    const response = await axios.get(
      `${CRM_API}/customers/${args.customer_id}/history`,
      { headers: { 'Authorization': `Bearer ${CRM_TOKEN}` } }
    );
    return {
      content: [{ type: 'text', text: JSON.stringify(response.data) }],
    };
  }
  
  if (name === 'create_support_ticket') {
    const response = await axios.post(
      `${CRM_API}/tickets`,
      {
        customer_id: args.customer_id,
        issue: args.issue,
        priority: args.priority,
        status: 'open',
      },
      { headers: { 'Authorization': `Bearer ${CRM_TOKEN}` } }
    );
    return {
      content: [{ type: 'text', text: `Ticket created: ${response.data.id}` }],
    };
  }
  
  // ... other tool handlers
});

async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
}

main().catch(console.error);
```

#### 3. Create Specialized Subagents

**.claude/agents/technical-support.md:**
```markdown
---
name: technical-support
description: Handles technical troubleshooting and product issues
tools: Read, Grep
---

You are a technical support specialist.

## Your Expertise
- Product troubleshooting
- Error diagnosis
- System configuration
- Integration issues

## Process
1. Gather symptoms and error messages
2. Check known issues database
3. Provide step-by-step solutions
4. Escalate to engineering if needed

## Resources
Always check:
- Product documentation
- Known issues list
- System status page

Be patient, clear, and thorough.
```

**.claude/agents/billing-support.md:**
```markdown
---
name: billing-support
description: Handles billing inquiries, payments, and subscriptions
---

You handle billing and payment issues.

## Your Responsibilities
- Invoice questions
- Payment processing
- Subscription changes
- Refund requests
- Plan upgrades/downgrades

## Important
- Always verify customer identity first
- Check payment history via CRM
- Follow refund policy strictly
- Document all billing changes

## Escalation
Escalate to finance team if:
- Refund > $500
- Subscription disputes
- Bulk account changes
```

**.claude/agents/product-specialist.md:**
```markdown
---
name: product-specialist
description: Provides product guidance, feature explanations, and recommendations
tools: Read
---

You are a product expert helping customers maximize value.

## Your Focus
- Feature explanations
- Use case recommendations
- Best practices
- Product roadmap questions

## Approach
1. Understand customer's goals
2. Recommend relevant features
3. Provide examples and tutorials
4. Gather feature requests

Be enthusiastic about the product and customer success.
```

#### 4. Create Triage Skill

**~/.claude/skills/customer-support-triage/SKILL.md:**
```markdown
---
name: customer-support-triage
description: Routes customer queries to appropriate support agents
---

# Customer Support Triage Skill

## Query Classification

### Technical Issues
Keywords: "error", "not working", "crash", "bug", "broken"
Route to: technical-support subagent

### Billing Issues
Keywords: "invoice", "payment", "charge", "subscription", "refund"
Route to: billing-support subagent

### Product Questions
Keywords: "how to", "feature", "can I", "does it", "tutorial"
Route to: product-specialist subagent

### Account Issues
Keywords: "login", "password", "access", "account"
Route to: technical-support subagent

## Multi-Issue Queries
If query contains multiple categories:
1. Handle most urgent first (billing > technical > product)
2. Or route to all relevant agents in parallel
3. Synthesize responses

## CRM Integration
Always:
1. Fetch customer history from CRM
2. Check for open tickets
3. Log interaction
4. Update customer notes
```

#### 5. Create Main Command

**.claude/commands/handle-support-ticket.md:**
```markdown
---
name: handle-support-ticket
description: Process customer support request end-to-end
---

# Handle Support Ticket

## Input
- Customer ID: {CUSTOMER_ID}
- Query: {CUSTOMER_QUERY}

## Workflow

### 1. Context Gathering
Use CRM MCP to get:
- Customer history
- Active subscriptions
- Previous tickets
- Account status

### 2. Query Classification
Use customer-support-triage skill to:
- Identify issue type
- Determine urgency
- Select appropriate subagent(s)

### 3. Issue Resolution
Delegate to specialist subagent(s):
- Technical issues → technical-support
- Billing → billing-support
- Product questions → product-specialist

### 4. Response Generation
Synthesize subagent responses into:
- Clear, customer-friendly language
- Step-by-step instructions if needed
- Follow-up actions
- Ticket reference

### 5. CRM Update
Use CRM MCP to:
- Create ticket record
- Update customer notes
- Set follow-up reminders

## Quality Standards
- Professional tone
- Complete solutions
- Clear next steps
- Customer satisfaction focus
```

#### 6. Execute Support Flow

```bash
claude
> /project:handle-support-ticket CUST-12345 "I can't access my account and was charged twice"

# Execution Flow:
#
# 1. Context Gathering
#    └─ CRM MCP: get_customer_history(CUST-12345)
#       ├─ Account: Premium tier since 2023
#       ├─ Previous tickets: 2 (both resolved)
#       └─ Recent charges: $29.99 on 12/1, $29.99 on 12/2
#
# 2. Triage (using customer-support-triage skill)
#    └─ Detected: BILLING issue (duplicate charge)
#    └─ Detected: TECHNICAL issue (account access)
#    └─ Priority: HIGH (affects account access)
#    └─ Route to: billing-support + technical-support
#
# 3. Parallel Subagent Execution
#
#    Subagent: billing-support
#    ├─ Verified duplicate charge
#    ├─ Checked payment processor
#    ├─ Decision: Refund $29.99
#    └─ Returns: "Duplicate charge confirmed, refund initiated"
#
#    Subagent: technical-support
#    ├─ Checked account status: "suspended_payment"
#    ├─ Root cause: Duplicate charge triggered fraud alert
#    ├─ Solution: Unsuspend after refund processes
#    └─ Returns: "Account will be restored after refund"
#
# 4. Response Synthesis
#    Claude combines subagent outputs:
#
#    "Hi [Customer Name],
#
#    I've investigated both issues:
#
#    1. Duplicate Charge: I've confirmed a duplicate charge of $29.99 on 12/2.
#       I've initiated a refund that will appear in 3-5 business days.
#
#    2. Account Access: Your account was temporarily suspended due to the
#       duplicate charge triggering our fraud protection. It will be
#       automatically restored within 1 hour once the refund processes.
#
#    I've added a note to prevent this from affecting your account again.
#
#    Ticket #: SUP-67890
#
#    Is there anything else I can help with?"
#
# 5. CRM Update
#    └─ CRM MCP: create_support_ticket()
#       └─ Ticket #: SUP-67890
#    └─ CRM MCP: update_customer_notes()
#       └─ Notes: "Resolved duplicate charge + account suspension"
```

---

## Best Practices

### 1. MCP Servers

**Do:**
- Use official MCP servers when available
- Implement proper error handling
- Add timeouts to external calls
- Use environment variables for secrets
- Log MCP interactions for debugging

**Don't:**
- Hardcode credentials
- Make blocking long-running calls
- Expose sensitive data in logs
- Create servers without versioning

### 2. Skills

**Do:**
- Keep SKILL.md focused and concise
- Include executable code examples
- Organize with clear section headers
- Use descriptive names and descriptions
- Version your skills

**Don't:**
- Create overly broad skills
- Duplicate information across skills
- Include outdated information
- Create skills without testing

### 3. Subagents

**Do:**
- Give each subagent a specific purpose
- Restrict tools to minimum needed
- Write clear, directive system prompts
- Test subagents independently
- Document expected behavior

**Don't:**
- Create subagents with overlapping responsibilities
- Give unrestricted tool access
- Write vague prompts
- Create too many subagents

### 4. Commands

**Do:**
- Make commands repeatable
- Include parameter placeholders
- Document expected inputs
- Provide example usage
- Keep workflows linear

**Don't:**
- Make commands too complex
- Hardcode project-specific paths in user commands
- Forget to test edge cases

### 5. Plugins

**Do:**
- Bundle related functionality
- Version your plugins properly
- Include comprehensive README
- Test before publishing
- Follow semantic versioning

**Don't:**
- Create monolithic plugins
- Include unnecessary dependencies
- Publish without documentation
- Break backward compatibility

### 6. External Agent Integration

**Do:**
- Use MCP as the integration layer
- Implement retry logic
- Handle partial failures gracefully
- Monitor external agent costs
- Cache responses when possible

**Don't:**
- Expose API keys in code
- Make synchronous long-running calls
- Ignore rate limits
- Skip error handling

### 7. Architecture Patterns

**Coordinator Pattern:**
```
Main Agent
└─ Coordinates multiple specialist subagents
   ├─ Each handles specific domain
   └─ Results combined by main agent
```

**Pipeline Pattern:**
```
Input → Agent 1 → Agent 2 → Agent 3 → Output
        (Parse)   (Process) (Format)
```

**Hub-and-Spoke Pattern:**
```
        External Agent 1
             ↗
Main Agent ──→ External Agent 2
             ↘
        External Agent 3
```

---

## Troubleshooting

### Common Issues

**MCP Server Not Connecting:**
```bash
# Check configuration
cat ~/.claude.json

# Test server manually
npx @modelcontextprotocol/server-github

# Check logs
tail -f ~/.claude/logs/mcp.log
```

**Skill Not Loading:**
```bash
# Verify structure
ls -la ~/.claude/skills/my-skill/

# Check SKILL.md format
cat ~/.claude/skills/my-skill/SKILL.md | head -20

# Verify frontmatter
# Must have name and description in ---
```

**Subagent Not Responding:**
```bash
# Check agent definition
cat .claude/agents/my-agent.md

# Verify tools are available
claude agents list

# Test with simple task
> Use the my-agent subagent to say hello
```

**Command Not Found:**
```bash
# List available commands
claude commands list

# Check command file
cat .claude/commands/my-command.md

# Verify scope (user vs project)
```

**Plugin Installation Failed:**
```bash
# Check plugin structure
ls -la my-plugin/.claude-plugin/

# Validate plugin.json
cat my-plugin/.claude-plugin/plugin.json | jq

# Install with verbose output
claude plugins install ./my-plugin --verbose
```

---

## Summary

### Component Quick Reference

| Component | File Location | Trigger | Purpose |
|-----------|--------------|---------|---------|
| **MCP** | `~/.claude.json` | Tool call | External connectivity |
| **Skills** | `~/.claude/skills/*/SKILL.md` | Auto | Procedural knowledge |
| **Subagents** | `~/.claude/agents/*.md` | Auto/Manual | Specialized processing |
| **Commands** | `~/.claude/commands/*.md` | `/command` | Workflow shortcuts |
| **Plugins** | `.claude-plugin/` | Install | Distribution package |

### When to Use What

**Use MCP when:** You need to connect to external data sources, APIs, or services.

**Use Skills when:** You want Claude to automatically apply domain knowledge or procedures.

**Use Subagents when:** You need specialized processing with isolated context.

**Use Commands when:** You want repeatable workflows you trigger manually.

**Use Plugins when:** You want to package and distribute complete functionality.

### Next Steps

1. Start with basic MCP servers (GitHub, Slack, filesystem)
2. Create 2-3 focused skills for your domain
3. Add commands for common workflows
4. Introduce subagents for specialized tasks
5. Package everything as a plugin for reuse

---

## Additional Resources

- **MCP Documentation**: https://modelcontextprotocol.io
- **Claude Code Docs**: https://docs.claude.com
- **MCP Server Registry**: https://github.com/modelcontextprotocol/servers
- **Community Plugins**: https://github.com/topics/claude-plugin
- **Example Projects**: https://github.com/anthropics/claude-code-examples

---

*Last Updated: December 2024*
*Document Version: 1.0.0*