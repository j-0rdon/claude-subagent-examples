# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run server:dev    # Start web server (port 3000)
npm run dev          # Run CLI in watch mode
npm run db:init      # Initialize database
npm run lint         # ESLint
npm run format       # Prettier
npm run build        # Compile TypeScript
```

## Testing

**IMPORTANT**: All test files must be created in the `/tests/` directory, not in the project root.

```bash
# Run all tests (requires server running)
./tests/run-tests.sh

# Individual test suites
node tests/test-event-emissions.js    # Event emission tests
node tests/test-toast-behavior.js     # Toast notification tests  
node tests/test-unified-events.js     # Unified event system tests
node tests/test-mcp-stability.js      # MCP bridge stability tests
node tests/test-integration.js        # End-to-end integration tests
node tests/test-false-events.js       # No-op operation tests
node tests/test-all-event-paths.js    # Comprehensive event path tests
```

### Test Coverage
- **Event System**: Validates events only emit for real changes, not no-ops
- **Unified Architecture**: Tests MCP event metadata → Claude service → EventBus flow
- **Bulk Operations**: Ensures proper event emission for bulk updates
- **Actor Attribution**: Verifies correct human vs claude attribution
- **MCP Stability**: Tests stdout pollution prevention and process recovery
- **All Event Paths**: Tests API, slash commands, and Claude/MCP interactions

## Architecture

### Core Components
- **SQLite DB**: `tasks`, `task_history`, `chat_messages`, `activity_logs` tables
- **Server**: `src/server/index.ts` - Express + Socket.io 
- **Business Logic**: `src/tasks/task-service.ts` - All task operations
- **CLI**: `src/cli/commands.ts` - Commander.js commands
- **Types**: `src/types/task.ts` - Core interfaces
- **Actor System**: Tracks claude/human/system for all operations

### Event System (Unified Architecture)
- **EventBus**: `src/services/event-bus.ts` - Central event emitter
- **MCP Server**: Returns event metadata in responses (doesn't emit directly)
- **Claude Service**: Emits events based on MCP response metadata
- **Repository**: Emits events only in main process (not MCP process)
- **Environment Check**: `IS_MCP_SERVER` env var prevents duplicate emissions

### MCP Integration
- **MCP Server**: `src/mcp/mcp-server.ts` - Handles Claude tool calls
- **MCP Bridge**: `src/mcp/mcp-client-bridge.ts` - Manages MCP process
- **Tools**: queryTasks, createTask, updateTask, bulkUpdateTasks
- **No Stdout Pollution**: Only JSON-RPC messages in stdout

## Key Context

- See `docs/planning/` for implementation status and plans
- Claude integration via MCP (Model Context Protocol)
- Comprehensive test suite in `tests/` directory
- WebSocket broadcasts: `taskCreated`, `taskUpdated`, `taskCompleted`, `taskDeleted`, `newMessage`
- REST API at `localhost:3000/api/tasks`
- Activity logging tracks all real changes (no-ops excluded)

## Important Patterns

### Change Detection
- Database determines if changes occurred via SQL UPDATE result
- Repository returns `{ changed: boolean, task, message }`
- No-ops don't emit events, create logs, or show toasts

### Event Flow
1. **API/Slash**: Request → Service → Repository → Database → EventBus → Socket.io
2. **Claude/MCP**: Request → MCP Server → Event Metadata → Claude Service → EventBus → Socket.io

### Testing Before Changes
Always run tests before making significant changes:
```bash
./tests/run-tests.sh
```
This ensures the unified event system remains stable.

## Sub-Agents

Specialized colleagues available for complex feature development in `.claude/agents/`:
- **backend-systems-architect**: Database, API, EventBus integration, performance optimization
- **version-control-specialist**: Diff algorithms, conflict resolution, backup/restore systems
- **security-data-safety-auditor**: Security vulnerabilities, data validation, access control
- **frontend-integration-specialist**: React components, UX design, real-time collaboration

Use for markdown file support feature and other complex implementations requiring specialized expertise.