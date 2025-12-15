# Cursor AI Features: Complete Configuration Guide

## Table of Contents

1. [AI Models & Configuration](#ai-models--configuration)
2. [.cursorrules - Project Instructions](#cursorrules---project-instructions)
3. [Context Management (@-mentions)](#context-management--mentions)
4. [Composer Mode](#composer-mode)
5. [AI Chat Features](#ai-chat-features)
6. [Tab Autocomplete Configuration](#tab-autocomplete-configuration)
7. [Codebase Indexing](#codebase-indexing)
8. [Model Context Protocol (MCP)](#model-context-protocol-mcp)
9. [Privacy & Data Settings](#privacy--data-settings)
10. [Advanced AI Workflows](#advanced-ai-workflows)

---

## AI Models & Configuration

### Available Models

Cursor supports multiple AI model providers that you can switch between based on your needs:

**For Chat (Cmd/Ctrl+L):**
- GPT-4o (OpenAI) - Fast, general purpose
- Claude 3.5 Sonnet (Anthropic) - Excellent for complex code
- Claude Opus (Anthropic) - Most capable, slower
- GPT-4 Turbo (OpenAI) - Long context window

**For Autocomplete (Tab):**
- cursor-small (Default) - Optimized for speed
- GPT-3.5 Turbo - Alternative fast model

**For Inline Edit (Cmd/Ctrl+K):**
- Same as Chat models
- Can be configured separately

### Model Configuration

**Settings Location:**
```
Cursor Settings (Cmd/Ctrl+,) → Cursor Settings → Models
```

**Configuring Different Models for Different Features:**

```json
// Settings JSON (Cursor Settings → Open Settings (JSON))
{
  "cursor.chat.model": "claude-3.5-sonnet",
  "cursor.autocomplete.model": "cursor-small",
  "cursor.inlineEdit.model": "gpt-4o",
  
  // Temperature controls randomness (0.0 = deterministic, 1.0 = creative)
  "cursor.chat.temperature": 0.7,
  "cursor.autocomplete.temperature": 0.2,
  
  // Maximum tokens to generate
  "cursor.chat.maxTokens": 4000,
  "cursor.autocomplete.maxTokens": 500
}
```

### Using Your Own API Keys

Instead of using Cursor's subscription, you can use your own API keys:

**OpenAI:**
```
Cursor Settings → Models → OpenAI API Key
or
Set environment variable: OPENAI_API_KEY
```

**Anthropic (Claude):**
```
Cursor Settings → Models → Anthropic API Key
or
Set environment variable: ANTHROPIC_API_KEY
```

**Note:** Using your own API keys bypasses Cursor's usage limits but you pay for API usage directly.

---

## .cursorrules - Project Instructions

### What is .cursorrules?

`.cursorrules` is a file that tells Cursor AI how to behave in your project. It's automatically included in every AI request, giving context about your coding standards, architecture, and preferences.

### Basic Setup

Create `.cursorrules` in your project root:

```markdown
# Project: E-Commerce Platform

## Tech Stack
- Next.js 14 (App Router)
- TypeScript (strict mode)
- Tailwind CSS
- PostgreSQL + Prisma
- tRPC for API

## Code Style

### TypeScript
- Always use explicit return types
- Prefer interfaces over types for objects
- No `any` types - use `unknown` instead
- Use const assertions: `as const`

### React
- Functional components only
- Named exports (no default exports)
- Keep components under 200 lines
- Extract logic to custom hooks

### File Naming
- Components: PascalCase (UserProfile.tsx)
- Utilities: camelCase (formatDate.ts)  
- Hooks: camelCase with 'use' prefix (useAuth.ts)

## Project Structure
```
src/
├── app/              # Next.js app directory
├── components/       # React components
│   ├── ui/          # Reusable UI components
│   └── features/    # Feature-specific components
├── lib/             # Utilities
├── hooks/           # Custom React hooks
├── server/          # Server-side code
└── types/           # TypeScript types
```

## Patterns to Follow

### Error Handling
```typescript
// Always use try-catch with proper error types
try {
  await riskyOperation();
} catch (error) {
  if (error instanceof ValidationError) {
    return { error: error.message };
  }
  throw error;
}
```

### API Routes (tRPC)
```typescript
export const userRouter = router({
  getById: publicProcedure
    .input(z.object({ id: z.string() }))
    .query(async ({ input }) => {
      return await db.user.findUnique({ where: { id: input.id } });
    }),
});
```

### Database Queries
```typescript
// Always use Prisma - never raw SQL
// Include relations when needed
const user = await prisma.user.findUnique({
  where: { id },
  include: { posts: true }
});
```

## Testing Standards
- Write tests for all new features
- Use Vitest for unit tests
- Use Playwright for E2E tests
- Minimum 80% code coverage

## Documentation
- JSDoc for all exported functions
- Comment complex logic
- Update README when adding features

## Security
- Validate all user inputs with Zod
- Sanitize data before database insertion
- Never expose API keys or secrets
- Use environment variables

## When Generating Code
1. Follow all conventions above
2. Include TypeScript types
3. Add error handling
4. Write accompanying tests if requested
5. Ask for clarification if requirements are unclear
```

### Real-World .cursorrules Examples

**Python Data Science Project:**

```markdown
# ML Pipeline Project

## Stack
- Python 3.11+
- PyTorch for models
- Pandas for data processing
- SQLAlchemy for database
- Pydantic for validation

## Code Style
- Type hints mandatory
- Docstrings: Google style
- Black formatter (line length: 100)
- Ruff for linting

## Patterns

### Type Hints
```python
from typing import Optional, List
import pandas as pd

def process_data(
    df: pd.DataFrame,
    columns: List[str],
    threshold: Optional[float] = None
) -> pd.DataFrame:
    """
    Process dataframe by filtering columns.
    
    Args:
        df: Input dataframe
        columns: Columns to keep
        threshold: Optional filtering threshold
        
    Returns:
        Processed dataframe
    """
    pass
```

### Data Validation
```python
from pydantic import BaseModel, Field

class TrainingConfig(BaseModel):
    learning_rate: float = Field(gt=0, lt=1)
    batch_size: int = Field(gt=0)
    epochs: int = Field(gt=0)
```

## ML Best Practices
- Set random seeds for reproducibility
- Log experiments with MLflow
- Version datasets and models
- Profile code for bottlenecks
- Use vectorized operations (no loops)

## When Generating Code
- Include type hints for all functions
- Add comprehensive docstrings
- Use vectorized Pandas/NumPy operations
- Add data validation with Pydantic
- Log important steps
```

**Go Microservices:**

```markdown
# Microservices Platform

## Stack
- Go 1.21+
- gRPC for internal communication
- PostgreSQL per service
- Redis for caching
- Prometheus for metrics

## Code Standards

### Error Handling
```go
// Always wrap errors with context
import "github.com/pkg/errors"

func GetUser(id string) (*User, error) {
    user, err := repo.FindByID(id)
    if err != nil {
        return nil, errors.Wrap(err, "failed to get user")
    }
    return user, nil
}
```

### Dependency Injection
```go
type UserService struct {
    repo   UserRepository
    cache  Cache
    logger Logger
}

func NewUserService(repo UserRepository, cache Cache, logger Logger) *UserService {
    return &UserService{repo: repo, cache: cache, logger: logger}
}
```

### Configuration
```go
type Config struct {
    Port        int    `env:"PORT" envDefault:"8080"`
    DatabaseURL string `env:"DATABASE_URL,required"`
}
```

## API Design
- RESTful: /api/v1/resources
- gRPC for internal services
- Standard HTTP status codes
- Include request IDs
- Implement pagination

## Observability
```go
// Add metrics
httpDuration := prometheus.NewHistogramVec(...)

// Structured logging
logger.Info("user created",
    zap.String("user_id", user.ID),
)
```

## Testing
- Table-driven tests
- Mock external dependencies
- Integration tests with testcontainers

## When Generating Code
- Use interfaces for testability
- Add context.Context to all methods
- Include observability (metrics, logs)
- Implement graceful shutdown
```

### Directory-Specific Rules

You can create `.cursorrules` in subdirectories for specific contexts:

```
project/
├── .cursorrules                    # General project rules
├── src/
│   ├── components/
│   │   └── .cursorrules           # Component-specific rules
│   └── api/
│       └── .cursorrules           # API-specific rules
```

**Example: `src/components/.cursorrules`**

```markdown
# Component Development Rules

## Every component must follow this pattern:

```typescript
import React from 'react';
import { ComponentProps } from './types';

interface Props extends ComponentProps {
  // Additional props
}

export const ComponentName: React.FC<Props> = ({ prop1, prop2 }) => {
  // Hooks at top
  const [state, setState] = useState();
  
  // Event handlers
  const handleClick = () => {};
  
  // Render
  return <div>{/* Content */}</div>;
};
```

## Accessibility Requirements
- ARIA labels for all interactive elements
- Keyboard navigation support
- Screen reader friendly
- Color contrast WCAG AA compliant

## Performance
- React.memo for pure components
- useMemo for expensive calculations
- useCallback for props callbacks
- Lazy load heavy components

## Styling
- Tailwind utility classes only
- Mobile-first responsive
- Use CSS variables for theming
```

### Tips for Effective .cursorrules

**DO:**
- Be specific and concise
- Include code examples
- Document exceptions to rules
- Update when patterns change
- Focus on what's unique to your project

**DON'T:**
- Write a novel (keep it scannable)
- Include language basics (AI already knows TypeScript)
- Repeat framework documentation
- Add outdated information

---

## Context Management (@-mentions)

### Understanding @-mentions

@-mentions let you explicitly tell Cursor which files, folders, docs, or code to reference when asking questions.

### Available @ Commands

```
@Files          - Include specific files
@Folder         - Include entire folder
@Code           - Reference specific functions/classes
@Docs           - Search documentation
@Web            - Search the internet
@Codebase       - Semantic search across your codebase
@Git            - Include git context (commits, diffs)
```

### @Files - Include Specific Files

```
Basic usage:
"Look at @auth.ts and explain the login flow"

Multiple files:
"Compare @UserService.ts and @ProductService.ts - they should follow the same pattern"

With instructions:
"Refactor @legacy-code.js to match the patterns in @modern-example.ts"
```

**When to use:**
- Asking about specific files
- Comparing implementations
- Refactoring to match a pattern
- Debugging specific code

### @Folder - Include Directory Contents

```
"Review all components in @components/ui for accessibility issues"

"Convert all files in @src/utils to TypeScript"

"Find all TODO comments in @src/"
```

**When to use:**
- Batch operations on multiple files
- Reviewing a feature directory
- Migrating a module
- Finding patterns across files

### @Code - Reference Specific Symbols

```
"Explain what @getUserById does and how it handles errors"

"Add caching to @fetchUserData function"

"The @UserSchema type is missing email validation, fix it"
```

**When to use:**
- Asking about specific functions/classes
- Modifying specific code elements
- Understanding complex logic

### @Docs - Search Documentation

```
"Using @Docs react hooks, explain useEffect dependencies"

"@Docs next.js how do I implement middleware?"

"According to @Docs prisma, what's the best way to handle transactions?"
```

**Supported documentation:**
- React, Next.js, Vue, Angular
- Python libraries (pandas, numpy, etc.)
- Go packages
- And many more...

**When to use:**
- Learning framework features
- Finding best practices
- Checking API syntax

### @Web - Search the Internet

```
"@Web latest Next.js 14 features"

"@Web how to implement OAuth2 in Node.js"

"@Web best practices for PostgreSQL indexing"
```

**When to use:**
- Current information needed
- Finding solutions to new problems
- Checking latest framework updates
- Research on unfamiliar topics

### @Codebase - Semantic Search

The most powerful feature - searches your entire codebase semantically:

```
"@Codebase where do we handle authentication?"

"@Codebase find all database query patterns"

"@Codebase show me error handling examples"

"@Codebase where is user validation implemented?"
```

**How it works:**
- Cursor indexes your codebase
- Understands code semantically (not just keywords)
- Finds relevant code even if variable names differ
- Returns ranked results by relevance

**Best practices:**
```
Good: "@Codebase authentication flow"
Bad: "@Codebase auth.ts" (use @Files instead)

Good: "@Codebase error handling patterns"
Bad: "@Codebase errors" (too vague)

Good: "@Codebase database transaction examples"
Bad: "@Codebase show me everything" (too broad)
```

### @Git - Git Context

```
"@Git what changed in the last commit?"

"@Git who wrote this authentication logic?"

"@Git show me the diff for user.ts"
```

### Combining @-mentions

You can use multiple @-mentions in one query:

```
"Look at @api/auth.ts and @types/user.ts - the User type doesn't match the API response"

"Compare @components/old/Button.tsx with @Docs react and modernize it"

"Using @Codebase find similar patterns to @PaymentService.ts"

"Search @Web for best practices, then apply them to @src/security"
```

### Tips for Effective @-mentions

**Be specific:**
```
❌ "Fix the bug in @src/"
✅ "Fix the null reference error in @src/api/users.ts line 45"

❌ "@Codebase errors"  
✅ "@Codebase error handling in API routes"
```

**Combine for context:**
```
"Look at @existing-feature.ts and create a similar feature for products"

"Using patterns from @well-tested.ts, add tests to @untested.ts"
```

**Use @Codebase for discovery:**
```
"@Codebase where do we log errors?"
"@Codebase find all uses of the deprecated API"
"@Codebase show me form validation examples"
```

---

## Composer Mode

### What is Composer?

Composer (Cmd/Ctrl+I) is Cursor's long-form AI interface for creating or modifying multiple files at once.

### When to Use Composer

**Use Composer for:**
- Creating new features from scratch
- Scaffolding projects
- Multi-file refactoring
- Generating related files (component + test + styles)
- Complex implementations requiring multiple files

**Use Chat (Cmd+L) for:**
- Questions and explanations
- Single-file edits
- Quick modifications
- Learning about code

**Use Inline Edit (Cmd+K) for:**
- Small, focused edits to selection
- Refactoring a function
- Adding a feature to existing code

### Using Composer Effectively

**Example 1: Create a New Feature**

```
Prompt in Composer:
"Create a user authentication system with:
- Login/logout functionality
- JWT token management
- Password hashing with bcrypt
- Protected route middleware
- User session management
- TypeScript types for everything

Files to create:
- src/auth/auth.service.ts
- src/auth/auth.middleware.ts
- src/auth/types.ts
- src/auth/utils.ts
- tests/auth.test.ts"

Composer will:
1. Generate all files
2. Ensure consistency across files
3. Follow your .cursorrules
4. Show you a preview before applying
```

**Example 2: Refactor Across Multiple Files**

```
Prompt:
"Refactor the user management system to use a repository pattern:

Files to modify:
- @src/services/userService.ts (extract DB logic to repository)
- Create src/repositories/userRepository.ts
- Update @src/controllers/userController.ts to use new structure
- Update @tests/user.test.ts for new architecture

Follow the pattern in @src/repositories/productRepository.ts"
```

**Example 3: Generate Full Feature with Tests**

```
Prompt:
"Create a complete product rating system:

Features:
- Users can rate products 1-5 stars
- Users can write reviews
- Calculate average rating
- List reviews with pagination

Create:
1. Database schema (Prisma)
2. API routes (tRPC)
3. React components for rating UI
4. Unit tests for business logic
5. Integration tests for API
6. E2E tests for user flow

Use @Codebase to find similar patterns in the codebase"
```

### Composer Best Practices

**1. Be Explicit About Files**

```
Good:
"Create these files:
- src/features/cart/CartService.ts
- src/features/cart/CartItem.tsx  
- src/features/cart/cart.test.ts"

Bad:
"Create cart functionality"
```

**2. Provide Context**

```
Good:
"Create a notification system similar to @features/messaging
but for system alerts. Use the same database pattern as @db/schema.ts"

Bad:
"Create notifications"
```

**3. Include Requirements**

```
Good:
"Create a dashboard with:
- Real-time data updates (use WebSocket)
- Chart.js for visualizations
- Server-side filtering and sorting
- Export to CSV functionality
- Mobile responsive layout
- Loading states for all async operations"

Bad:
"Create a dashboard"
```

**4. Reference Existing Patterns**

```
"Create a ProductService following the same pattern as @UserService.ts
Include:
- Same error handling approach
- Same validation pattern
- Same repository structure"
```

### Composer Workflow

```
1. Open Composer (Cmd/Ctrl+I)

2. Write detailed prompt with:
   - What you want to build
   - Which files to create/modify
   - Requirements and constraints
   - Patterns to follow (@-mentions)

3. Review Generated Code
   - Composer shows file-by-file preview
   - Check each file carefully

4. Choose Action:
   - Accept All - Apply all changes
   - Accept Individual - Pick specific files
   - Reject - Cancel and revise prompt
   - Edit - Modify before applying

5. Test
   - Run tests
   - Check functionality
   - Verify patterns followed

6. Iterate if Needed
   - Use Composer again to refine
   - Or use Cmd+K for small tweaks
```

---

## AI Chat Features

### Basic Chat (Cmd/Ctrl+L)

The chat panel is your AI pair programmer. It can:
- Answer questions about your code
- Explain complex logic
- Suggest improvements
- Help debug issues
- Generate code snippets
- Review code for issues

### Chat Model Selection

Click the model name in chat to switch:
```
GPT-4o         - Fast, good for most tasks
Claude Sonnet  - Excellent for code, longer context
Claude Opus    - Most capable, best reasoning
GPT-4 Turbo    - Extended context window
```

### Advanced Chat Features

**1. Apply to File**

When chat generates code, you can apply it directly:

```
You: "Create a user validation function with email and password checks"

Chat: [Generates code]

You: Click "Apply" button
→ Creates new file or inserts into current file
```

**2. Continue in Composer**

For complex tasks, transition from Chat to Composer:

```
You: "I need a complete authentication system"

Chat: "This would be better in Composer. Here's what I recommend..."

You: Click "Open in Composer"
→ Opens Composer with context from chat
```

**3. Code Actions in Chat**

```
// Copy code block
Click copy icon on code block

// Run in terminal
Click "Run" on shell commands

// Create file from code
Click "Create file" 
```

**4. Contextual Awareness**

Chat remembers conversation history:

```
You: "Explain this function @getUserById"
Chat: [Explains function]

You: "Now add caching to it"
Chat: [Remembers which function, adds caching]

You: "Write tests for it"
Chat: [Writes tests for the cached version]
```

### Using Chat Effectively

**Ask Specific Questions:**

```
❌ "Why doesn't this work?"
✅ "Why does @fetchUser return undefined when the user exists in the database?"

❌ "Improve this"
✅ "Refactor @processData to reduce time complexity from O(n²) to O(n)"

❌ "Add error handling"
✅ "Add try-catch error handling to @saveUser that handles validation errors, database errors, and network errors differently"
```

**Use for Code Review:**

```
"Review @UserComponent.tsx for:
- Performance issues
- Accessibility problems
- Security vulnerabilities
- React best practices violations"
```

**Use for Learning:**

```
"Explain how @useAuth hook manages authentication state"

"Walk me through the data flow when a user logs in, starting from @LoginForm"

"What design patterns are used in @PaymentService.ts?"
```

**Use for Debugging:**

```
"This function @calculateTotal is returning NaN. Here's the input: {...}"

"@UserService.ts line 45 throws 'Cannot read property of undefined'. 
The user object is: {...}. Why?"
```

### Chat Privacy Settings

```
Cursor Settings → Privacy

Options:
- Privacy Mode: Prevents code from being used for training
- Disable Telemetry: No usage data sent
- Local Codebase Indexing: Index stays on your machine
```

---

## Tab Autocomplete Configuration

### How Tab Autocomplete Works

As you type, Cursor predicts and suggests your next code:

```typescript
function calculateT  [Tab]
→ function calculateTotal(items: CartItem[]): number {
    return items.reduce((sum, item) => sum + item.price, 0);
  }
```

### Configuration

**Enable/Disable:**
```
Cursor Settings → Features → Cursor Tab
[✓] Enable Cursor Tab
```

**Suggestion Behavior:**
```json
{
  // Show suggestions automatically or only on Tab
  "cursor.autocomplete.manual": false,
  
  // Delay before showing suggestion (ms)
  "cursor.autocomplete.delay": 150,
  
  // Partial accepts (accept word-by-word)
  "cursor.autocomplete.partialAccepts": true
}
```

**Keyboard Shortcuts:**
```
Tab              - Accept full suggestion
Cmd/Ctrl+→       - Accept next word (partial accept)
Esc              - Dismiss suggestion
Alt+[            - Previous suggestion (if multiple)
Alt+]            - Next suggestion (if multiple)
```

### Language-Specific Settings

```json
{
  "cursor.autocomplete.languageSettings": {
    "python": {
      "enabled": true,
      "temperature": 0.2
    },
    "typescript": {
      "enabled": true,
      "temperature": 0.1
    },
    "markdown": {
      "enabled": false  // Disable in docs
    }
  }
}
```

### Tips for Better Autocomplete

**1. Write Clear Function Names**

```typescript
// ❌ Vague names → Poor suggestions
function proc(d) {

// ✅ Descriptive names → Better suggestions
function processUserData(userData: User) {
  // Cursor suggests relevant operations
```

**2. Add Type Information**

```typescript
// ❌ No types
function calculate(a, b) {

// ✅ With types - Cursor knows what operations make sense
function calculateDiscount(price: number, percentage: number): number {
  // Suggestions match number operations
```

**3. Use Comments for Complex Logic**

```typescript
// Calculate compound interest with monthly compounding
function calculateInvestment(
  // Cursor uses this comment to suggest correct formula
```

**4. Follow Project Patterns**

With good .cursorrules, autocomplete learns your patterns:

```typescript
// If .cursorrules says "always validate inputs"
function createUser(data: UserInput) {
  // Cursor suggests validation first
  if (!isValidEmail(data.email)) {
```

### Troubleshooting Autocomplete

**Suggestions are slow:**
```json
{
  "cursor.autocomplete.delay": 300  // Increase delay
}
```

**Too many suggestions:**
```json
{
  "cursor.autocomplete.manual": true  // Only suggest on Tab press
}
```

**Suggestions not relevant:**
- Check .cursorrules - Add more context
- Close unrelated files - They add noise
- Use more descriptive names and types

---

## Codebase Indexing

### What is Indexing?

Cursor indexes your codebase to:
- Power @Codebase semantic search
- Improve autocomplete context
- Enable cross-file references
- Find related code quickly

### Index Settings

```
Cursor Settings → Features → Codebase Indexing

[✓] Enable codebase indexing
[✓] Auto-update index on file changes
```

### What Gets Indexed

**Included by default:**
- All code files (based on .gitignore)
- Type definitions
- Configuration files
- Documentation in code

**Excluded by default:**
- node_modules/
- dist/, build/
- .git/
- Binary files

### Customizing Index with .cursorignore

Create `.cursorignore` in project root (same syntax as .gitignore):

```
# .cursorignore

# Don't index generated files
**/generated/**
**/*.generated.ts

# Don't index large data files
**/*.json
**/*.csv

# Don't index test fixtures
**/fixtures/**
**/mocks/**

# Don't index dependencies
node_modules/
vendor/
.venv/

# Don't index build outputs
dist/
build/
out/
.next/

# Don't index documentation
docs/
*.md

# Don't index large minified files
**/*.min.js
**/*.bundle.js
```

### Manual Index Management

**Rebuild Index:**
```
Cmd/Ctrl+Shift+P → "Cursor: Rebuild Codebase Index"
```

**Check Index Status:**
```
Cmd/Ctrl+Shift+P → "Cursor: Show Index Status"

Shows:
- Total files indexed
- Index size
- Last update time
- Indexing progress
```

**Clear Index:**
```
Cmd/Ctrl+Shift+P → "Cursor: Clear Index"

Use when:
- Index is corrupted
- Want fresh start
- Switched branches significantly
```

### Index Performance

**For large codebases (10k+ files):**

```json
{
  "cursor.index.maxFileSize": 1048576,  // 1MB per file
  "cursor.index.maxFiles": 50000,
  "cursor.index.excludePatterns": [
    "**/node_modules/**",
    "**/*.min.js",
    "**/dist/**"
  ]
}
```

**Monitoring index health:**
```
If @Codebase searches are slow or inaccurate:
1. Check index status
2. Rebuild if needed
3. Add exclusions to .cursorignore
4. Close unnecessary folders in workspace
```

---

## Model Context Protocol (MCP)

### What is MCP?

MCP (Model Context Protocol) lets Cursor connect to external tools and data sources. Think of it as giving Cursor superpowers to access:
- Databases
- APIs
- Cloud services
- Custom tools
- File systems beyond your project

### MCP vs @-mentions

```
@-mentions:
- Built into Cursor
- Access files, docs, codebase
- No setup needed

MCP:
- Requires configuration
- Access external systems
- Need to install MCP servers
```

### Installing MCP Servers

MCP servers are programs that expose data/tools to Cursor.

**Configuration file location:**
```
~/.cursor/config.json
```

**Basic structure:**
```json
{
  "mcpServers": {
    "server-name": {
      "command": "command-to-run",
      "args": ["arg1", "arg2"],
      "env": {
        "API_KEY": "your-key"
      }
    }
  }
}
```

### Common MCP Servers

**1. Filesystem Server**

Access files outside your project:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/path/to/allowed/directory"
      ]
    }
  }
}
```

Usage in Cursor:
```
"Read the config file from my home directory at ~/config.json"
"List all markdown files in /Documents/notes/"
```

**2. GitHub Server**

Interact with GitHub repositories:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

Usage:
```
"Search my GitHub repos for authentication implementations"
"Create an issue in the repo about this bug"
"Show me recent pull requests"
```

**3. PostgreSQL Server**

Query databases directly:

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://user:password@localhost/dbname"
      ]
    }
  }
}
```

Usage:
```
"Show me the schema for the users table"
"How many active users are in the database?"
"What's the most common user role?"
```

**4. Google Drive Server**

Access Google Drive files:

```json
{
  "mcpServers": {
    "gdrive": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-gdrive"],
      "env": {
        "GDRIVE_CLIENT_ID": "your_client_id",
        "GDRIVE_CLIENT_SECRET": "your_secret"
      }
    }
  }
}
```

**5. Slack Server**

Interact with Slack:

```json
{
  "mcpServers": {
    "slack": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-your-token",
        "SLACK_TEAM_ID": "T1234567"
      }
    }
  }
}
```

### MCP Server Registry

Find more MCP servers:
```
https://github.com/modelcontextprotocol/servers

Available servers:
- AWS (S3, Lambda, etc.)
- Brave Search
- Git
- SQLite
- Memory (persistent memory across chats)
- Puppeteer (web scraping)
- And many more...
```

### Using MCP in Cursor

Once configured, MCP tools are automatically available:

```
With GitHub MCP:
"Search my repos for how we handle rate limiting"

With Postgres MCP:
"Generate a migration to add an email_verified column to users table"

With Filesystem MCP:
"Read my ~/.bashrc and add these aliases"

With Slack MCP:
"Summarize messages in #engineering from the last week"
```

### Creating Custom MCP Servers

You can build custom MCP servers for your specific needs:

**Example: Simple Weather MCP Server**

```typescript
// weather-server.ts
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';

const server = new Server({
  name: 'weather-server',
  version: '1.0.0',
}, {
  capabilities: { tools: {} }
});

// Define tool
server.setRequestHandler('tools/list', async () => ({
  tools: [{
    name: 'get_weather',
    description: 'Get current weather for a city',
    inputSchema: {
      type: 'object',
      properties: {
        city: { type: 'string', description: 'City name' }
      },
      required: ['city']
    }
  }]
}));

// Handle tool calls
server.setRequestHandler('tools/call', async (request) => {
  if (request.params.name === 'get_weather') {
    const weather = await fetchWeather(request.params.arguments.city);
    return {
      content: [{ type: 'text', text: JSON.stringify(weather) }]
    };
  }
});

// Start server
const transport = new StdioServerTransport();
await server.connect(transport);
```

**Configuration:**

```json
{
  "mcpServers": {
    "weather": {
      "command": "node",
      "args": ["/path/to/weather-server.js"]
    }
  }
}
```

### MCP Best Practices

**Security:**
- Store API keys in environment variables
- Never commit credentials to git
- Use read-only tokens when possible
- Limit filesystem access to specific directories

**Performance:**
- MCP calls are slower than local operations
- Cache results when possible
- Avoid MCP for high-frequency operations

**Debugging:**
- Check Cursor logs: Help → Show Logs
- Test MCP servers independently first
- Verify credentials and permissions

---

## Privacy & Data Settings

### Privacy Modes

```
Cursor Settings → Privacy
```

**Privacy Mode:**
```
[✓] Privacy Mode

When enabled:
- Code not used for training Cursor models
- Reduced telemetry
- Codebase indexing stays local
```

**Telemetry:**
```
[ ] Send usage data to Cursor

Disables:
- Usage statistics
- Feature analytics
- Crash reports
```

**Codebase Indexing:**
```
Options:
- Local only - Index stored on your machine
- Cloud - Index in cloud (faster @Codebase search)
- Disabled - No indexing
```

### What Data is Sent

**When using Cursor's models (default):**
- Code you're editing (current file)
- Files you @-mention
- .cursorrules file
- Selected code for Cmd+K
- Chat messages

**When using your own API keys:**
- Same as above, but sent to OpenAI/Anthropic
- Cursor doesn't see the content

**Never sent:**
- Files you haven't opened or mentioned
- Your entire codebase
- API keys or secrets (if in environment variables)
- Files in .cursorignore

### Enterprise Privacy

For companies with strict privacy requirements:

**1. Use own API keys:**
```
Cursor Settings → Models → Use own OpenAI/Anthropic key
```

**2. Disable all telemetry:**
```
Cursor Settings → Privacy
[✓] Privacy Mode
[ ] Telemetry
Indexing: Local only
```

**3. Network restrictions:**
```
Can block Cursor's servers and use only:
- Your own API keys
- Local models
- Self-hosted MCP servers
```

**4. Audit logging:**
```
Enable logging of all AI requests:
Cursor Settings → Advanced → Enable Audit Logs
```

---

## Advanced AI Workflows

### Workflow 1: Building a Feature End-to-End

```
1. Plan in Chat:
   "I need to add user profile editing. What files should I create/modify?"
   
2. Create .cursorrules if needed:
   Add patterns for this feature type

3. Use Composer for scaffolding:
   "Create profile editing feature:
   - Profile form component
   - Validation schema
   - API route
   - Database migration
   - Tests"

4. Review and refine:
   Use Cmd+K for small adjustments
   
5. Test and iterate:
   Ask Chat: "Review @ProfileForm for issues"
```

### Workflow 2: Refactoring Legacy Code

```
1. Understand existing code:
   "@Codebase how does authentication currently work?"
   
2. Plan refactoring:
   "I want to refactor auth to use JWT. What's the migration path?"
   
3. Incremental changes:
   Use Cmd+K on each file to refactor piece by piece
   
4. Update tests:
   "Update @auth.test.ts for the new JWT implementation"
   
5. Document changes:
   "Generate migration guide for team in @MIGRATION.md"
```

### Workflow 3: Debugging Complex Issues

```
1. Describe the problem:
   "User login fails with 500 error. Here's the error: {...}"
   
2. Add context:
   "@UserController.ts and @auth.service.ts are involved"
   
3. Trace the issue:
   "Walk me through the login flow from @LoginForm to database"
   
4. Fix with context:
   Use Cmd+K on the problematic function
   "Fix the null pointer error on line 45"
   
5. Prevent recurrence:
   "Add error handling and input validation to prevent this"
```

### Workflow 4: Learning a New Codebase

```
1. Start broad:
   "@Codebase explain the overall architecture"
   
2. Explore features:
   "@Codebase how is user authentication implemented?"
   "@Codebase show me payment processing flow"
   
3. Understand patterns:
   "What design patterns are used in @services/?"
   
4. Find examples:
   "@Codebase find examples of API route handlers"
   
5. Document learning:
   "Create @ARCHITECTURE.md documenting the patterns I should follow"
```

### Workflow 5: Code Review

```
1. Review changes:
   "@Git diff - review these changes for issues"
   
2. Check specific concerns:
   "Review @UserService.ts for:
   - Security vulnerabilities
   - Performance problems
   - Missing error handling
   - Test coverage gaps"
   
3. Suggest improvements:
   "How can I make @processPayment more robust?"
   
4. Auto-fix issues:
   Use Cmd+K to apply suggested fixes
```

### Workflow 6: Writing Tests

```
1. Analyze code:
   "What test cases should I write for @calculateDiscount?"
   
2. Generate tests:
   "Create comprehensive tests for @UserService including:
   - Happy path
   - Error cases
   - Edge cases
   - Mocking dependencies"
   
3. Check coverage:
   "@Codebase find untested code in @src/services/"
   
4. Add missing tests:
   Composer: "Add tests for all functions in @PaymentService"
```

### Workflow 7: Documentation

```
1. Code documentation:
   "Add JSDoc comments to all functions in @utils/"
   
2. API documentation:
   "Generate OpenAPI spec for all routes in @api/"
   
3. Architecture docs:
   "Document the data flow in @ARCHITECTURE.md using @Codebase"
   
4. User guides:
   "Create setup guide in @README.md based on @package.json and @.env.example"
```

### Tips for All Workflows

**1. Iterate in small steps:**
```
Instead of: "Rewrite the entire application"
Do: "Refactor @UserService.ts to use repository pattern"
Then: "Apply same pattern to @ProductService.ts"
```

**2. Provide examples:**
```
"Create @OrderService following the same pattern as @UserService"
```

**3. Be specific about requirements:**
```
"Add caching with:
- Redis for storage
- 5 minute TTL
- Invalidate on updates
- Handle cache misses gracefully"
```

**4. Use Chat for planning, Composer for execution:**
```
Chat: "What's the best way to implement real-time notifications?"
[Get advice and plan]
Composer: "Implement real-time notifications using WebSocket..."
```

**5. Leverage .cursorrules:**
```
Good .cursorrules = Better AI suggestions across all features
Update it as patterns evolve
```

---

## Summary

### Quick Reference

| Feature | Shortcut | Best For |
|---------|----------|----------|
| **Chat** | Cmd/Ctrl+L | Questions, explanations, code review |
| **Inline Edit** | Cmd/Ctrl+K | Quick edits to selection |
| **Composer** | Cmd/Ctrl+I | Multi-file creation/modification |
| **Autocomplete** | Tab | Fast coding, boilerplate |
| **@Files** | @ in chat | Reference specific files |
| **@Codebase** | @ in chat | Semantic search your code |
| **@Docs** | @ in chat | Framework documentation |

### Essential Setup Checklist

- [ ] Create .cursorrules in project root
- [ ] Configure preferred models (Settings → Models)
- [ ] Set up .cursorignore for large projects
- [ ] Enable Privacy Mode if needed
- [ ] Configure MCP servers for external data
- [ ] Set up API keys if using own accounts
- [ ] Test @Codebase search (ensure indexing works)

### Best Practices Summary

**For .cursorrules:**
- Include tech stack
- Document patterns with code examples
- Keep it concise and scannable
- Update when patterns change

**For @-mentions:**
- Be specific with file names
- Use @Codebase for discovery
- Combine @-mentions for context
- Reference examples with @Files

**For Composer:**
- List files to create/modify explicitly
- Provide detailed requirements
- Reference existing patterns
- Review before applying

**For Chat:**
- Ask specific questions
- Provide context with @-mentions
- Use for planning before coding
- Leverage for code review

---

*Last Updated: December 2024*
*Version: 3.0.0 - AI Features Focus*
