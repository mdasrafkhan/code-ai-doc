# Comprehensive Guide to Cursor: Architecture, Code Completion & Advanced Setup

## Table of Contents

1. [Overview & Architecture](#overview--architecture)
2. [Code Completion System](#code-completion-system)
3. [AI Chat & Commands](#ai-chat--commands)
4. [Context & Indexing](#context--indexing)
5. [Custom Rules & Prompts](#custom-rules--prompts)
6. [Model Selection & Configuration](#model-selection--configuration)
7. [Extensions & Integrations](#extensions--integrations)
8. [Advanced Configuration](#advanced-configuration)
9. [Complete Workflow Examples](#complete-workflow-examples)
10. [Best Practices](#best-practices)

---

## Overview & Architecture

### The Cursor Ecosystem

Cursor is an AI-first code editor built on VSCode that integrates multiple AI capabilities into a unified development environment:

```
┌─────────────────────────────────────────────────────────┐
│                    Cursor Editor                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │               AI Core Engine                      │  │
│  │  ┌──────────────┬─────────────┬───────────────┐ │  │
│  │  │ Tab Complete │ Inline Edit │ Chat Interface│ │  │
│  │  │  (AI Code)   │  (Ctrl+K)   │   (Ctrl+L)    │ │  │
│  │  └──────┬───────┴──────┬──────┴───────┬───────┘ │  │
│  │         │              │              │          │  │
│  │  ┌──────▼──────────────▼──────────────▼───────┐ │  │
│  │  │      Context Manager & Indexer              │ │  │
│  │  │  • Codebase Indexing                        │ │  │
│  │  │  • Semantic Search                          │ │  │
│  │  │  • @-mentions (files, docs, code)           │ │  │
│  │  │  • .cursorrules                             │ │  │
│  │  └─────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────┘  │
│                       │                                  │
│         ┌─────────────┼─────────────┐                   │
│         │             │             │                    │
│   ┌─────▼────┐  ┌────▼─────┐ ┌────▼─────┐             │
│   │ OpenAI   │  │ Anthropic│ │ Custom   │             │
│   │ Models   │  │ Claude   │ │ Models   │             │
│   │(GPT-4o)  │  │(Sonnet)  │ │(Local)   │             │
│   └──────────┘  └──────────┘ └──────────┘             │
└──────────────────────────────────────────────────────────┘
                        │
          ┌─────────────┼─────────────┐
          │             │             │
    ┌─────▼────┐  ┌────▼─────┐ ┌────▼─────┐
    │LSP/      │  │Git       │ │Extensions│
    │Language  │  │Integration│ │(VSCode)  │
    │Servers   │  │          │ │          │
    └──────────┘  └──────────┘ └──────────┘
```

### Core Components

| Component | Purpose | Trigger | Configuration |
|-----------|---------|---------|---------------|
| **Tab Autocomplete** | Real-time code suggestions | Tab key | Settings → Features |
| **Cmd+K (Inline Edit)** | In-place code modification | Cmd/Ctrl+K | Model selection |
| **Cmd+L (Chat)** | Conversational coding | Cmd/Ctrl+L | Chat panel |
| **Context System** | Code understanding | @-mentions | .cursorrules |
| **Indexing** | Codebase search | Automatic | Settings → Index |
| **Rules Engine** | Custom instructions | Auto-applied | .cursorrules file |

### Key Differentiators

**Cursor vs Traditional IDEs:**
```
Traditional IDE              Cursor
├─ Static autocomplete  →   ├─ AI-powered predictions
├─ Manual refactoring   →   ├─ Context-aware transformations
├─ Documentation lookup →   ├─ Inline explanations
└─ Snippet libraries    →   └─ Generated patterns
```

---

## Code Completion System

### Tab Autocomplete (Copilot++)

#### Architecture

```
┌─────────────────────────────────────────────┐
│          Tab Completion Pipeline            │
├─────────────────────────────────────────────┤
│                                             │
│  1. Context Gathering                       │
│     ├─ Current file (full content)         │
│     ├─ Cursor position & surrounding code  │
│     ├─ Recent edits (last 50 lines)        │
│     ├─ Open tabs (active files)            │
│     └─ .cursorrules (if present)           │
│                                             │
│  2. Semantic Analysis                       │
│     ├─ AST parsing                         │
│     ├─ Symbol resolution                   │
│     ├─ Type inference                      │
│     └─ Pattern detection                   │
│                                             │
│  3. Model Inference                         │
│     ├─ Fast models (100-300ms)             │
│     ├─ Multi-line predictions              │
│     ├─ Streaming suggestions               │
│     └─ Confidence scoring                  │
│                                             │
│  4. Post-processing                         │
│     ├─ Syntax validation                   │
│     ├─ Indentation alignment               │
│     ├─ Style consistency                   │
│     └─ Duplicate filtering                 │
│                                             │
└─────────────────────────────────────────────┘
```

#### Configuration

**Enable/Disable Tab Autocomplete:**

Settings (`Cmd+,` / `Ctrl+,`):
```
Cursor Settings → Features
└─ Enable Cursor Tab ☑

Advanced Options:
├─ Partial Accepts: ☑  (Accept word-by-word with Cmd+→)
├─ Trigger Automatically: ☑
├─ Debounce Delay: 150ms
└─ Max Suggestions: 3
```

**Keyboard Shortcuts:**
```
Tab              Accept full suggestion
Cmd+→ / Ctrl+→   Accept next word
Esc              Dismiss suggestion
Alt+[            Previous suggestion
Alt+]            Next suggestion
```

#### Advanced Tab Settings

**1. Manual Trigger Mode** (Reduce noise)
```json
// settings.json
{
  "cursor.cpp.enableAutoCompletion": false,
  "cursor.cpp.manualTriggerKey": "Ctrl+Space"
}
```

**2. Context Window Size**
```json
{
  "cursor.cpp.contextWindow": {
    "before": 100,      // Lines before cursor
    "after": 20,        // Lines after cursor
    "relatedFiles": 3   // Number of related files to include
  }
}
```

**3. Language-Specific Configuration**
```json
{
  "cursor.cpp.languageConfig": {
    "python": {
      "enabled": true,
      "maxTokens": 500,
      "temperature": 0.2
    },
    "typescript": {
      "enabled": true,
      "maxTokens": 800,
      "temperature": 0.1
    },
    "markdown": {
      "enabled": false  // Disable for docs
    }
  }
}
```

### Inline Edit (Cmd+K)

#### Architecture

```
┌─────────────────────────────────────────────┐
│          Inline Edit Pipeline               │
├─────────────────────────────────────────────┤
│                                             │
│  User Input: Cmd+K → Type instruction      │
│     ↓                                       │
│  1. Instruction Analysis                    │
│     ├─ Parse natural language               │
│     ├─ Identify intent (refactor/fix/add)  │
│     ├─ Extract constraints                  │
│     └─ Determine scope                      │
│                                             │
│  2. Context Selection                       │
│     ├─ Selected code (primary)              │
│     ├─ Function/class boundaries            │
│     ├─ Related symbols                      │
│     ├─ Type definitions                     │
│     └─ Import statements                    │
│                                             │
│  3. Code Generation                         │
│     ├─ Model: Claude Sonnet / GPT-4        │
│     ├─ Streaming output                     │
│     ├─ Diff-based editing                   │
│     └─ Preserve formatting                  │
│                                             │
│  4. Interactive Review                      │
│     ├─ Preview changes (diff view)          │
│     ├─ Accept / Reject / Retry              │
│     ├─ Partial acceptance                   │
│     └─ Undo support                         │
│                                             │
└─────────────────────────────────────────────┘
```

#### Usage Patterns

**Basic Workflow:**
```
1. Select code (or place cursor)
2. Press Cmd+K (Ctrl+K on Windows/Linux)
3. Type instruction
4. Review generated changes
5. Accept/Reject/Modify
```

**Example Instructions:**

```python
# Original code:
def calculate(a, b):
    return a + b

# Cmd+K: "Add type hints and docstring"
# Result:
def calculate(a: int, b: int) -> int:
    """
    Calculate the sum of two integers.
    
    Args:
        a: First integer
        b: Second integer
    
    Returns:
        Sum of a and b
    """
    return a + b

# Cmd+K: "Add error handling for non-numeric inputs"
# Result:
def calculate(a: int, b: int) -> int:
    """
    Calculate the sum of two integers.
    
    Args:
        a: First integer
        b: Second integer
    
    Returns:
        Sum of a and b
        
    Raises:
        TypeError: If inputs are not integers
    """
    if not isinstance(a, int) or not isinstance(b, int):
        raise TypeError("Both arguments must be integers")
    return a + b
```

**Advanced Instructions:**

```typescript
// "Refactor to use async/await instead of promises"
// "Add comprehensive error handling"
// "Convert to TypeScript with strict types"
// "Optimize for performance"
// "Add unit tests for this function"
// "Extract this logic into a separate function"
// "Convert to functional programming style"
```

#### Cmd+K Pro Tips

**1. Scope Control:**
```
No selection     → Edit current line/block
Small selection  → Edit selection only
Large selection  → Edit with full context
Cmd+A + Cmd+K    → Edit entire file
```

**2. Iterative Refinement:**
```
Cmd+K → "add error handling"
Review → Accept
Cmd+K → "add logging"
Review → Accept
Cmd+K → "add type hints"
```

**3. Multi-step Instructions:**
```
Cmd+K: "1. Add type hints
        2. Add docstring
        3. Add input validation
        4. Add unit test below"
```

### Chat Interface (Cmd+L)

#### Architecture

```
┌─────────────────────────────────────────────┐
│           Chat Interface System              │
├─────────────────────────────────────────────┤
│                                             │
│  Chat Panel (Right Sidebar)                 │
│  ├─ Message Thread                          │
│  ├─ Code Blocks (executable)                │
│  ├─ File References (@files)                │
│  ├─ Documentation (@docs)                   │
│  └─ Codebase Search (@codebase)             │
│                                             │
│  Context System                             │
│  ├─ @Files: specific file inclusion        │
│  ├─ @Folder: directory context              │
│  ├─ @Code: symbol/function reference        │
│  ├─ @Docs: documentation search             │
│  ├─ @Web: internet search                   │
│  └─ @Git: commit/diff context               │
│                                             │
│  Actions                                    │
│  ├─ Apply to File (one-click insert)       │
│  ├─ Create New File                         │
│  ├─ Run in Terminal                         │
│  └─ Add to Conversation                     │
│                                             │
└─────────────────────────────────────────────┘
```

#### @-Mentions System

**Available @ Commands:**

```
@Files          Include specific files
@Folder         Include directory contents
@Code           Reference functions/classes
@Docs           Search documentation
@Web            Search the internet
@Git            Include git context
@Codebase       Semantic search entire codebase
```

**Example Usage:**

```
Chat: "Look at @index.ts and @api/routes.ts - why is the 
       authentication failing?"

Context included:
├─ Full content of index.ts
├─ Full content of api/routes.ts
├─ Related auth imports
└─ .cursorrules (if present)

Chat: "Search @Codebase for all error handling patterns"

Returns:
├─ Semantic search results across all files
├─ Ranked by relevance
└─ Code snippets with context

Chat: "Use @Docs react hooks to explain useEffect"

Searches:
├─ React official documentation
├─ MDN if applicable
└─ Returns summarized answer with sources
```

#### Advanced Chat Features

**1. Composer Mode (Cmd+I)**

Long-form, multi-file editing interface:

```
┌─────────────────────────────────────────┐
│         Composer Interface              │
├─────────────────────────────────────────┤
│                                         │
│  Input Box (Large)                      │
│  "Create a REST API with:               │
│   - User authentication                 │
│   - CRUD endpoints                      │
│   - Database integration                │
│   - Error handling"                     │
│                                         │
│  Files to Create/Modify:                │
│  ☑ src/api/auth.ts                     │
│  ☑ src/api/users.ts                    │
│  ☑ src/db/schema.ts                    │
│  ☑ src/middleware/error.ts             │
│  ☐ tests/api.test.ts                   │
│                                         │
│  [Generate] [Cancel]                    │
│                                         │
└─────────────────────────────────────────┘
```

**2. Agent Mode**

Autonomous multi-step execution:

```
Enable: Settings → Features → Agent Mode ☑

Capabilities:
├─ Multi-file changes
├─ Terminal command execution
├─ Test running
├─ Git operations
├─ Package installation
└─ Iterative problem solving

Example:
You: "Set up a new React app with TypeScript, Tailwind, and tests"

Agent executes:
1. ✓ Create package.json with dependencies
2. ✓ Run npm install
3. ✓ Create tsconfig.json
4. ✓ Configure Tailwind
5. ✓ Create src/ structure
6. ✓ Set up Jest
7. ✓ Create example component with test
8. ✓ Verify build works
```

**3. Privacy Modes**

```json
// settings.json
{
  "cursor.privacy": {
    "telemetry": false,
    "codeIndexing": "local",  // or "cloud" or "off"
    "uploadForTraining": false
  }
}
```

---

## Context & Indexing

### Codebase Indexing

#### How It Works

```
┌─────────────────────────────────────────────┐
│         Indexing Architecture               │
├─────────────────────────────────────────────┤
│                                             │
│  1. File Discovery                          │
│     ├─ Scan workspace directories           │
│     ├─ Respect .gitignore                   │
│     ├─ Respect .cursorignore               │
│     └─ Filter by file type                  │
│                                             │
│  2. Content Processing                      │
│     ├─ Parse code (AST)                    │
│     ├─ Extract symbols                      │
│     ├─ Generate embeddings                  │
│     └─ Build dependency graph               │
│                                             │
│  3. Semantic Index                          │
│     ├─ Vector embeddings                    │
│     ├─ Symbol table                         │
│     ├─ Import/export graph                  │
│     └─ Documentation strings                │
│                                             │
│  4. Query System                            │
│     ├─ Natural language search              │
│     ├─ Symbol search                        │
│     ├─ Fuzzy matching                       │
│     └─ Relevance ranking                    │
│                                             │
└─────────────────────────────────────────────┘
```

#### Configuration

**Enable Indexing:**
```
Settings → Cursor Settings → Features
└─ Codebase Indexing: ☑ Enabled
   ├─ Index on startup: ☑
   ├─ Auto-update: ☑
   └─ Max file size: 1MB
```

**Exclude Files (.cursorignore):**
```bash
# .cursorignore (similar to .gitignore)
node_modules/
dist/
build/
*.log
.env
*.min.js
coverage/
.next/
.cache/
```

**Advanced Indexing Settings:**
```json
// .cursor/settings.json
{
  "indexing": {
    "enabled": true,
    "maxFileSize": 1048576,  // 1MB
    "maxFiles": 10000,
    "excludePatterns": [
      "**/node_modules/**",
      "**/dist/**",
      "**/*.min.js"
    ],
    "includePatterns": [
      "**/*.ts",
      "**/*.tsx",
      "**/*.js",
      "**/*.jsx",
      "**/*.py",
      "**/*.go",
      "**/*.rs"
    ],
    "updateStrategy": "incremental",  // or "full"
    "embeddingModel": "text-embedding-ada-002"
  }
}
```

#### Index Management

```bash
# View index status
Cmd+Shift+P → "Cursor: Show Index Status"

# Rebuild index
Cmd+Shift+P → "Cursor: Rebuild Index"

# Clear index
Cmd+Shift+P → "Cursor: Clear Index"

# Index specific folder
Right-click folder → "Index with Cursor"
```

### Context Window Management

#### Automatic Context Selection

Cursor automatically includes:

```
Priority 1 (Always included):
├─ Current file
├─ Cursor position & selection
├─ .cursorrules file
└─ Recent edits (last 5 minutes)

Priority 2 (Intelligently selected):
├─ Open tabs (weighted by recency)
├─ Imported/required files
├─ Type definitions
├─ Related test files
└─ Documentation strings

Priority 3 (On-demand via @-mentions):
├─ @Codebase search results
├─ @Folder contents
├─ @Docs external documentation
└─ @Web search results
```

#### Manual Context Control

**1. Pinned Context:**
```
Settings → Cursor Settings → Features
└─ Pinned Files for Context
   ├─ README.md
   ├─ .cursorrules
   └─ docs/architecture.md
```

**2. Context Size Limits:**
```json
{
  "cursor.contextWindow": {
    "maxTokens": 32000,        // Claude Sonnet limit
    "reserveForCompletion": 4000,
    "prioritization": "smart", // "smart" | "recency" | "manual"
    "includeGitContext": true
  }
}
```

**3. Context Viewer:**
```
Cmd+Shift+P → "Cursor: Show Context"

Displays:
├─ Files in context (with token counts)
├─ Why each file was included
├─ Total token usage
└─ Model limits
```

---

## Custom Rules & Prompts

### .cursorrules File

#### Purpose

`.cursorrules` is a project-specific configuration file that provides AI with context about your project's conventions, patterns, and preferences.

#### Location & Format

```
project-root/
└─ .cursorrules           # Project-wide rules

or

src/
└─ .cursorrules           # Directory-specific rules
```

Format: Markdown or plain text

#### Basic Structure

```markdown
# Project: E-commerce Platform

## Tech Stack
- Framework: Next.js 14 (App Router)
- Language: TypeScript (strict mode)
- Styling: Tailwind CSS
- Database: PostgreSQL with Prisma
- State: Zustand
- Testing: Vitest + React Testing Library

## Code Style

### TypeScript
- Use explicit return types for all functions
- Prefer interfaces over types for object shapes
- Use const assertions for literal types
- No any types allowed (use unknown instead)

### React
- Use functional components exclusively
- Prefer named exports over default exports
- Extract complex logic to custom hooks
- Keep components under 200 lines

### File Naming
- Components: PascalCase (UserProfile.tsx)
- Utilities: camelCase (formatDate.ts)
- Hooks: camelCase with 'use' prefix (useAuth.ts)
- Tests: ComponentName.test.tsx

## Project Structure
```
src/
├── app/              # Next.js app directory
├── components/       # Reusable React components
│   ├── ui/          # Base UI components
│   └── features/    # Feature-specific components
├── lib/             # Utilities and helpers
├── hooks/           # Custom React hooks
├── services/        # API and data services
├── types/           # TypeScript type definitions
└── utils/           # Pure utility functions
```

## Patterns & Conventions

### Error Handling
```typescript
// Always use custom error classes
class ValidationError extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'ValidationError';
  }
}

// Handle errors at route level
try {
  await dangerousOperation();
} catch (error) {
  if (error instanceof ValidationError) {
    return { error: error.message };
  }
  throw error; // Re-throw unexpected errors
}
```

### API Routes
```typescript
// Use typed response helpers
import { NextResponse } from 'next/server';

export async function GET(request: Request) {
  try {
    const data = await fetchData();
    return NextResponse.json(data);
  } catch (error) {
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    );
  }
}
```

### Database Queries
```typescript
// Always use Prisma Client
// Include relevant relations
// Use transactions for multi-step operations
const user = await prisma.user.findUnique({
  where: { id },
  include: {
    orders: {
      orderBy: { createdAt: 'desc' },
      take: 10
    }
  }
});
```

## Testing Standards
- Minimum 80% code coverage
- Test file co-located with source: Button.tsx → Button.test.tsx
- Use describe/it for test organization
- Mock external dependencies
- Test user behavior, not implementation

## Documentation
- JSDoc for all exported functions
- Inline comments for complex logic only
- README.md for each major feature directory
- Update CHANGELOG.md for significant changes

## Security
- Never commit .env files
- Use environment variables for all secrets
- Validate all user inputs
- Sanitize data before database insertion
- Use parameterized queries (Prisma handles this)

## Performance
- Use dynamic imports for code splitting
- Implement loading states for async operations
- Optimize images with Next.js Image component
- Minimize client-side JavaScript
- Use React.memo() for expensive components

## When Generating Code
1. Follow all conventions above
2. Include appropriate error handling
3. Add TypeScript types
4. Write accompanying tests if requested
5. Use existing patterns from the codebase
6. Ask for clarification if requirements are unclear
```

#### Advanced .cursorrules Examples

**Example 1: Python Data Science Project**

```markdown
# Machine Learning Pipeline Project

## Environment
- Python 3.11+
- Poetry for dependency management
- Black for formatting (line length: 100)
- Ruff for linting
- MyPy for type checking

## Project Structure
```
project/
├── src/
│   ├── data/          # Data loading and preprocessing
│   ├── models/        # Model definitions
│   ├── training/      # Training scripts
│   └── evaluation/    # Evaluation metrics
├── notebooks/         # Jupyter notebooks (exploration only)
├── tests/            # Unit and integration tests
└── scripts/          # Utility scripts
```

## Code Style

### Type Hints
Always use type hints:
```python
from typing import List, Dict, Optional
import pandas as pd
import numpy as np

def preprocess_data(
    df: pd.DataFrame,
    columns: List[str],
    strategy: str = "mean"
) -> pd.DataFrame:
    """Preprocess data by handling missing values."""
    pass
```

### Docstrings
Use Google style:
```python
def train_model(
    X: np.ndarray,
    y: np.ndarray,
    **kwargs
) -> object:
    """
    Train a machine learning model.
    
    Args:
        X: Feature matrix of shape (n_samples, n_features)
        y: Target vector of shape (n_samples,)
        **kwargs: Additional arguments for the model
    
    Returns:
        Trained model instance
        
    Raises:
        ValueError: If X and y shapes are incompatible
    """
    pass
```

### Data Validation
Use Pydantic for data validation:
```python
from pydantic import BaseModel, Field, validator

class TrainingConfig(BaseModel):
    learning_rate: float = Field(gt=0, lt=1)
    batch_size: int = Field(gt=0)
    epochs: int = Field(gt=0)
    
    @validator('learning_rate')
    def validate_lr(cls, v):
        if v > 0.1:
            print(f"Warning: High learning rate {v}")
        return v
```

## ML Best Practices
- Always set random seeds for reproducibility
- Use cross-validation for model evaluation
- Log experiments with MLflow
- Version datasets and models
- Profile code for performance bottlenecks
- Use NumPy/Pandas vectorized operations
- Avoid loops where possible

## Testing
- Test data preprocessing pipelines
- Test model inference (not training)
- Use pytest fixtures for common data
- Mock external API calls
- Test edge cases (empty data, NaN values)

## When Generating Code
1. Include type hints for all functions
2. Add comprehensive docstrings
3. Use vectorized operations
4. Add data validation
5. Include error handling for edge cases
6. Log important steps
7. Make hyperparameters configurable
```

**Example 2: Microservices Architecture**

```markdown
# Microservices Platform

## Architecture
- Language: Go 1.21+
- Framework: Gin (HTTP), gRPC
- Database: PostgreSQL (per service)
- Cache: Redis
- Message Queue: RabbitMQ
- Observability: Prometheus + Grafana
- Tracing: Jaeger

## Service Structure
```
service-name/
├── cmd/
│   └── main.go           # Entry point
├── internal/
│   ├── handler/          # HTTP/gRPC handlers
│   ├── service/          # Business logic
│   ├── repository/       # Data access
│   └── domain/           # Domain models
├── pkg/                  # Shared libraries
├── api/
│   ├── http/            # OpenAPI specs
│   └── grpc/            # Proto files
└── deployment/
    ├── Dockerfile
    └── k8s/             # Kubernetes manifests
```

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

// Use custom error types
type ValidationError struct {
    Field string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("%s: %s", e.Field, e.Message)
}
```

### Dependency Injection
```go
// Use interfaces for dependencies
type UserService struct {
    repo UserRepository
    cache Cache
    logger Logger
}

func NewUserService(
    repo UserRepository,
    cache Cache,
    logger Logger,
) *UserService {
    return &UserService{
        repo: repo,
        cache: cache,
        logger: logger,
    }
}
```

### Configuration
```go
// Use environment variables
type Config struct {
    Port        int    `env:"PORT" envDefault:"8080"`
    DatabaseURL string `env:"DATABASE_URL,required"`
    RedisURL    string `env:"REDIS_URL,required"`
}

// Validate on startup
func (c *Config) Validate() error {
    if c.Port < 1024 || c.Port > 65535 {
        return errors.New("invalid port number")
    }
    return nil
}
```

## API Design
- RESTful endpoints: /api/v1/resources
- gRPC for internal service communication
- Versioning in URL path
- Use standard HTTP status codes
- Include request IDs in responses
- Implement pagination for list endpoints
- Rate limiting on public endpoints

## Observability
```go
// Add metrics
httpDuration := prometheus.NewHistogramVec(
    prometheus.HistogramOpts{
        Name: "http_request_duration_seconds",
        Help: "HTTP request duration",
    },
    []string{"method", "endpoint", "status"},
)

// Add tracing
span, ctx := opentracing.StartSpanFromContext(
    ctx,
    "service.operation",
)
defer span.Finish()

// Structured logging
logger.Info("user created",
    zap.String("user_id", user.ID),
    zap.String("email", user.Email),
)
```

## Testing
- Table-driven tests
- Mock external dependencies
- Integration tests with testcontainers
- Test HTTP handlers with httptest
- Benchmark critical paths

## When Generating Code
1. Use interfaces for testability
2. Implement proper error handling
3. Add observability (metrics, logs, traces)
4. Include context.Context in all methods
5. Make services horizontally scalable
6. Add health check endpoints
7. Implement graceful shutdown
```

### Directory-Specific Rules

Create `.cursorrules` in subdirectories for specific contexts:

```
project/
├── .cursorrules                    # General project rules
├── src/
│   ├── components/
│   │   └── .cursorrules           # Component-specific rules
│   ├── api/
│   │   └── .cursorrules           # API-specific rules
│   └── utils/
│       └── .cursorrules           # Utility function rules
```

**Example: `src/components/.cursorrules`**
```markdown
# Component Development Rules

## Component Structure
```typescript
// Every component should follow this structure:

import React from 'react';
import { ComponentProps } from './types';
import styles from './Component.module.css';

interface Props extends ComponentProps {
  // Additional props
}

export const ComponentName: React.FC<Props> = ({ prop1, prop2 }) => {
  // Hooks at top
  const [state, setState] = useState();
  
  // Event handlers
  const handleClick = () => {};
  
  // Render
  return (
    <div className={styles.container}>
      {/* Content */}
    </div>
  );
};
```

## Accessibility
- Always include ARIA labels
- Ensure keyboard navigation
- Support screen readers
- Test with axe DevTools

## Performance
- Use React.memo for pure components
- Implement useMemo for expensive calculations
- Use useCallback for event handlers passed as props
- Lazy load heavy components

## Styling
- CSS Modules only (no inline styles)
- Mobile-first responsive design
- Use CSS variables for theming
- Follow BEM naming in CSS
```

---

## Model Selection & Configuration

### Available Models

#### Model Tiers

```
┌─────────────────────────────────────────────────┐
│              Cursor Model Options                │
├─────────────────────────────────────────────────┤
│                                                 │
│  Fast Models (Tab Autocomplete)                 │
│  ├─ GPT-3.5 Turbo                              │
│  ├─ Custom fine-tuned models                   │
│  └─ Response time: 100-300ms                   │
│                                                 │
│  Smart Models (Cmd+K, Chat)                    │
│  ├─ GPT-4o                                     │
│  ├─ Claude 3.5 Sonnet                          │
│  ├─ Claude 3 Opus                              │
│  └─ Response time: 1-5 seconds                 │
│                                                 │
│  Long Context Models (Codebase)                │
│  ├─ GPT-4 Turbo (128k context)                │
│  ├─ Claude 3.5 Sonnet (200k context)          │
│  └─ Gemini 1.5 Pro (1M context)               │
│                                                 │
└─────────────────────────────────────────────────┘
```

#### Model Selection UI

```
Settings → Cursor Settings → Models

Tab Autocomplete:
├─ Model: GPT-3.5 Turbo ▼
├─ Temperature: 0.2
└─ Max Tokens: 500

Cmd+K (Inline Edit):
├─ Model: Claude 3.5 Sonnet ▼
├─ Temperature: 0.0
└─ Max Tokens: 4000

Chat (Cmd+L):
├─ Model: GPT-4o ▼
│   Switch to: Claude 3.5 Sonnet
│   Switch to: GPT-4 Turbo
├─ Temperature: 0.7
└─ Max Tokens: 8000
```

### Model Configuration

#### Per-Feature Configuration

```json
// .cursor/settings.json
{
  "models": {
    "autocomplete": {
      "provider": "openai",
      "model": "gpt-3.5-turbo",
      "temperature": 0.2,
      "maxTokens": 500,
      "stopSequences": ["\n\n", "//", "#"]
    },
    "inlineEdit": {
      "provider": "anthropic",
      "model": "claude-3-5-sonnet-20241022",
      "temperature": 0.0,
      "maxTokens": 4000
    },
    "chat": {
      "provider": "openai",
      "model": "gpt-4o",
      "temperature": 0.7,
      "maxTokens": 8000,
      "allowModelSwitching": true
    }
  }
}
```

#### Custom Model Endpoints

```json
{
  "models": {
    "customEndpoints": [
      {
        "name": "Local LLaMA",
        "provider": "openai-compatible",
        "apiBase": "http://localhost:1234/v1",
        "apiKey": "not-needed",
        "models": ["llama-3-70b", "codellama-34b"]
      },
      {
        "name": "Azure OpenAI",
        "provider": "azure-openai",
        "apiBase": "https://YOUR_RESOURCE.openai.azure.com/",
        "apiKey": "${AZURE_OPENAI_KEY}",
        "deployment": "gpt-4-deployment"
      }
    ]
  }
}
```

#### Privacy-First Configuration

```json
{
  "models": {
    "localOnly": true,  // Use only local models
    "telemetry": false,
    "storage": {
      "codeSnippets": "local",  // "local" | "cloud" | "none"
      "conversations": "encrypted-local",
      "index": "local"
    }
  },
  "features": {
    "disableCloudFeatures": true,
    "codebaseIndexing": "local-only"
  }
}
```

### API Key Management

#### Configuration Locations

**Option 1: Settings UI**
```
Settings → Cursor Settings → API Keys
├─ OpenAI API Key: sk-...
├─ Anthropic API Key: sk-ant-...
└─ Custom Endpoint Key: ...
```

**Option 2: Environment Variables**
```bash
# ~/.bashrc or ~/.zshrc
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."

# Cursor will automatically detect these
```

**Option 3: Cursor Settings File**
```json
// ~/.cursor/settings.json
{
  "apiKeys": {
    "openai": "${OPENAI_API_KEY}",
    "anthropic": "${ANTHROPIC_API_KEY}"
  }
}
```

#### Usage Tracking

```
Settings → Cursor Settings → Usage

Current Billing Period:
├─ Requests: 1,250 / 2,000
├─ Tokens: 45M / 100M
├─ Cost: $12.50 / $20.00
└─ Resets: Dec 31, 2024

Usage by Feature:
├─ Tab Autocomplete: 35%
├─ Cmd+K: 25%
├─ Chat: 30%
└─ Codebase Indexing: 10%

Usage by Model:
├─ GPT-3.5: $2.50
├─ GPT-4o: $7.00
└─ Claude 3.5 Sonnet: $3.00
```

---

## Extensions & Integrations

### VSCode Extension Compatibility

Cursor is built on VSCode, so most VSCode extensions work:

#### Recommended Extensions

```
Essential:
├─ ESLint
├─ Prettier
├─ GitLens
├─ Error Lens
└─ Auto Rename Tag

Language Support:
├─ Python (Microsoft)
├─ Go
├─ Rust Analyzer
└─ Vue/Svelte/React specific tools

Productivity:
├─ Todo Tree
├─ Better Comments
├─ Path Intellisense
└─ Import Cost
```

#### Extensions That Enhance Cursor

**1. Custom Snippets**

```json
// .vscode/typescript.code-snippets
{
  "React Component with Cursor": {
    "prefix": "crc",
    "body": [
      "import React from 'react';",
      "",
      "interface ${1:Component}Props {",
      "  $2",
      "}",
      "",
      "export const ${1:Component}: React.FC<${1:Component}Props> = ({ $3 }) => {",
      "  // Use Cmd+L to ask Cursor to implement this component",
      "  return (",
      "    <div>",
      "      $0",
      "    </div>",
      "  );",
      "};",
      ""
    ],
    "description": "Create a React component ready for Cursor enhancement"
  }
}
```

**2. Task Runner Integration**

```json
// .vscode/tasks.json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Test with Coverage",
      "type": "shell",
      "command": "npm run test:coverage",
      "group": {
        "kind": "test",
        "isDefault": true
      },
      "presentation": {
        "reveal": "always",
        "panel": "new"
      }
    },
    {
      "label": "Ask Cursor to Fix Failing Tests",
      "type": "shell",
      "command": "cursor-cli chat 'Look at @test-results.txt and fix all failing tests'",
      "dependsOn": ["Test with Coverage"]
    }
  ]
}
```

### Git Integration

#### Cursor + Git Features

```
Built-in Git Features:
├─ Diff view with AI explanations
├─ Commit message generation
├─ Code review assistance
└─ Merge conflict resolution

Workflow Example:
1. Make changes
2. Cmd+L: "Review my changes and suggest improvements"
3. Cursor analyzes diff
4. Apply suggested changes
5. Cmd+L: "Generate a commit message for these changes"
6. Copy and commit
```

#### AI-Powered Commit Messages

```bash
# Manual command palette
Cmd+Shift+P → "Cursor: Generate Commit Message"

# Analyzes staged changes and generates:
"feat(auth): implement JWT refresh token rotation

- Add refresh token to user schema
- Implement token rotation on refresh
- Add expiry validation middleware
- Update authentication tests

Closes #123"
```

#### Code Review with Cursor

```
1. Open a pull request diff
2. Cmd+L: "Review this PR for:
   - Code quality issues
   - Security vulnerabilities
   - Performance problems
   - Missing tests
   - Documentation gaps"

3. Cursor provides:
   - Line-by-line analysis
   - Suggested improvements
   - Security warnings
   - Test coverage gaps
```

### Terminal Integration

#### AI Terminal Commands

```bash
# Enable terminal AI
Settings → Cursor Settings → Features
└─ Terminal AI: ☑ Enabled

# Usage in terminal:
$ # Convert these files to TypeScript
Ctrl+L (in terminal) → Cursor suggests:
$ for file in *.js; do mv "$file" "${file%.js}.ts"; done

$ # Find all TODO comments
Ctrl+L → Cursor suggests:
$ rg "TODO|FIXME" -n --color always

$ # Fix permission issues
Ctrl+L → Cursor suggests:
$ chmod +x scripts/*.sh
```

#### Command Generation

```
Terminal Panel → Cmd+L:

"Create a command to find all files larger than 100MB 
 and delete them after confirmation"

Cursor generates:
```bash
find . -type f -size +100M -exec ls -lh {} \; | \
  awk '{print $9}' | \
  while read file; do
    read -p "Delete $file? (y/n) " -n 1 -r
    echo
    if [[ $REPLY =~ ^[Yy]$ ]]; then
      rm "$file"
    fi
  done
```
```

### External Tool Integrations

#### Database Tools

```json
// .cursor/integrations.json
{
  "database": {
    "client": "pgcli",  // or "mycli", "litecli"
    "connectionString": "${DATABASE_URL}",
    "enableSchemaIntelliSense": true
  }
}

// Usage:
// Chat: "Show me the schema for the users table"
// Cursor executes: \d users (in PostgreSQL)
// Chat: "Generate a migration to add email_verified column"
// Cursor creates migration file with AI
```

#### Docker Integration

```
Chat: "@Dockerfile optimize this for production"

Cursor analyzes and suggests:
- Multi-stage builds
- Layer caching optimization
- Security best practices
- Minimal base images

Chat: "Create docker-compose for this project"

Cursor generates:
- Main application service
- Database service
- Redis cache
- Nginx reverse proxy
- Volume configurations
```

---

## Advanced Configuration

### Performance Optimization

#### Reduce Latency

```json
// .cursor/settings.json
{
  "performance": {
    "autocomplete": {
      "debounceMs": 150,  // Delay before triggering (default: 300)
      "cacheSize": 1000,  // Number of cached suggestions
      "prefetch": true    // Prefetch likely completions
    },
    "indexing": {
      "workers": 4,       // Parallel indexing workers
      "batchSize": 100,   // Files per batch
      "incremental": true // Only index changes
    },
    "memory": {
      "maxHeapSize": "4096m",
      "gcStrategy": "aggressive"
    }
  }
}
```

#### Optimize for Large Codebases

```json
{
  "largeCodebase": {
    "enabled": true,
    "thresholds": {
      "fileCount": 10000,
      "totalSize": "500MB"
    },
    "optimizations": {
      "lazyIndexing": true,
      "selectiveContext": true,
      "compressionLevel": 6
    },
    "excludeFromIndex": [
      "**/node_modules/**",
      "**/dist/**",
      "**/build/**",
      "**/*.min.js",
      "**/*.map"
    ]
  }
}
```

### Multi-Project Setup

#### Workspace Configuration

```
workspace/
├── .cursor/
│   └── workspace.json       # Workspace-level settings
├── project-a/
│   ├── .cursorrules
│   └── .cursor/
│       └── settings.json    # Project A settings
└── project-b/
    ├── .cursorrules
    └── .cursor/
        └── settings.json    # Project B settings
```

**workspace.json:**
```json
{
  "projects": {
    "project-a": {
      "models": {
        "chat": "gpt-4o",
        "autocomplete": "gpt-3.5-turbo"
      },
      "context": {
        "maxFiles": 50
      }
    },
    "project-b": {
      "models": {
        "chat": "claude-3-5-sonnet-20241022",
        "autocomplete": "gpt-3.5-turbo"
      },
      "context": {
        "maxFiles": 100,
        "pinned": ["README.md", "API_SPEC.md"]
      }
    }
  }
}
```

### Security & Privacy

#### Sensitive File Protection

```json
// .cursor/security.json
{
  "protection": {
    "excludeFromAI": [
      "**/.env*",
      "**/secrets/**",
      "**/*secret*.json",
      "**/credentials/**",
      "**/*.pem",
      "**/*.key"
    ],
    "redactPatterns": [
      {
        "pattern": "api[_-]?key\\s*=\\s*['\"]([^'\"]+)['\"]",
        "replacement": "api_key='REDACTED'"
      },
      {
        "pattern": "password\\s*=\\s*['\"]([^'\"]+)['\"]",
        "replacement": "password='REDACTED'"
      }
    ],
    "alerts": {
      "onSensitiveFileOpen": true,
      "onAPIKeyDetection": true
    }
  }
}
```

#### Data Residency

```json
{
  "privacy": {
    "mode": "strict",  // "strict" | "balanced" | "permissive"
    "dataResidency": {
      "region": "us-east-1",
      "storageLocation": "local",
      "codeSnippetsSharing": false,
      "telemetry": "minimal"  // "none" | "minimal" | "full"
    },
    "indexing": {
      "cloudBackup": false,
      "encryptionAtRest": true,
      "encryptionInTransit": true
    }
  }
}
```

### Keyboard Shortcuts Customization

```json
// keybindings.json
[
  {
    "key": "cmd+shift+k",
    "command": "cursor.chat.open",
    "when": "editorTextFocus"
  },
  {
    "key": "cmd+shift+l",
    "command": "cursor.inline.generate",
    "when": "editorHasSelection"
  },
  {
    "key": "cmd+shift+.",
    "command": "cursor.composer.open",
    "when": "!editorReadonly"
  },
  {
    "key": "cmd+shift+/",
    "command": "cursor.explainCode",
    "when": "editorHasSelection"
  },
  {
    "key": "cmd+shift+t",
    "command": "cursor.generateTests",
    "when": "editorTextFocus"
  }
]
```

### Language-Specific Settings

```json
// settings.json
{
  "[python]": {
    "cursor.autocomplete.enabled": true,
    "cursor.inline.model": "gpt-4o",
    "cursor.contextWindow": {
      "includeRelatedFiles": true,
      "maxFiles": 10
    }
  },
  "[typescript]": {
    "cursor.autocomplete.enabled": true,
    "cursor.inline.model": "claude-3-5-sonnet-20241022",
    "cursor.contextWindow": {
      "includeTypeDefinitions": true,
      "maxFiles": 15
    }
  },
  "[go]": {
    "cursor.autocomplete.enabled": true,
    "cursor.inline.temperature": 0.0,
    "cursor.contextWindow": {
      "includeInterfaces": true,
      "maxFiles": 8
    }
  }
}
```

---

## Complete Workflow Examples

### Example 1: Building a REST API from Scratch

#### Workflow

```
Step 1: Project Setup
─────────────────────
Cmd+I (Composer): "Create a REST API project with:
  - Node.js + Express + TypeScript
  - PostgreSQL with Prisma
  - JWT authentication
  - Error handling middleware
  - Winston logging
  - Jest testing
  - ESLint + Prettier"

Cursor generates:
├─ package.json (with all dependencies)
├─ tsconfig.json
├─ .eslintrc.json
├─ .prettierrc
├─ src/
│   ├─ server.ts
│   ├─ app.ts
│   ├─ config/
│   ├─ middleware/
│   ├─ routes/
│   ├─ controllers/
│   ├─ services/
│   └─ utils/
├─ prisma/
│   └─ schema.prisma
├─ tests/
└─ .env.example


Step 2: Create .cursorrules
────────────────────────────
Create: .cursorrules

Content:
```markdown
# REST API Project

## Tech Stack
- Runtime: Node.js 20+
- Framework: Express 4.x
- Language: TypeScript 5.x
- Database: PostgreSQL 15+
- ORM: Prisma 5.x
- Auth: JWT
- Testing: Jest + Supertest

## Code Style
- Use explicit types
- No default exports
- Async/await over promises
- Proper error handling

## Structure
- Controllers: Handle HTTP requests/responses
- Services: Business logic
- Repository: Data access (Prisma)
- Middleware: Cross-cutting concerns
```

Step 3: Define Database Schema
───────────────────────────────
Open: prisma/schema.prisma

Cmd+L: "Create a schema for a blog API with:
  - Users (id, email, password, name, createdAt)
  - Posts (id, title, content, published, authorId, createdAt)
  - Comments (id, content, postId, authorId, createdAt)
  
Include proper relations and indexes"

Cursor generates complete Prisma schema with:
- Models with proper types
- Relations (1-to-many, many-to-1)
- Indexes for foreign keys
- Timestamps


Step 4: Generate Database Client
─────────────────────────────────
Terminal:
$ npx prisma generate
$ npx prisma db push

Cmd+L: "Create a Prisma client singleton in src/utils/prisma.ts"


Step 5: Build Authentication
─────────────────────────────
Cmd+I: "Create authentication system:
  1. POST /auth/register (validate, hash password, create user)
  2. POST /auth/login (validate, verify password, generate JWT)
  3. Authentication middleware
  4. Password validation utility
  5. Unit tests for all"

Cursor creates:
├─ src/controllers/auth.controller.ts
├─ src/services/auth.service.ts
├─ src/middleware/auth.middleware.ts
├─ src/utils/password.ts
├─ src/utils/jwt.ts
└─ tests/auth.test.ts


Step 6: Implement Posts CRUD
─────────────────────────────
Select: src/routes/

Cmd+K: "Create CRUD routes for posts:
  - GET /posts (list all, with pagination)
  - GET /posts/:id (get one)
  - POST /posts (create, auth required)
  - PUT /posts/:id (update, auth + ownership required)
  - DELETE /posts/:id (delete, auth + ownership required)"

Cursor generates:
├─ src/routes/posts.routes.ts
├─ src/controllers/posts.controller.ts
├─ src/services/posts.service.ts
├─ src/middleware/ownership.middleware.ts
└─ tests/posts.test.ts


Step 7: Add Error Handling
───────────────────────────
Cmd+L: "Create comprehensive error handling:
  1. Custom error classes (ValidationError, AuthError, NotFoundError)
  2. Global error middleware
  3. Request validation middleware using Zod
  4. Async handler wrapper"

Review generated code
Accept all → Cursor creates complete error handling system


Step 8: Add Logging
────────────────────
Cmd+L: "Set up Winston logger with:
  - Console transport (development)
  - File transport (production)
  - Request logging middleware
  - Different log levels
  - Structured logging"


Step 9: Testing
────────────────
Select: tests/

Cmd+K: "Generate comprehensive integration tests for:
  - Authentication flow
  - Posts CRUD operations
  - Error cases
  - Edge cases (unauthorized, not found, etc.)
  
Use Supertest and Jest"


Step 10: Documentation
──────────────────────
Cmd+I: "Generate:
  1. README.md with setup instructions
  2. API.md with endpoint documentation
  3. OpenAPI/Swagger spec
  4. JSDoc comments for all exported functions"


Step 11: Run & Verify
──────────────────────
Terminal:
$ npm install
$ npm run dev

Cmd+L: "Create a test script in scripts/test-api.sh that:
  1. Registers a test user
  2. Logs in
  3. Creates a post
  4. Updates the post
  5. Deletes the post
  
Use curl or httpie"

Terminal:
$ chmod +x scripts/test-api.sh
$ ./scripts/test-api.sh

✓ All tests pass
✓ API fully functional
```

**Total Time:** ~20-30 minutes (vs. hours manually)

### Example 2: Refactoring Legacy Code

#### Workflow

```
Scenario: Refactor a legacy React class component to modern hooks

Step 1: Analyze Existing Code
──────────────────────────────
Open: src/components/UserProfile.jsx

Cmd+L: "@UserProfile.jsx Analyze this component and identify:
  - Anti-patterns
  - Performance issues
  - Testing difficulties
  - Accessibility problems"

Cursor identifies:
├─ Using deprecated lifecycle methods
├─ Direct DOM manipulation
├─ Prop drilling (3+ levels)
├─ No error boundaries
├─ Missing accessibility attributes
└─ Hard to test (tightly coupled)


Step 2: Create Refactoring Plan
────────────────────────────────
Cmd+L: "Create a step-by-step refactoring plan to modernize this component"

Cursor generates plan:
1. Convert class to functional component
2. Replace lifecycle methods with hooks
3. Extract custom hooks for complex logic
4. Implement proper error handling
5. Add TypeScript types
6. Fix accessibility issues
7. Add tests
8. Update related components


Step 3: Convert to Functional Component
────────────────────────────────────────
Select entire UserProfile class

Cmd+K: "Convert this class component to a functional component with hooks.
  - componentDidMount → useEffect
  - componentDidUpdate → useEffect with dependencies
  - componentWillUnmount → useEffect cleanup
  - this.state → useState
  - Keep all functionality identical"

Cursor generates modern component


Step 4: Extract Custom Hooks
─────────────────────────────
Select: Data fetching logic

Cmd+K: "Extract this into a custom hook called useUserData with:
  - Loading state
  - Error handling
  - Automatic retries
  - TypeScript types"

Cursor creates: src/hooks/useUserData.ts


Step 5: Add TypeScript
──────────────────────
Rename: UserProfile.jsx → UserProfile.tsx

Cmd+K: "Add complete TypeScript types:
  - Props interface
  - State types
  - API response types
  - Event handler types
  
Use strict mode"


Step 6: Improve Accessibility
──────────────────────────────
Cmd+L: "Audit @UserProfile.tsx for WCAG 2.1 AA compliance and fix all issues"

Cursor adds:
├─ ARIA labels
├─ Keyboard navigation
├─ Focus management
├─ Screen reader support
└─ Color contrast fixes


Step 7: Add Error Boundary
───────────────────────────
Cmd+I: "Create an error boundary component and wrap UserProfile"

Cursor creates:
├─ src/components/ErrorBoundary.tsx
└─ Updates parent component to use boundary


Step 8: Write Tests
────────────────────
Cmd+I: "Generate comprehensive tests for UserProfile using:
  - React Testing Library
  - Mock Service Worker for API
  - Test user interactions
  - Test loading states
  - Test error states
  - Test accessibility"

Cursor creates: src/components/UserProfile.test.tsx


Step 9: Performance Optimization
─────────────────────────────────
Select: UserProfile component

Cmd+L: "Optimize this component for performance:
  - Identify unnecessary re-renders
  - Add React.memo where appropriate
  - Optimize useEffect dependencies
  - Add useMemo for expensive calculations
  - Add useCallback for event handlers"


Step 10: Documentation
──────────────────────
Cmd+K: "Add comprehensive JSDoc documentation including:
  - Component description
  - Props documentation
  - Usage examples
  - Notes about behavior"


Step 11: Update Related Components
───────────────────────────────────
Cmd+L: "Find all components that import @UserProfile and update them for the new API"

Cursor finds and updates:
├─ src/pages/Dashboard.tsx
├─ src/pages/Settings.tsx
└─ src/components/UserList.tsx


Step 12: Run Tests
───────────────────
Terminal:
$ npm test

Cmd+L if tests fail: "Look at the test output and fix the failing tests"
```

**Result:**
- Legacy code → Modern React with hooks
- No TypeScript → Full TypeScript
- No tests → 95% test coverage
- Accessibility issues → WCAG AA compliant
- Difficult to maintain → Clean, documented code

### Example 3: Debugging Complex Issue

#### Workflow

```
Scenario: Production bug - API returns 500 errors intermittently

Step 1: Gather Information
───────────────────────────
Cmd+L: "Help me debug an issue. The API is returning 500 errors 
        intermittently. About 5% of requests fail. Where should I start?"

Cursor suggests:
1. Check error logs
2. Look for race conditions
3. Check database connection pool
4. Review recent changes
5. Check resource limits


Step 2: Analyze Logs
─────────────────────
Upload: production-errors.log

Cmd+L: "@production-errors.log Analyze these errors and identify patterns"

Cursor identifies:
- All errors are "Connection pool exhausted"
- Happens during peak traffic
- Related to database queries that aren't releasing connections


Step 3: Find the Bug
─────────────────────
Cmd+L: "@Codebase search for all database queries that might not 
        release connections properly"

Cursor finds:
├─ src/services/analytics.service.ts (suspicious)
├─ src/services/reports.service.ts (suspicious)
└─ 15 other files (look okay)


Step 4: Review Suspicious Code
───────────────────────────────
Open: src/services/analytics.service.ts

Cmd+L: "Review this file for database connection leaks"

Cursor identifies:
```typescript
// BUG: Connection not released on error
async getAnalytics(userId: string) {
  const connection = await pool.getConnection();
  try {
    const data = await connection.query('SELECT ...');
    connection.release(); // Only released on success!
    return data;
  } catch (error) {
    // Connection never released!
    throw error;
  }
}
```

Step 5: Fix the Bug
────────────────────
Select: Buggy function

Cmd+K: "Fix this connection leak by ensuring connection.release() 
        is always called, even on error"

Cursor generates:
```typescript
async getAnalytics(userId: string) {
  const connection = await pool.getConnection();
  try {
    const data = await connection.query('SELECT ...');
    return data;
  } catch (error) {
    logger.error('Analytics query failed', error);
    throw error;
  } finally {
    connection.release(); // Always released
  }
}
```


Step 6: Find All Similar Bugs
──────────────────────────────
Cmd+L: "@Codebase find all functions that get a database connection 
        but don't use finally to release it"

Cursor finds 3 more instances


Step 7: Fix All Instances
──────────────────────────
For each file:
  Select buggy code → Cmd+K → "Add finally block to release connection"


Step 8: Add Safeguards
───────────────────────
Cmd+I: "Create a database connection wrapper that:
  - Automatically releases connections
  - Logs connection acquisition/release
  - Tracks connection pool usage
  - Alerts if connections held too long"

Cursor creates: src/utils/db-connection.ts


Step 9: Refactor to Use Wrapper
────────────────────────────────
Cmd+L: "Refactor all database queries to use the new connection wrapper"

Cursor updates all files to use safe wrapper


Step 10: Add Monitoring
────────────────────────
Cmd+I: "Add Prometheus metrics for:
  - Connection pool size
  - Active connections
  - Connection wait time
  - Connection errors"


Step 11: Write Tests
─────────────────────
Cmd+I: "Create integration tests that verify:
  - Connections are always released
  - Pool doesn't exhaust under load
  - Errors are handled properly
  
Use connection pool mocks"


Step 12: Deploy & Monitor
──────────────────────────
Deploy fix to staging
Monitor connection pool metrics
Load test
Deploy to production
Monitor for 48 hours
```

**Result:**
- Bug identified in 10 minutes
- Fixed across entire codebase
- Added safeguards to prevent recurrence
- Comprehensive monitoring added

---

## Best Practices

### 1. Code Completion

**Do:**
- Review suggestions before accepting
- Use partial accepts (Cmd+→) for precision
- Disable in Markdown/documentation files if distracting
- Keep context clean (close unused files)
- Write clear function names and comments

**Don't:**
- Blindly accept every suggestion
- Rely solely on AI (understand the code)
- Disable syntax checking
- Accept suggestions in sensitive files (.env, keys)

### 2. Inline Editing (Cmd+K)

**Do:**
- Be specific in instructions
- Use iterative refinement
- Review diffs carefully
- Test changes immediately
- Use for repetitive refactoring

**Don't:**
- Make too many changes at once
- Skip code review
- Use for critical security code without verification
- Forget to run tests after changes

### 3. Chat Interface

**Do:**
- Use @-mentions for accurate context
- Ask for explanations of generated code
- Request tests alongside implementation
- Save useful conversations
- Use Composer for multi-file tasks

**Don't:**
- Include too much irrelevant context
- Assume AI knows your entire codebase
- Skip verification of facts/patterns
- Share sensitive information in chat

### 4. Context Management

**Do:**
- Keep .cursorrules updated
- Close irrelevant files
- Use .cursorignore for large files
- Pin important documentation
- Organize codebase logically

**Don't:**
- Include node_modules in context
- Let index get stale (rebuild if needed)
- Include binary files unnecessarily
- Over-index (performance impact)

### 5. .cursorrules

**Do:**
- Be specific and concise
- Include code examples
- Update when patterns change
- Document exceptions
- Version control the file

**Don't:**
- Write a novel (keep it scannable)
- Include outdated information
- Make rules too restrictive
- Forget to test effectiveness

### 6. Model Selection

**Do:**
- Use fast models for autocomplete
- Use smart models for complex tasks
- Switch models based on context
- Monitor usage and costs
- Test different models for your use case

**Don't:**
- Use expensive models unnecessarily
- Forget to set temperature appropriately
- Ignore model context limits
- Use same model for everything

### 7. Security & Privacy

**Do:**
- Use .cursorignore for sensitive files
- Enable privacy mode if needed
- Review generated code for vulnerabilities
- Keep API keys in environment variables
- Audit what's sent to AI

**Don't:**
- Include credentials in context
- Share API keys in chat
- Trust AI-generated security code blindly
- Disable all privacy features without reason

### 8. Performance

**Do:**
- Optimize for large codebases
- Use selective indexing
- Close unused tabs
- Restart Cursor if it gets slow
- Monitor resource usage

**Don't:**
- Index everything indiscriminately
- Keep hundreds of files open
- Ignore performance settings
- Run on underpowered machines without optimization

### 9. Testing

**Do:**
- Request tests with implementations
- Verify AI-generated tests
- Use AI to explain test failures
- Generate edge case tests
- Update tests when refactoring

**Don't:**
- Skip test verification
- Assume 100% coverage means quality
- Generate tests without understanding them
- Forget to run tests after AI changes

### 10. Collaboration

**Do:**
- Share .cursorrules with team
- Document AI-assisted workflows
- Review AI code in PRs
- Use consistent prompting patterns
- Share effective prompts with team

**Don't:**
- Assume everyone uses Cursor
- Skip code review for AI code
- Create team-specific rules that conflict
- Forget to communicate AI usage

---

## Architecture Patterns

### Pattern 1: TDD with AI

```
1. Write test (manually or with AI)
2. Run test (should fail)
3. Use Cmd+K: "Make this test pass"
4. Review implementation
5. Refactor if needed
6. Repeat

Example:
// tests/calculator.test.ts
test('should add two numbers', () => {
  expect(add(2, 3)).toBe(5);
});

// Select test → Cmd+K: "Implement the add function to make this test pass"
// Cursor creates implementation in src/calculator.ts
```

### Pattern 2: Documentation-Driven Development

```
1. Write detailed documentation/spec
2. Use @docs in chat to reference it
3. Generate implementation
4. Iterate based on spec

Example:
// docs/api-spec.md
## User Registration Endpoint
POST /api/users/register
- Validates email format
- Checks password strength (min 8 chars, 1 number, 1 special)
- Hashes password with bcrypt
- Creates user in database
- Returns JWT token

// Chat: "@api-spec.md implement the user registration endpoint 
//       following this specification exactly"
```

### Pattern 3: Incremental Migration

```
1. Identify migration path
2. Create .cursorrules for new patterns
3. Migrate one file at a time
4. Use AI to update related files
5. Test after each step

Example: JavaScript → TypeScript
1. Rename .js → .ts
2. Cmd+K: "Add TypeScript types"
3. Fix type errors
4. Update imports in other files
5. Run tests
6. Repeat for next file
```

### Pattern 4: AI Pair Programming

```
Developer writes logic skeleton
↓
AI fills in implementation
↓
Developer reviews and tests
↓
AI generates tests
↓
Developer reviews tests
↓
AI refactors based on feedback
↓
Developer approves

This ensures:
- Human oversight
- AI efficiency
- Quality code
- Good tests
```

---

## Troubleshooting

### Common Issues

**Issue: Autocomplete suggestions are slow**
```
Solution:
1. Settings → Cursor Settings → Features
   └─ Increase debounce delay (300ms → 500ms)
2. Close unused files
3. Rebuild index: Cmd+Shift+P → "Cursor: Rebuild Index"
4. Reduce context window size
```

**Issue: Chat gives irrelevant responses**
```
Solution:
1. Use specific @-mentions
2. Update .cursorrules
3. Close irrelevant files
4. Clear chat and start new conversation
5. Be more specific in prompts
```

**Issue: Index not updating**
```
Solution:
1. Cmd+Shift+P → "Cursor: Show Index Status"
2. Check for errors
3. Rebuild: "Cursor: Rebuild Index"
4. Check .cursorignore patterns
5. Restart Cursor
```

**Issue: High API costs**
```
Solution:
1. Settings → Usage → Review breakdown
2. Disable autocomplete for large files
3. Use cheaper models for simple tasks
4. Reduce context window size
5. Close unused files
```

**Issue: Generated code has bugs**
```
Solution:
1. Be more specific in prompts
2. Include examples in .cursorrules
3. Request tests alongside implementation
4. Use iterative refinement
5. Switch to more capable model
```

**Issue: Privacy concerns**
```
Solution:
1. Settings → Privacy → Strict mode
2. Add sensitive files to .cursorignore
3. Use local-only models
4. Disable telemetry
5. Review what's sent: Settings → Privacy → View Data
```

---

## Summary

### Feature Quick Reference

| Feature | Trigger | Best For | Model |
|---------|---------|----------|-------|
| **Tab Autocomplete** | Automatic/Tab | Fast completions, boilerplate | GPT-3.5 |
| **Cmd+K Inline** | Cmd/Ctrl+K | In-place edits, refactoring | Claude/GPT-4 |
| **Chat** | Cmd/Ctrl+L | Explanations, complex tasks | GPT-4o/Claude |
| **Composer** | Cmd/Ctrl+I | Multi-file generation | GPT-4o |
| **@-Mentions** | Type @ in chat | Precise context control | N/A |
| **Agent Mode** | Enable in settings | Autonomous multi-step tasks | GPT-4o |

### When to Use What

**Use Tab Autocomplete when:** Writing repetitive code, implementing obvious patterns, filling in boilerplate.

**Use Cmd+K when:** Refactoring existing code, adding features to functions, fixing specific issues.

**Use Chat when:** Learning about code, getting explanations, planning architecture, debugging.

**Use Composer when:** Creating new features from scratch, generating multiple files, scaffolding projects.

**Use .cursorrules when:** Enforcing patterns, documenting conventions, improving AI accuracy.

### Workflow Recommendations

**Small Tasks (< 1 hour):**
1. Use Tab autocomplete for speed
2. Cmd+K for specific edits
3. Chat for questions

**Medium Tasks (1-4 hours):**
1. Write .cursorrules
2. Use Composer for scaffolding
3. Chat for guidance
4. Cmd+K for refinement
5. Generate tests

**Large Tasks (days/weeks):**
1. Detailed .cursorrules
2. Architecture planning in Chat
3. Incremental implementation with Composer
4. Regular testing and review
5. Documentation generation
6. Team collaboration

### Next Steps

1. Install Cursor and configure API keys
2. Create your first .cursorrules file
3. Practice with Tab autocomplete and Cmd+K
4. Experiment with @-mentions in Chat
5. Try Composer for a small project
6. Customize settings for your workflow
7. Share best practices with your team

---

## Additional Resources

- **Cursor Documentation**: https://cursor.sh/docs
- **Cursor Forum**: https://forum.cursor.sh
- **VSCode Marketplace**: https://marketplace.visualstudio.com
- **Community Examples**: https://github.com/topics/cursorrules
- **AI Coding Best Practices**: https://cursor.sh/blog

---

*Last Updated: December 2024*
*Document Version: 1.0.0*
