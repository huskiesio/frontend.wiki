## Readying the API exposed by the main process

To register the various IPC handlers (the API, effectively) after each program start, just import `registerHandlers` from `main/api/ipc-handler` and call it:

```typescript
import { registerHandlers } from "main/api/ipc-handler";
registerHandlers(); // Handlers are now ready to go.
```

## How the API Docs will be structured

For each 'method' available over the IPC (inter-process communication), there is a 'function name', a parameter type, and a return type. In effect, using a given 'endpoint' on the main process's IPC API would look something like:

```typescript
let parameter: ParameterType = /* something */;
let result: ReturnType = ipcRenderer.invoke("function name", parameter)
```

## API Documentation

