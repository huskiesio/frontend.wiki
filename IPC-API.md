## Readying the API exposed by the main process

To register the various IPC handlers (the API, effectively) after each program start, just import `registerHandlers` from `main/api/ipc-handler` and call it:

```typescript
import { registerHandlers } from "main/api/ipc-handler";
registerHandlers(window.webContents); // Handlers are now ready to go.
```

## How the API Docs will be structured

For each 'method' available over the IPC (inter-process communication), there is a 'function name', a parameter type, and a return type. Note that the return type is always promisified (the resolved value of a Promise). In effect, using a given 'function' on the main process's IPC API would look something like:

```typescript
let argument: ParameterType = /* something */;

// Calling "function-name" on the main process.
let result: ReturnType = await ipcRenderer.invoke("function-name", argument);
```

Listening for an event from the main process in the renderer process would look something like:

```typescript
ipcRenderer.on("event-name", (eventInfo: EventInfoType): any => { /* Do stuff */ });
```



## Invokable Functions

#### `sign-up`
```typescript
// Not yet written
let argument: unknown = /* something */;
await ipcRenderer.invoke("sign-up", argument); // returns void
```

#### `is-signed-in`
```typescript
let result: boolean = await ipcRenderer.invoke("is-signed-in", undefined);
```

#### `sign-in`
This must be done before calling any of the below commands.
```typescript
let argument: { username: string, password: string } = /* something */;
await ipcRenderer.invoke("sign-in", argument); // returns void
```

#### `send-message`
```typescript
let argument: { threadID: string, message: string } = /* something */;
let result: Message = await ipcRenderer.invoke("send-message", argument);
```
Typings for `Message` [here.](https://github.com/huskiesio/bot/blob/master/ts/types.ts#L52)

#### `create-conversation`
```typescript
// Not yet written
let argument: unknown = /* something */;
let result: unknown = await ipcRenderer.invoke("new-conversation", argument);
```

#### `get-user-info`
```typescript
let result: UserInfo = await ipcRenderer.invoke("get-user-info", undefined);
```
`UserInfo` is an exported type in `ipc-handler.ts`.

#### `search-users`
```typescript
let argument: string = /* something */;
let result: string[] = await ipcRenderer.invoke("search-users", argument);
```

#### `set-user-avatar`
```typescript
let argument: { filePath: string } = /* something */;
await ipcRenderer.invoke("set-user-avatar", argument); // returns void
```

#### `set-group-info`
```typescript
let argument: { name?: string, tagline?: string } = /* something */;
await ipcRenderer.invoke("set-group-info", argument); // returns void
```

## Events

#### `new-message`
```typescript
ipcRenderer.on("new-message", (message: Message): any => {
    // handle new message
});
```
Typings for `Message` [here.](https://github.com/huskiesio/bot/blob/master/ts/types.ts#L52)

#### `group-info-changed`
```typescript
ipcRenderer.on("group-info-changed", (info: { threadID: string, name: string, tagline: string }): any => {
    // handle group info changes
});
```

