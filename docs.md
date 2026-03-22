# Claude Code Runner — Documentation

## Overview

Claude Code Runner is a server that lets you run [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) tasks remotely via a REST API. You submit a prompt and a working directory, the server spawns a real PTY terminal, launches Claude Code, types your prompt, streams the output in real-time via WebSocket, and automatically exits when the task is done — setting the task status to `completed`.

**Base URL:** `http://<host>:3456`
**Default port:** `3456` (set `PORT` env var to change)

---

## Quick Start for API Callers

```js
// 1. Create a task
const res = await fetch('http://localhost:3456/api/tasks', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    prompt: 'Create a file hello.md with content: hello world',
    workingDir: '/path/to/project'
  })
});
const task = await res.json();
console.log(task.id); // use this to poll or stream

// 2. Poll until done
while (true) {
  await new Promise(r => setTimeout(r, 3000));
  const s = await fetch(`http://localhost:3456/api/tasks/${task.id}/status`).then(r => r.json());
  if (s.done) { console.log('Status:', s.status); break; }
}

// 3. Get full output
const full = await fetch(`http://localhost:3456/api/tasks/${task.id}`).then(r => r.json());
console.log(full.output); // raw terminal output (ANSI escape codes)
```

---

## Authentication

Optional. Set the `API_KEY` environment variable before starting the server:

```bash
API_KEY=mysecretkey node server.js
```

When set, every API request must include the key:

```
Authorization: Bearer mysecretkey
```
or
```
X-API-Key: mysecretkey
```

If `API_KEY` is not set, all endpoints are open — no header needed.

**Error when key is wrong or missing:**
```json
{ "error": "Unauthorized: invalid or missing API key" }
```

---

## REST API Reference

### POST /api/tasks — Create a task

Starts a new Claude Code task in the given directory.

**Request body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `prompt` | string | Yes | The instruction to send to Claude Code |
| `workingDir` | string | No | Absolute path for Claude to work in. Defaults to server's cwd |
| `callbackUrl` | string | No | Webhook URL — receives a POST on every status change |

**Example:**
```bash
curl -X POST http://localhost:3456/api/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer mysecretkey" \
  -d '{
    "prompt": "Add a README.md to this project",
    "workingDir": "/home/user/myproject",
    "callbackUrl": "https://mysite.com/webhook"
  }'
```

**Response `201`:**
```json
{
  "id": "d31e97d1-4890-464b-8893-13ae91ce04e9",
  "prompt": "Add a README.md to this project",
  "workingDir": "/home/user/myproject",
  "callbackUrl": "https://mysite.com/webhook",
  "status": "running",
  "output": "",
  "createdAt": "2026-03-23T10:00:00.000Z",
  "startedAt": "2026-03-23T10:00:00.001Z",
  "finishedAt": null,
  "exitCode": null
}
```

**Task status values:**

| Status | Meaning |
|--------|---------|
| `queued` | Created, not started yet |
| `running` | Claude Code is executing |
| `completed` | Claude finished and exited cleanly (exit code 0) |
| `failed` | Exited with non-zero code or spawn error |
| `stopped` | Manually stopped via the stop endpoint |

---

### GET /api/tasks/:id/status — Check if done ⭐

Lightweight poll — returns only status fields, no terminal output. **Use this for polling.**

```
GET /api/tasks/:id/status
```

**Response `200`:**
```json
{
  "id": "d31e97d1-...",
  "status": "completed",
  "done": true,
  "exitCode": 0,
  "createdAt": "2026-03-23T10:00:00.000Z",
  "startedAt": "2026-03-23T10:00:00.001Z",
  "finishedAt": "2026-03-23T10:02:30.000Z"
}
```

`done: true` when status is `completed`, `failed`, or `stopped`.

```js
const { done, status } = await fetch(`/api/tasks/${id}/status`).then(r => r.json());
if (done) console.log('Finished:', status);
```

---

### GET /api/tasks/:id — Get full task with output

```
GET /api/tasks/:id
```

**Response `200`:**
```json
{
  "id": "d31e97d1-...",
  "prompt": "Add a README.md to this project",
  "workingDir": "/home/user/myproject",
  "callbackUrl": null,
  "status": "completed",
  "output": "...(raw terminal output with ANSI codes)...",
  "createdAt": "2026-03-23T10:00:00.000Z",
  "startedAt": "2026-03-23T10:00:00.001Z",
  "finishedAt": "2026-03-23T10:02:30.000Z",
  "exitCode": 0
}
```

Note: `output` contains raw terminal bytes including ANSI escape codes. To get plain text, strip them:
```js
const plain = output.replace(/\x1b\[[0-9;]*[a-zA-Z]/g, '').replace(/\x1b\][^\x07]*\x07/g, '');
```

---

### GET /api/tasks — List all tasks

Returns all tasks sorted newest first. `output` is excluded from list responses.

```
GET /api/tasks
```

**Response `200`:**
```json
[
  {
    "id": "d31e97d1-...",
    "prompt": "Add a README.md...",
    "status": "completed",
    "createdAt": "...",
    "startedAt": "...",
    "finishedAt": "..."
  }
]
```

---

### POST /api/tasks/:id/stop — Stop a running task

```
POST /api/tasks/:id/stop
```

Kills the PTY process. Sets status to `stopped`.

**Response `200`:** updated task object
**Response `400`:** `{ "error": "Task is not running" }`

---

### DELETE /api/tasks/:id — Delete a task

```
DELETE /api/tasks/:id
```

Kills PTY if running, removes task from memory.

**Response `200`:** `{ "success": true }`

---

## Webhooks

Pass `callbackUrl` when creating a task to receive a `POST` on every status change (`running` → `completed` / `failed` / `stopped`).

**Payload** — same as the full task object:
```json
{
  "id": "d31e97d1-...",
  "status": "completed",
  "done": false,
  "output": "...",
  "exitCode": 0,
  ...
}
```

Your endpoint must accept `POST` with `Content-Type: application/json`. The server does not retry on failure.

---

## Real-time Streaming via WebSocket

Connect to `ws://<host>:3456` to stream terminal output live.

