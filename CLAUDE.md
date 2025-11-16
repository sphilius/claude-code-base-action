# CLAUDE.md

## Project Overview

**Claude Code Base Action** is a GitHub Action that enables running Claude Code within GitHub Actions workflows. This is a foundational action designed for developers who want to build custom AI-powered workflows.

### Key Differentiator

This is the **base action** for building custom workflows, distinct from the full-featured [claude-code-action](https://github.com/anthropics/claude-code-action) which provides out-of-the-box issue and PR automation with @claude mentions.

## Common Commands

### Development Commands

- `bun install` - Install dependencies
- `bun test` - Run all tests
- `bun run typecheck` - Type check the code
- `bun run format` - Format code with Prettier
- `bun run format:check` - Check code formatting without modifying files

### Action Testing

- `./test-local.sh` - Test action locally using `act` (installs act via Homebrew if needed)
- `bun test test/prepare-prompt.test.ts` - Run specific test file
- `bun test test/validate-env.test.ts` - Test environment validation
- `bun test test/run-claude.test.ts` - Test Claude execution configuration

## Architecture Overview

This GitHub Action orchestrates Claude Code execution within CI/CD pipelines using a composite action pattern.

### Core Components

#### 1. Action Definition (`action.yml`)
- Defines all inputs (prompts, tools, timeouts, authentication)
- Defines outputs (conclusion status, execution log file path)
- Orchestrates the composite action steps:
  - Node.js 18 setup
  - Bun 1.2.11 runtime installation
  - Dependency installation
  - Claude Code CLI installation (@anthropic-ai/claude-code@1.0.2)
  - Action execution via Bun

#### 2. Main Entry Point (`src/index.ts`)
- Validates environment variables based on selected provider
- Prepares prompt (inline or from file)
- Executes Claude Code with configured options
- Handles errors and sets appropriate exit codes

#### 3. Prompt Preparation (`src/prepare-prompt.ts`)
- Validates prompt input (exactly one of `prompt` or `prompt_file` required)
- Creates temporary prompt file at `/tmp/claude-action/prompt.txt` for inline prompts
- Validates file existence and non-empty content for file-based prompts
- Returns configuration with prompt type and path

#### 4. Environment Validation (`src/validate-env.ts`)
- Ensures mutually exclusive provider selection (Anthropic API, Bedrock, or Vertex)
- Validates required credentials for each provider:
  - **Anthropic API**: Requires `ANTHROPIC_API_KEY`
  - **AWS Bedrock**: Requires `AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
  - **Google Vertex AI**: Requires `ANTHROPIC_VERTEX_PROJECT_ID`, `CLOUD_ML_REGION`
- Provides clear, actionable error messages for missing credentials

#### 5. Claude Execution (`src/run-claude.ts`)
- Creates named pipe (`/tmp/claude_prompt_pipe`) for IPC using `mkfifo`
- Configures Claude CLI arguments:
  - Base args: `-p --verbose --output-format stream-json`
  - Optional: `--allowedTools`, `--disallowedTools`, `--max-turns`, `--mcp-config`
- Spawns cat process to pipe prompt to Claude
- Spawns Claude process with configured arguments
- Captures and pretty-prints JSON streaming output
- Enforces timeout (default 10 minutes) with graceful termination (SIGTERM → SIGKILL)
- Processes output using `jq` and saves to `/tmp/claude-execution-output.json`
- Sets GitHub Actions outputs: `conclusion` (success/failure) and `execution_file` path
- Cleans up named pipes and processes on completion

### Key Design Patterns

#### Named Pipe IPC
Uses Unix named pipes for inter-process communication between the prompt source and Claude process. This enables streaming input without file descriptor limitations.

#### JSON Streaming Output
Claude Code outputs execution logs as newline-delimited JSON objects. The action:
1. Captures each JSON line from stdout
2. Pretty-prints for human readability in CI logs
3. Aggregates into a JSON array using `jq -s '.'`
4. Saves to persistent execution file for downstream consumption

#### Composite Action Pattern
Leverages GitHub Actions composite actions to:
- Avoid building/compiling action code
- Use Bun runtime for fast TypeScript execution
- Install Claude Code CLI dynamically
- Support multiple Node.js/Bun versions

#### Provider-Agnostic Design
Supports three authentication methods:
1. **Anthropic API** (default): Direct API access via API key
2. **AWS Bedrock**: OIDC authentication with automatic base URL construction
3. **Google Vertex AI**: OIDC authentication via workload identity

## Provider Authentication

### 1. Anthropic API (Default)
**Required Input:** `anthropic_api_key`

```yaml
- uses: anthropics/claude-code-base-action@beta
  with:
    prompt: "Your task"
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

### 2. AWS Bedrock
**Required Setup:**
- Configure OIDC authentication using `aws-actions/configure-aws-credentials`
- Set `use_bedrock: true`
- Use Bedrock-specific model format (e.g., `anthropic.claude-3-7-sonnet-20250219-v1:0`)

**Environment Variables:**
- `AWS_REGION` (required)
- `AWS_ACCESS_KEY_ID` (required, from OIDC)
- `AWS_SECRET_ACCESS_KEY` (required, from OIDC)
- `AWS_SESSION_TOKEN` (optional, from OIDC)
- `ANTHROPIC_BEDROCK_BASE_URL` (optional, auto-constructed as `https://bedrock-runtime.{AWS_REGION}.amazonaws.com`)

**Key Feature:** Automatically uses cross-region inference profiles for supported models.

```yaml
- name: Configure AWS Credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
    aws-region: us-west-2

- uses: anthropics/claude-code-base-action@beta
  with:
    prompt: "Your task"
    use_bedrock: "true"
    model: "anthropic.claude-3-7-sonnet-20250219-v1:0"
```

### 3. Google Vertex AI
**Required Setup:**
- Configure workload identity using `google-github-actions/auth`
- Set `use_vertex: true`
- Use Vertex-specific model format (e.g., `claude-3-7-sonnet@20250219`)

**Environment Variables:**
- `ANTHROPIC_VERTEX_PROJECT_ID` (required)
- `CLOUD_ML_REGION` (required)
- `GOOGLE_APPLICATION_CREDENTIALS` (optional, from auth)
- `ANTHROPIC_VERTEX_BASE_URL` (optional)

```yaml
- name: Authenticate to Google Cloud
  uses: google-github-actions/auth@v2
  with:
    workload_identity_provider: ${{ secrets.GCP_WORKLOAD_IDENTITY_PROVIDER }}
    service_account: ${{ secrets.GCP_SERVICE_ACCOUNT }}

- uses: anthropics/claude-code-base-action@beta
  with:
    prompt: "Your task"
    use_vertex: "true"
    model: "claude-3-7-sonnet@20250219"
```

## Testing Strategy

### Unit Tests
**Location:** `test/` directory
**Framework:** Bun's built-in test runner
**Coverage:**

1. **Prompt Preparation** (`test/prepare-prompt.test.ts`)
   - Inline prompt file creation
   - External prompt file validation
   - Mutual exclusivity enforcement
   - Empty file detection
   - File existence validation

2. **Environment Validation** (`test/validate-env.test.ts`)
   - Provider-specific credential validation
   - Mutual exclusivity of providers
   - Required vs optional environment variables
   - Error message formatting

3. **Claude Execution Config** (`test/run-claude.test.ts`)
   - Argument preparation
   - Tool filtering (allowed/disallowed)
   - Max turns configuration
   - MCP config path handling
   - Argument ordering

### Integration Tests
**Location:** `.github/workflows/test-action.yml`
**Trigger:** Push to main, PRs, manual workflow dispatch
**Test Jobs:**

1. **test-inline-prompt**
   - Tests direct prompt input
   - Validates JSON execution log output
   - Verifies success conclusion
   - Confirms file creation and content

2. **test-prompt-file**
   - Tests file-based prompt input
   - Validates allowed tools configuration
   - Verifies execution log format
   - Tests timeout enforcement (3 minutes)

**Validation Steps:**
- Checks `conclusion` output is "success"
- Verifies `execution_file` path exists
- Validates JSON format using `jq`
- Confirms non-empty output

### Local Testing
**Script:** `test-local.sh`
**Requirements:**
- Docker (running)
- ANTHROPIC_API_KEY environment variable
- act CLI (auto-installed via Homebrew)

**Execution:**
```bash
export ANTHROPIC_API_KEY="sk-ant-..."
./test-local.sh
```

**Platform Notes:**
- Uses `--container-architecture linux/amd64` for Apple Silicon compatibility
- Simulates GitHub Actions runner environment locally

## Continuous Integration

### CI Workflow (`.github/workflows/ci.yml`)
**Runs on:** Push to main, all pull requests
**Jobs:**

1. **prettier**
   - Validates code formatting
   - Uses Prettier default config
   - Ensures consistent style

2. **typecheck**
   - Runs TypeScript compiler in check mode (`--noEmit`)
   - Enforces strict type safety
   - Catches type errors before merge

3. **test**
   - Runs all unit tests
   - Uses Bun test runner
   - Fast execution (~seconds)

**Bun Version:** 1.2.12 (consistent across all jobs)

### Dependency Pinning
**Recent Improvement (PR #11):**
- All action dependencies now use commit SHA pinning
- Example: `actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020`
- Enhances security by preventing supply chain attacks
- Includes comments with release tag for transparency

## Important Technical Details

### Named Pipe Architecture
**Why Named Pipes?**
- Avoids file size limits on stdin
- Enables streaming large prompts
- Provides clean process separation
- Allows concurrent reading/writing

**Implementation:**
1. Create pipe: `mkfifo /tmp/claude_prompt_pipe`
2. Spawn cat process to stream prompt → pipe
3. Spawn cat process to read pipe → Claude stdin
4. Claude process reads from stdin
5. Cleanup pipe on completion/error

### JSON Output Processing
**Flow:**
1. Claude outputs newline-delimited JSON to stdout
2. Action captures stdout and pretty-prints each line
3. Full output saved to `output.txt`
4. `jq -s '.'` converts to JSON array
5. Result saved to `/tmp/claude-execution-output.json`
6. Path exposed via `execution_file` output

**Downstream Usage:**
```yaml
- id: claude
  uses: anthropics/claude-code-base-action@beta
  with:
    prompt: "Generate code review"

- name: Process Results
  run: |
    jq '.[] | select(.role == "assistant") | .content' \
      ${{ steps.claude.outputs.execution_file }}
```

### Timeout Enforcement
**Mechanism:**
- Default: 10 minutes (`timeout_minutes: "10"`)
- Configurable via input parameter
- JavaScript timeout on Claude process
- Graceful shutdown: SIGTERM first
- Force kill after 5 seconds: SIGKILL
- Exit code 124 for timeouts (standard convention)

**Process Cleanup:**
- Claude process killed
- Cat processes terminated
- Named pipe removed
- Execution file still saved (if any output)

### TypeScript Configuration
**Key Settings:**
- **Target/Module:** ESNext (leverages modern JS features)
- **Module Resolution:** Bundler mode (Bun-specific)
- **Strict Mode:** Enabled with additional strict flags
  - `noUncheckedIndexedAccess`: Prevents array access bugs
  - `noUnusedLocals`/`noUnusedParameters`: Enforces clean code
- **No Emit:** True (runtime execution via Bun, no compilation)

## Project Structure

```
claude-code-base-action/
├── .github/
│   └── workflows/
│       ├── ci.yml                  # Linting, type checking, unit tests
│       ├── test-action.yml         # Integration tests
│       ├── claude-pr.yml           # Claude PR automation
│       └── update-major-tag.yml    # Release automation
├── src/
│   ├── index.ts                    # Main entry point
│   ├── prepare-prompt.ts           # Prompt validation & preparation
│   ├── run-claude.ts               # Claude execution orchestration
│   └── validate-env.ts             # Environment variable validation
├── test/
│   ├── prepare-prompt.test.ts      # Prompt preparation tests
│   ├── run-claude.test.ts          # Execution config tests
│   └── validate-env.test.ts        # Environment validation tests
├── examples/
│   └── issue-triage.yml            # Example: Automated issue labeling
├── action.yml                      # GitHub Action definition
├── package.json                    # Dependencies & scripts
├── tsconfig.json                   # TypeScript configuration
├── test-local.sh                   # Local testing script
├── README.md                       # User-facing documentation
├── CONTRIBUTING.md                 # Contribution guidelines
└── CLAUDE.md                       # This file (developer documentation)
```

## Recent Development History

### Completed Work

1. **Version Pinning (PR #11)**
   - Pinned all action dependencies to commit SHAs
   - Added release tag comments for maintainability
   - Security hardening against supply chain attacks

2. **Bedrock Base URL Construction (PR #9)**
   - Automatic construction of `ANTHROPIC_BEDROCK_BASE_URL`
   - Format: `https://bedrock-runtime.{AWS_REGION}.amazonaws.com`
   - Allows override via environment variable
   - Simplifies Bedrock integration

3. **Model Parameter Standardization (PR #4)**
   - Renamed `anthropic_model` → `model`
   - Kept backward compatibility (`anthropic_model` deprecated but functional)
   - Consistent with other provider parameters

4. **Claude Code Version Bumps (PRs #5, #7)**
   - Updated to `@anthropic-ai/claude-code@1.0.2`
   - Tracking latest CLI improvements

5. **Initial Release**
   - Core action implementation
   - Multi-provider support (Anthropic API, Bedrock, Vertex)
   - Comprehensive test suite
   - Documentation & examples

### What's Working Well

✅ **Multi-Provider Support**
- All three authentication methods functional
- Clear error messages for misconfigurations
- OIDC integration tested and documented

✅ **Testing Infrastructure**
- Unit tests cover critical logic paths
- Integration tests validate end-to-end workflows
- Local testing with act enables rapid iteration

✅ **Developer Experience**
- Fast Bun runtime for development
- Clear TypeScript types with strict checking
- Comprehensive documentation (README, CONTRIBUTING, CLAUDE.md)

✅ **Security**
- Dependency pinning via commit SHAs
- Secrets properly handled via GitHub Actions secrets
- No hardcoded credentials or API keys

✅ **CI/CD Pipeline**
- Automated testing on all PRs
- Format and type checking enforced
- Integration tests with real Claude API

### Known Limitations

⚠️ **Platform Support**
- Action requires Linux runners (uses `mkfifo`)
- macOS/Windows runners not tested or supported
- Local testing requires Docker and act

⚠️ **Error Handling**
- Named pipe creation failures not fully handled
- jq dependency required but not explicitly validated
- Process cleanup on SIGTERM might fail silently

⚠️ **Output Processing**
- Assumes jq is available in runner environment
- Large outputs (>GB) not tested
- JSON parsing failures result in no execution file

## What's Next To Do

### High Priority

1. **Enhanced Error Handling**
   - Validate jq availability before execution
   - Better handling of named pipe creation failures
   - Graceful degradation when output processing fails
   - Provide partial execution logs even on failures

2. **Windows/macOS Support Investigation**
   - Research named pipe alternatives for cross-platform support
   - Test on Windows runners (PowerShell pipes?)
   - Document platform-specific limitations

3. **Performance Optimization**
   - Profile execution overhead
   - Optimize output processing for large results
   - Consider streaming output directly to file

### Medium Priority

4. **Expanded Examples**
   - Add example for PR code review workflow
   - Add example for automated testing with Claude
   - Add example for documentation generation
   - Add example for security vulnerability scanning

5. **Monitoring & Observability**
   - Add execution metrics (duration, tokens, turns)
   - Expose metrics as action outputs
   - Create dashboard example for usage tracking

6. **Tool Configuration Presets**
   - Define common tool combinations (e.g., "git-only", "read-only", "full-access")
   - Simplify tool configuration for common use cases
   - Document security implications of each preset

### Low Priority

7. **Advanced Features**
   - Support for custom Docker images with pre-installed tools
   - Caching of Claude responses for repeated prompts
   - Parallel execution of multiple Claude instances
   - Support for conversation continuation across runs

8. **Developer Tooling**
   - VS Code extension for action development
   - Prompt validation/linting tools
   - Output visualization tools

## Dependencies

### Runtime Dependencies
- **@actions/core** (^1.10.1): GitHub Actions SDK for inputs/outputs/logging
- **@anthropic-ai/claude-code** (1.0.2): Claude Code CLI (installed globally)
- **Node.js** (18.x): JavaScript runtime
- **Bun** (1.2.11): Fast TypeScript runtime

### Development Dependencies
- **@types/bun** (^1.2.12): Bun type definitions
- **@types/node** (^20.0.0): Node.js type definitions
- **prettier** (3.5.3): Code formatter
- **typescript** (^5.8.3): TypeScript compiler

### System Dependencies
- **jq**: JSON processor for output aggregation
- **mkfifo**: Named pipe creation (part of coreutils)
- **timeout**: Command timeout enforcement (part of coreutils)

## Security Considerations

### Secrets Management
- **Never commit API keys** - Always use GitHub Actions secrets
- Use repository secrets for `ANTHROPIC_API_KEY`
- Use environment secrets for organization-wide keys
- Rotate keys regularly

### OIDC Authentication
- **Preferred for production** - Avoids long-lived credentials
- AWS Bedrock and GCP Vertex use OIDC exclusively
- Configure identity providers with least privilege
- Review assumed roles and service account permissions

### Tool Restrictions
- **Always limit tools** via `allowed_tools` or `disallowed_tools`
- Never allow unrestricted Bash access in untrusted contexts
- Consider read-only tools for sensitive repositories
- Review MCP server permissions carefully

### Dependency Security
- All action dependencies pinned to commit SHAs
- Regular dependency updates via Dependabot
- Review changes in upstream actions before updating

## Troubleshooting

### Common Issues

**"ANTHROPIC_API_KEY is required"**
- Ensure secret is configured in repository settings
- Verify secret name matches `secrets.ANTHROPIC_API_KEY`
- Check workflow has access to secrets

**"Cannot use both Bedrock and Vertex AI"**
- Only set one of `use_bedrock` or `use_vertex` to `true`
- Check for stray environment variables

**"Prompt file is empty"**
- Verify file creation step completes before action
- Check file path is absolute
- Ensure file has content

**Timeout Issues**
- Increase `timeout_minutes` for complex tasks
- Check Claude isn't stuck waiting for user input
- Verify tools aren't blocked by permissions

**JSON Parsing Failures**
- Ensure jq is available in runner (default in GitHub-hosted runners)
- Check for stdout corruption from Claude CLI
- Review action logs for JSON syntax errors

### Debugging Tips

1. **Enable Verbose Logging**
   - Action always uses `--verbose` flag
   - Check "Set up job" and action step logs

2. **Inspect Execution Log**
   - Use `execution_file` output to see full conversation
   - Parse with jq for specific messages: `jq '.[] | select(.role == "assistant")'`

3. **Test Locally**
   - Use `./test-local.sh` for rapid debugging
   - Add `console.log` statements in TypeScript
   - Check Docker logs for act failures

4. **Validate Prompts**
   - Test prompts manually with Claude Code CLI
   - Ensure prompt is well-formed and clear
   - Check for special characters that might break parsing

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed contribution guidelines.

**Quick Start:**
1. Fork the repository
2. Create a feature branch
3. Make changes with tests
4. Run `bun test && bun run typecheck && bun run format`
5. Submit PR with clear description

**Code Review Focus:**
- Test coverage for new features
- TypeScript type safety
- Error handling and edge cases
- Documentation updates
- Security implications

## License

MIT License - See [LICENSE](LICENSE) file for details.

## Resources

- [Claude Code Documentation](https://docs.anthropic.com/claude-code)
- [GitHub Actions Documentation](https://docs.github.com/actions)
- [Bun Documentation](https://bun.sh/docs)
- [Repository Issues](https://github.com/anthropics/claude-code-base-action/issues)
