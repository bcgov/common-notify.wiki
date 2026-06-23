# Debugging the Backend

This guide explains how to set up and use Node.js debugging with the Notify backend running in Docker Compose.

## Setup

The backend is configured to run with Node's inspect flag, exposing the debugger on port 9229.

### Docker Compose Configuration

The `docker-compose.yml` includes:
- **Inspect flag:** `node --inspect=0.0.0.0:9229` allows remote debugging
- **Exposed port:** `9229:9229` maps the debug port from container to host
- **Watch mode:** `--watch` restarts the app on file changes

### VS Code Launch Configuration

A `.vscode/launch.json` file is included with the "Docker Backend" configuration. This allows you to attach the debugger directly from VS Code.

## Usage

### 1. Start the Application

```bash
docker compose -f .devcontainer/docker-compose.yml up
```

Wait for the backend to start. You should see:
```
[Nest] 1  - 01/15/2025, 10:30:00 AM     LOG [NestFactory] Nest application successfully started
Debugger listening on ws://0.0.0.0:9229/...
```

### 2. Attach the Debugger

**Option A: VS Code (Recommended)**

1. Open VS Code
2. Press `F5` or go to **Run → Start Debugging**
3. Select "Docker Backend" from the configuration dropdown
4. The debugger will connect automatically

**Option B: Chrome DevTools**

1. Open Chrome and navigate to `chrome://inspect`
2. Under "Remote Target", you should see the Node.js process
3. Click **"inspect"** to open DevTools

## Setting Breakpoints

### In VS Code

- Click on the line number in the editor to set a breakpoint (red dot appears)
- When code execution reaches that line, it will pause
- Use the debug panel to:
  - **Step over** (F10): Execute the current line
  - **Step into** (F11): Step into a function call
  - **Step out** (Shift + F11): Step out of the current function
  - **Continue** (F5): Resume execution

### In Chrome DevTools

- Click on a line number in the **Sources** tab to set a breakpoint
- Use the step buttons in the DevTools panel

## Viewing Variables

While paused at a breakpoint:

- **Locals panel (left):** Shows local variables in the current scope
- **Watch panel (left):** Add custom expressions to monitor (e.g., `request.user`)
- **Console tab (bottom):** Execute arbitrary code in the current context

## Common Debugging Scenarios

### Debugging an API Endpoint

1. Set a breakpoint inside the controller method
2. Make a request to that endpoint (via Postman, curl, or the frontend)
3. The debugger will pause at your breakpoint
4. Inspect the `@Body()`, `@Req()`, or other parameters

### Debugging a Service Method

1. Set a breakpoint in the service method
2. Trigger the action that calls that service
3. Step through the code to see what's happening

### Debugging Guard/Middleware

1. Set a breakpoint in the guard's `canActivate()` method
2. Make a request that goes through that guard
3. The debugger will pause before the guard logic runs

## Troubleshooting

### "Debugger not connecting"

- Make sure port 9229 is not in use on your machine: `lsof -i :9229`
- Restart `docker compose`: `docker compose down && docker compose up`
- Check that the backend container is running: `docker ps`

### "Breakpoints not being hit"

- Ensure the file you're debugging is from the `/backend` directory in the container
- TypeScript source maps should map to the original `.ts` files (already configured)
- Try a simple breakpoint first (e.g., in `main.ts`)

### "Code changes not reloading"

- The `--watch` flag automatically restarts the app when files change
- Wait a few seconds after saving for the reload to complete
- Check Docker logs for any startup errors: `docker logs backend`

## Tips

- **Use the console:** Type expressions directly in the Chrome DevTools or VS Code console while paused to test values
- **Watch expressions:** Add expressions to the Watch panel to monitor values throughout execution
- **Conditional breakpoints:** Right-click a breakpoint to set a condition (e.g., `id === 'test-id'`)
- **Logpoints:** Instead of breakpoints, right-click a line and add a logpoint to print values without stopping execution

## References

- [Node.js Debugging Guide](https://nodejs.org/en/docs/guides/debugging-getting-started/)
- [VS Code Debugging](https://code.visualstudio.com/docs/editor/debugging)
- [Chrome DevTools for Node.js](https://developer.chrome.com/docs/devtools/remote-debugging/local-server/)