```js
const ws = new WebSocket('ws://localhost:3456');

ws.onopen = () => {
  ws.send(JSON.stringify({ type: 'subscribe', taskId: 'd31e97d1-...' }));
};

ws.onmessage = ({ data }) => {
  const msg = JSON.parse(data);
  if (msg.type === 'output') process.stdout.write(msg.data); // raw terminal bytes
  if (msg.type === 'status') console.log('Status:', msg.status);
};
```

**Messages you can send:**

| type | fields | description |
|------|--------|-------------|
| `subscribe` | `taskId` | Start receiving updates for a task |
| `unsubscribe` | — | Stop receiving updates |
| `input` | `data` | Send keyboard input to the PTY |
| `resize` | `cols`, `rows` | Resize the terminal |

**Messages you receive:**

| type | fields | description |
|------|--------|-------------|
| `status` | `status`, `startedAt?`, `finishedAt?`, `exitCode?` | Task status changed |
| `output` | `data` | Raw terminal output chunk (ANSI codes included) |

---

## How Task Execution Works

Understanding this helps you write reliable prompts:

1. Server spawns `powershell.exe` (Windows) or `bash` (Linux/macOS) in `workingDir`
2. After 1 second, types `claude --dangerously-skip-permissions` and presses Enter
3. Waits for the Claude Code welcome screen (`Tips for getting started`)
4. Types your `prompt` and presses Enter
5. Watches for Claude to finish — detected when the `❯` idle prompt returns after activity
6. Sends `/exit` to Claude Code, then `exit` to the shell
7. PTY exits → status set to `completed`

**Typical time to first output:** 5–15 seconds (shell startup + Claude Code startup)
**Fallback:** If ready-prompt detection fails, prompt is sent after 15 seconds anyway

---

## Full Example: Create, Poll, Get Output

```js
const BASE = 'http://localhost:3456';
const HEADERS = {
  'Content-Type': 'application/json',
  // 'Authorization': 'Bearer mysecretkey',  // uncomment if API_KEY is set
};

async function runClaudeTask(prompt, workingDir) {
  // Create task
  const task = await fetch(`${BASE}/api/tasks`, {
    method: 'POST',
    headers: HEADERS,
    body: JSON.stringify({ prompt, workingDir }),
  }).then(r => r.json());

  console.log(`Task ${task.id} started`);

  // Poll /status every 5 seconds
  while (true) {
    await new Promise(r => setTimeout(r, 5000));
    const s = await fetch(`${BASE}/api/tasks/${task.id}/status`, { headers: HEADERS }).then(r => r.json());
    console.log(`[${s.status}]`);
    if (s.done) break;
  }

  // Fetch full output
  const result = await fetch(`${BASE}/api/tasks/${task.id}`, { headers: HEADERS }).then(r => r.json());

  // Strip ANSI codes for readable text
  const plainOutput = result.output
    .replace(/\x1b\[[0-9;]*[a-zA-Z]/g, '')
    .replace(/\x1b\][^\x07]*\x07/g, '');

  console.log('Output:\n', plainOutput);
  return result;
}

runClaudeTask('Create a hello.md file with content: hello world', 'G:/myproject');
```

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3456` | Port the server listens on |
| `API_KEY` | *(none)* | If set, all API requests require this key |

---

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│  Browser / API Client                                        │
│  REST calls (/api/tasks)    WebSocket (ws://host:3456)       │
└────────────────────┬──────────────────────┬──────────────────┘
                     │                      │
┌────────────────────▼──────────────────────▼──────────────────┐
│  Express.js + WebSocket Server                               │
│  ┌───────────────────────────────────────────────────────┐   │
│  │  Task Manager (in-memory Map)                         │   │
│  │  POST /api/tasks → creates Task, calls runTask()      │   │
│  │  GET  /api/tasks/:id/status → { done, status, ... }   │   │
│  │  GET  /api/tasks/:id        → full task + output      │   │
│  └───────────────────────┬───────────────────────────────┘   │
│                           │                                   │
│  ┌───────────────────────▼───────────────────────────────┐   │
│  │  node-pty (PTY Process)                               │   │
│  │  1. Spawn shell in workingDir                         │   │
│  │  2. Type: claude --dangerously-skip-permissions       │   │
│  │  3. Detect welcome screen → type prompt               │   │
│  │  4. Stream output → WebSocket + store in task.output  │   │
│  │  5. Detect completion → send /exit → status=completed │   │
│  └───────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

## Technology Stack

| Package | Version | Purpose |
|---------|---------|---------|
| `express` | ^4.21.0 | HTTP server and REST API |
| `ws` | ^8.18.0 | WebSocket server |
| `node-pty` | ^1.0.0 | Spawn real pseudo-terminal |
| `uuid` | ^10.0.0 | Generate unique task IDs |
| `cors` | ^2.8.5 | Cross-origin headers |
