---
name: telegram-grammy-vercel
description: Develops and deploys Telegram bots using grammY, Vercel, Vercel Postgres, and Drizzle ORM. Handles commands, middleware, reactions, and hybrid deployment (Long Polling for local, Webhooks for Vercel).
---

# grammY Bot Development Skill

Use this skill when developing, refactoring, or deploying Telegram bots with the grammY framework. It specifically targets the Vercel ecosystem (Serverless Functions, Vercel Postgres with Drizzle ORM).

## When to use this skill
- When setting up a new bot project.
- When adding features like commands, reactions, or file handling.
- When configuring deployment for Vercel (Webhooks) while keeping local dev easy (Long Polling).
- When structuring a large codebase using Composers.

## How to use it

Follow these instructions for each component of the bot architecture.

### 1. Project Structure & Scaling (Large Codebase)

As your bot grows in complexity, avoid keeping all logic in a single file. Adopt a feature-based architecture using the `Composer` class to split logic into independent, reusable modules.

*   **Modular Architecture:** Organize code by features (e.g., `auth`, `todo`, `settings`) rather than technical type (e.g., controllers, services). Create a `src/modules` or `src/features` directory.
*   **The Composer Pattern:** Do not pass the main `bot` instance around. Instead, create instances of `Composer` for distinct features. A `Composer` acts like a "mini-bot" that can hold middleware, commands, and listeners.
*   **Central Composition:** In your main entry file (e.g., `api/bot.ts` or `src/bot.ts`), import these composers and merge them into the main bot using `bot.use(featureComposer)`. This keeps the entry point clean and readable.
*   **Type Safety:** If using TypeScript, always pass your custom context type (e.g., `MyContext`) when instantiating a composer: `new Composer<MyContext>()`.
*   **Error Isolation:** Use `errorBoundary` on specific composers to handle feature-specific errors without crashing the entire bot or affecting other modules.

#### Example Implementation

**1. Define Context (`src/types.ts`)**
```typescript
import { Context, SessionFlavor } from "grammy";

// Define your custom context (e.g. with Session or DB access)
export interface BotConfig {
    userRole: 'admin' | 'user';
}
export type MyContext = Context & SessionFlavor<BotConfig>;
```

**2. Create a Feature Module (`src/modules/admin.ts`)**
```typescript
import { Composer } from "grammy";
import { MyContext } from "../types";

// Create a composer specifically for Admin features
export const admin = new Composer<MyContext>();

// Optional: Add an error boundary for this module
const protectedAdmin = admin.errorBoundary((err) => console.error("Admin module error:", err));

// Register handlers on the composer/boundary instead of the bot
protectedAdmin.command("stats", async (ctx) => {
    await ctx.reply("System operational.");
});

protectedAdmin.on("message", async (ctx) => {
    // Logic specific to admin module
});
```

**3. Main Entry Point (`api/bot.ts`)**
```typescript
import { Bot } from "grammy";
import { MyContext } from "../src/types";
import { admin } from "../src/modules/admin";

const bot = new Bot<MyContext>(process.env.BOT_TOKEN!);

// Register global middleware first (logging, session, etc.)
// bot.use(session());

// Attach feature modules
bot.use(admin);

// Handle 404 / Unhandled updates
bot.on("message", (ctx) => ctx.reply("Unknown command."));

export default bot;
```


### 2. Database Integration (Drizzle & Vercel Postgres)

Since Vercel Serverless Functions are stateless, you cannot rely on global variables or in-memory storage for persistent data. You must strictly integrate your database into the bot's middleware chain and session storage.

*   **Context Injection (Dependency Injection):**
    Instead of importing the global `db` instance into every feature file (which makes testing difficult and creates tight coupling), inject the Drizzle instance into the `Context` object via middleware. This ensures every handler has immediate access to the database via `ctx.db`.
    *   *Type Safety:* Use **Additive Context Flavors** to strictly type the `ctx.db` property in TypeScript.

*   **Persisting Sessions:**
    Default grammY sessions store data in RAM. On Vercel, this memory is wiped whenever the serverless function spins down.
    *   **Requirement:** You **must** configure the `storage` option in the session middleware.
    *   **Implementation:** Use an external storage adapter (e.g., `@grammyjs/storage-drizzle` or a custom implementation implementing `StorageAdapter`) that reads/writes session data to your Vercel Postgres database via Drizzle.

#### Example Implementation

**1. Define the Context Flavor (`src/types.ts`)**
```typescript
import { Context, SessionFlavor } from "grammy";
import { NodePgDatabase } from "drizzle-orm/node-postgres";
import * as schema from "./schema";

// 1. Define what your session data looks like
export interface SessionData {
    usageCount: number;
}

// 2. Define the custom context including Drizzle and Session
export type BotContext = Context & SessionFlavor<SessionData> & {
    db: NodePgDatabase<typeof schema>;
};
```

**2. Configure Middleware (`src/bot.ts`)**
```typescript
import { Bot, session } from "grammy";
import { drizzle } from "drizzle-orm/vercel-postgres";
import { sql } from "@vercel/postgres";
import { BotContext, SessionData } from "./types";
import * as schema from "./schema";

// Initialize Drizzle
const db = drizzle(sql, { schema });

const bot = new Bot<BotContext>(process.env.BOT_TOKEN!);

// A. Inject DB into Context
bot.use(async (ctx, next) => {
    ctx.db = db;
    await next();
});

// B. Configure Persistent Sessions
// Note: You would typically use a Drizzle adapter here.
// For this example, we show where the configuration goes.
function getSessionKey(ctx: Context): string | undefined {
    return ctx.from?.id.toString();
}

bot.use(session({
    initial: (): SessionData => ({ usageCount: 0 }),
    getSessionKey,
    // IMPORTANT: Provide a storage adapter here for Vercel!
    // storage: new DrizzleAdapter(db, schema.sessions), 
}));

// Usage in a handler
bot.command("buy", async (ctx) => {
    // Access DB via context
    const products = await ctx.db.query.products.findMany();
    
    // Access Session
    ctx.session.usageCount++;
    
    await ctx.reply(`Products found: ${products.length}. You checked ${ctx.session.usageCount} times.`);
});
```

### 3. Deployment & Environment Strategy (Hybrid: Polling & Webhooks)

To optimize both the development experience and production performance, implement a **hybrid architecture**. This allows the bot to switch between Long Polling (local) and Webhooks (Vercel) based on the environment variables, without changing the code manually.

*   **The Problem:**
    *   *Local:* Setting up SSL certificates and public domains for webhooks locally is tedious. Long Polling is easier.
    *   *Production (Vercel):* Serverless functions are ephemeral and stateless. They cannot maintain the persistent connection required for Long Polling. Webhooks are required to "wake up" the function only when a message arrives.

*   **The Solution (Hybrid Pattern):**
    Use the `NODE_ENV` environment variable to determine the execution mode.
    *   **Development (`process.env.NODE_ENV === 'development'`):** Call `bot.start()`. This starts a long-polling loop directly on your machine.
    *   **Production:** Export the `webhookCallback(...)` function as the default export. Vercel will treat this as the API route handler.

*   **Vercel Adapter:**
    For Vercel Serverless Functions (Node.js), use the `"http"` adapter (compatible with `req`/`res` objects). If using Vercel Edge Runtime, use `"std/http"` (compatible with standard Web API `Request`/`Response`).

#### Example Implementation (`api/bot.ts`)

This file serves as the main entry point for both local execution and Vercel deployment.

```typescript
import { Bot, webhookCallback } from "grammy";
import { UserFromGetMe } from "grammy/types";

// 1. Initialize Bot
const bot = new Bot(process.env.BOT_TOKEN!);

// 2. Register Middleware, Commands, and Logic
bot.command("start", (ctx) => ctx.reply("Hello! I am running via " + 
  (process.env.NODE_ENV === "development" ? "Long Polling" : "Webhooks")
));

bot.on("message", (ctx) => ctx.reply("Got your message."));

// 3. Define the Hybrid Entry Point
if (process.env.NODE_ENV === "development") {
  // --- LOCAL DEVELOPMENT ---
  // Start Long Polling automatically when running locally (e.g., `npx tsx api/bot.ts`)
  bot.start({
    onStart: (botInfo: UserFromGetMe) => {
      console.log(`Bot @${botInfo.username} started in LONG POLLING mode.`);
    },
  });
} 

// --- PRODUCTION (VERCEL) ---
// Export the webhook callback as the default handler.
// Vercel looks for a default export in files inside the /api directory.
// Adapter: Use "http" for standard Node.js Vercel functions (req, res).
// Adapter: Use "std/http" for Vercel Edge Functions (Request, Response).
export default webhookCallback(bot, "std/http");
```

#### Important Configuration Steps

1.  **Vercel Configuration:** Ensure your file is located at `api/bot.ts` (or `api/index.ts`) so Vercel creates a route at `https://your-project.vercel.app/api/bot`.
2.  **Set Webhook URL:** When deploying to production for the first time, you must manually tell Telegram where to send updates. You can do this by opening your browser to:
    `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/setWebhook?url=https://<YOUR_VERCEL_DOMAIN>/api/bot`.
3.  **Environment Variables:** Add `NODE_ENV=development` to your local `.env` file, but leave it as `production` (default) on Vercel.

### 4. Sending and Receiving Messages

Handling messages involves listening for specific update types and sending responses back to the user. grammY provides convenient shortcuts to make this efficient.

*   **Receiving Messages:**
    *   **Commands:** Use `bot.command("name", handler)` for standard commands (e.g., `/start`).
    *   **Text Matching:** Use `bot.hears("text", handler)` or `bot.hears(/regex/, handler)` to listen for specific text patterns.
    *   **General Updates:** Use `bot.on("message")` to catch any message. You can chain filters for precision, e.g., `bot.on("message:photo")`.

*   **Sending Messages (`ctx.reply` vs `bot.api`):**
    *   **Context-Aware:** Always prefer `await ctx.reply("Text")`. This automatically sends the message to the chat where the update originated, so you don't need to manually extract `chat_id`.
    *   **External/Cross-Chat:** Use `await bot.api.sendMessage(chatId, "Text")` only when you need to send a message to a *different* user or from a background job (e.g., a cron job) where no context `ctx` is available.

*   **"Replying" (Quoting Messages):**
    *   **Important Distinction:** `ctx.reply()` merely sends a message to the same chat. It does **not** visually link (quote) the user's message by default.
    *   **How to Quote:** To visually reply to a specific message, you must pass `reply_parameters` with the `message_id`.

*   **Formatting (HTML & Markdown):**
    *   Telegram supports **HTML** and **MarkdownV2**.
    *   **Best Practice:** Always specify `parse_mode`. HTML is generally safer and easier to debug than MarkdownV2, which requires escaping many reserved characters.

#### Example Implementation

```typescript
import { Bot } from "grammy";

const bot = new Bot(process.env.BOT_TOKEN!);

// 1. Receiving: Listen for specific text
bot.hears(/hello/i, async (ctx) => {
    // 2. Sending: Simple response to the same chat
    await ctx.reply("Hi there!"); 
});

// 3. Receiving: Listen for commands
bot.command("format", async (ctx) => {
    // 4. Formatting: Sending bold/italic text using HTML
    await ctx.reply("<b>Bold</b> and <i>Italic</i>", { 
        parse_mode: "HTML" 
    });
});

// 5. Replies & Quoting
bot.on("message", async (ctx) => {
    // This sends a message that visually quotes the user's message
    await ctx.reply("I received your message!", {
        reply_parameters: { message_id: ctx.msg.message_id }
    });
});

// 6. Force Reply (Prompt user to type)
bot.command("ask", async (ctx) => {
    await ctx.reply("What is your name?", {
        reply_markup: { force_reply: true }
    });
});
```

### 5. Bot API & Context

The `Context` object (`ctx`) is the central hub for handling updates. It aggregates the data received from Telegram and provides efficient shortcuts for calling the API.

*   **Context Shortcuts:**
    *   **`ctx.msg`:** Use this property instead of `ctx.message`. It acts as a universal shortcut that returns the message object regardless of whether the update is a new message (`message`), an edit (`edited_message`), or a channel post (`channel_post`).
    *   **`ctx.chat` & `ctx.from`:** Access the chat and sender information directly without traversing the full update tree.
    *   **`ctx.me`:** Access the bot's own user information (e.g., username) directly from the context.

*   **API Usage Strategy:**
    *   **Inside Handlers (`ctx.reply`):** Always prefer `ctx.reply("text")` or `ctx.api.methodName` inside middleware. `ctx.reply` automatically pre-fills the correct `chat_id`.
    *   **Outside Handlers (`bot.api`):** Use `bot.api` *only* when you do not have a context object. This is necessary for **background tasks** (Cron Jobs, Vercel Functions triggered by external webhooks) or when sending a message to a user who did not trigger the current update.

*   **Type Safety:**
    *   For Node.js projects (like Vercel), import strict Bot API types from `grammy/types`. Do not use internal paths.
    *   Use **"Has Checks"** (e.g., `ctx.hasCommand("start")`) or Filter Queries to automatically narrow TypeScript types. For example, inside a `bot.on("message:photo")` block, TypeScript knows `ctx.msg.photo` exists.

#### Example Implementation

```typescript
import { Bot, Context } from "grammy";
import { Message } from "grammy/types"; // Strict type definition

const bot = new Bot(process.env.BOT_TOKEN!);

// 1. Context Shortcuts & Has Checks
bot.on("message", async (ctx) => {
    // 'ctx.msg' works for both messages and channel posts
    const messageId = ctx.msg.message_id;
    
    // Check if it's a specific command safely
    if (ctx.hasCommand("help")) {
        await ctx.reply("Help message");
        return;
    }

    // Access user info safely
    const user = ctx.from; 
    if (user) {
        console.log(`User ${user.id} sent a message.`);
    }
});

// 2. Background Task (Raw API)
// This function might be called by a Vercel Cron Job
export async function sendDailyDigest(chatId: number | string) {
    // No 'ctx' available here, so we use 'bot.api'
    try {
        await bot.api.sendMessage(chatId, "Here is your daily digest!");
    } catch (error) {
        console.error("Failed to send digest:", error);
    }
}

// 3. Type Safety with Helper Functions
function logMessage(msg: Message) {
    // 'Message' type imported from 'grammy/types' ensures strict typing
    console.log(`Message ID: ${msg.message_id}`);
}
```

### 6. Filter Queries and bot.on()

grammY utilizes a specialized string-based query language for `bot.on()`. Unlike other frameworks that only listen for broad event types, this system allows you to filter specifically for message content. Its primary benefit is **automatic type inference**.

*   **The Query Syntax (`Type:Subtype:Detail`):**
    Queries consist of up to three parts separated by colons. You can omit parts to create "wildcards".
    *   `message` matches any message.
    *   `message:photo` matches messages containing a photo.
    *   `message:entities:url` matches messages containing a URL entity.
    *   `::url` matches *any* update (message, channel post, edit) containing a URL (wildcard).

*   **Type Narrowing (The "Killer Feature"):**
    When you use a specific filter, TypeScript automatically knows that specific properties exist on the context.
    *   *Without Filter:* `ctx.msg.text` is `string | undefined`. You must check for existence.
    *   *With Filter:* Inside `bot.on("message:text")`, `ctx.msg.text` is guaranteed to be `string`. No optional chaining (`?.`) is required.

*   **Shortcuts:**
    Use built-in shortcuts to group common types:
    *   **`:media`**: Matches both `photo` and `video`.
    *   **`:file`**: Matches any message that contains a file (photo, video, document, audio, voice, sticker, etc.). It ensures `await ctx.getFile()` will work.
    *   **`msg`**: Matches both `message` and `channel_post`.
    *   **`edit`**: Matches edits to messages and channel posts.

*   **Combining Logic (AND / OR):**
    *   **OR Logic:** Pass an array of strings. The handler runs if *any* query matches.
        `bot.on(["message:photo", "message:video"])`.
    *   **AND Logic:** Chain multiple `.on()` calls. The handler runs only if *all* queries match.
        `bot.on("message").on("::url")` (Must be a message AND contain a URL).

*   **Syntactic Sugar:**
    *   **:is_bot**: Checks if the sender is a bot.
    *   **:me**: Checks if the user mentioned in the update is your bot (useful for `message:new_chat_members:me`).

#### Example Implementation

```typescript
import { Bot } from "grammy";

const bot = new Bot(process.env.BOT_TOKEN!);

// 1. Type Inference: 'text' is strictly typed as string
bot.on("message:text", async (ctx) => {
    console.log("Text length:", ctx.msg.text.length); 
});

// 2. Using Shortcuts for broad matching
// ':file' ensures the message has downloadable content
bot.on(":file", async (ctx) => {
    const file = await ctx.getFile();
    await ctx.reply(`Received file with ID: ${file.file_id}`);
});

// 3. Complex Logic (OR)
// Handle photos OR videos
bot.on([":photo", ":video"], async (ctx) => {
    await ctx.reply("Nice media!");
});

// 4. Complex Logic (AND)
// Handle forwarded messages that contain a URL
bot.on(":forward_origin").on("::url", async (ctx) => {
    await ctx.reply("This is a forwarded message containing a link.");
});

// 5. Service Messages
// Triggered when the bot is added to a group
bot.on("message:new_chat_members:me", async (ctx) => {
    await ctx.reply("Thanks for adding me!");
});
```

### 7. Commands

Commands are special entities in Telegram messages (starting with `/`) that serve as instructions for bots. grammY provides a dedicated method to handle them efficiently, including support for arguments and targeted commands (e.g., `/start@my_bot`).

*   **Registration:**
    Use `bot.command("name", handler)` to listen for specific commands.
    *   You can pass a single string or an array of strings to handle multiple aliases (e.g., `["start", "run"]`).
    *   grammY automatically handles "targeted" commands. `bot.command("start")` will trigger for both `/start` and `/start@your_bot_name` in groups.

*   **Arguments (Payloads):**
    Users can send text immediately after the command (e.g., `/search cat`).
    *   Access this text via `ctx.match`. It returns the string *after* the command itself.
    *   **Deep Linking:** This also works for deep links. If a user clicks `t.me/bot?start=ref123`, `ctx.match` inside the start handler will contain `"ref123"`.

*   **Scoping (Private vs. Group):**
    Often, commands should behave differently depending on the chat type (e.g., configuration commands should only work in private chats).
    *   Use **Composer Chaining**. Filter the updates first using `bot.chatType(...)`, then attach the command handler to that filter.

*   **UX Tip:**
    Remember to register your commands with Telegram using `await bot.api.setMyCommands(...)` so they appear in the user's autocomplete menu.

#### Example Implementation

```typescript
import { Bot } from "grammy";

const bot = new Bot(process.env.BOT_TOKEN!);

// 1. Basic Command
bot.command("start", async (ctx) => {
    // Check for Deep Link payload (e.g. referral code)
    const referralCode = ctx.match; 
    if (referralCode) {
        await ctx.reply(`Welcome! You were referred by: ${referralCode}`);
    } else {
        await ctx.reply("Welcome!");
    }
});

// 2. Command with Arguments
// Usage: /echo hello world
bot.command("echo", async (ctx) => {
    // ctx.match contains "hello world"
    if (!ctx.match) {
        return ctx.reply("Please provide text to echo. Usage: /echo <text>");
    }
    await ctx.reply(ctx.match);
});

// 3. Private Chat Only Commands
// This creates a filter that only matches private chats
const pm = bot.chatType("private");

pm.command("settings", async (ctx) => {
    await ctx.reply("Here are your personal settings...");
});

// 4. Group Only Commands
// This creates a filter that matches groups and supergroups
const group = bot.chatType(["group", "supergroup"]);

group.command("report", async (ctx) => {
    await ctx.reply("Admins have been notified.");
});
```

### 8. Middleware

Middleware is the core architectural concept in grammY. All update listeners (including `bot.on`, `bot.command`, etc.) are technically middleware. They are organized into a **stack**, where updates pass through layers from top to bottom.

*   **Structure & Signature:**
    Middleware functions accept two arguments:
    1.  `ctx`: The context object for the current update.
    2.  `next`: A function that invokes the *next* middleware in the stack.

*   **Execution Flow (`await next()`):**
    *   **Pass Control:** You must call `next()` if you want downstream handlers (like command listeners registered later) to run. If you do not call `next()`, the update stops there (useful for blocking users or filtering).
    *   **Async Requirement:** You must **always** use `await next()`. Failing to `await` breaks the execution order, causes errors to be swallowed, and can lead to data loss (e.g., sessions not saving).
    *   **"Onion" Model:** Code *before* `await next()` runs before the main logic. Code *after* `await next()` runs after the response has been sent (useful for logging response times).

*   **Registration Order:**
    *   **Global (`bot.use`):** Use `bot.use(middleware)` to register logic that applies to *every* update (e.g., logging, sessions, auth). Register these **before** your specific routes.
    *   **Specific (`bot.on`):** Register specific listeners (commands, filters) after global middleware.

#### Example Implementation

```typescript
import { Bot, Context, NextFunction } from "grammy";

const bot = new Bot(process.env.BOT_TOKEN!);

// 1. Global Middleware: Response Time Logger
// This runs for EVERY update because it is registered first via bot.use()
bot.use(async (ctx: Context, next: NextFunction) => {
    const start = Date.now();
    
    // Pass control downstream to other handlers
    await next(); 
    
    // This runs AFTER the downstream handlers finish
    const ms = Date.now() - start;
    console.log(`Response time: ${ms}ms`);
});

// 2. Global Middleware: Auth Check
bot.use(async (ctx, next) => {
    if (ctx.from?.is_bot) {
        // Stop the chain here. Downstream handlers will NOT run.
        console.log("Ignoring bot user.");
        return; 
    }
    await next();
});

// 3. Specific Handler (Downstream)
// This only runs if the previous middleware called next()
bot.command("start", async (ctx) => {
    await ctx.reply("Hello!");
    // We don't call next() here, so the chain ends effectively.
});

// 4. Fallback Handler
// Runs if no previous handler stopped the chain
bot.on("message", (ctx) => ctx.reply("I didn't understand that command."));
```

### 9. File Handling

Handling media involves two distinct strategies: uploading new content (resource-intensive) and reusing existing content via identifiers (highly efficient).

*   **Uploading (`InputFile`):**
    To send a new file from your server (disk, memory, or stream) to Telegram, wrap the data in the `InputFile` class.
    *   *Supports:* File paths, Buffers, Streams, and async iterators.
    *   *URL Re-upload:* You can also pass a URL to `InputFile` to make grammY pipe the file from the internet directly to Telegram without saving it to your disk.

*   **Optimization (`file_id` Strategy):**
    Every time a file is sent to or received by Telegram, it is assigned a unique `file_id`.
    *   **Crucial Rule:** Never upload the same static asset (e.g., a welcome image) twice.
    *   **Implementation:** When you upload a file for the first time, Telegram returns the `file_id` in the response. Store this ID in your Vercel Postgres database (via Drizzle). For all future requests, send the `file_id` string instead of the `InputFile` object. This makes the operation instant and uses zero bandwidth on your server.

*   **Downloading Files:**
    Telegram does not send the file content in the update object; it sends a `file_id`. To download it:
    1.  Call `await ctx.getFile()` to retrieve the `file_path` from Telegram's servers.
    2.  Construct the download URL: `https://api.telegram.org/file/bot<TOKEN>/<file_path>`.

#### Example Implementation

```typescript
import { Bot, InputFile } from "grammy";

const bot = new Bot(process.env.BOT_TOKEN!);

// 1. Uploading a NEW file (Expensive operation)
bot.command("upload", async (ctx) => {
    // Example: Uploading a buffer (could also be a fs.createReadStream)
    const buffer = Buffer.from("Hello World");
    const photo = new InputFile(buffer, "hello.txt");

    // Send and capture the result to get the file_id
    const message = await ctx.replyWithDocument(photo);
    
    // IMPORTANT: Save this ID to your DB (Drizzle) for future use
    const fileId = message.document.file_id;
    console.log("Saved ID:", fileId);
    
    // Mock DB call: await ctx.db.insert(files).values({ fileId });
});

// 2. Sending via file_id (Cheap/Fast operation)
bot.command("repost", async (ctx) => {
    // Retrieve ID from DB
    const storedFileId = "AgADBAAD..."; 
    
    // Telegram simply points to the existing file on their servers
    await ctx.replyWithDocument(storedFileId); 
});

// 3. Downloading a User's File
// Listen for any message containing a document
bot.on("message:document", async (ctx) => {
    // 1. Get file information from Telegram
    const file = await ctx.getFile();
    
    // 2. Construct the download URL
    const url = `https://api.telegram.org/file/bot${process.env.BOT_TOKEN}/${file.file_path}`;
    
    await ctx.reply(`I see your file! Download link: ${url}`);
});
```

### 10. Error Handling

Proper error handling is critical to prevent your bot from crashing or entering undefined states. grammY catches all errors thrown in middleware and wraps them in a `BotError` object, allowing you to access the context (`ctx`) that caused the error.

*   **Long Polling (`bot.catch`):**
    When using `bot.start()`, grammY installs a default error handler that stops the bot process on the first error. To keep the bot running, you **must** install a custom error handler using `bot.catch`. This allows you to log the error and continue processing subsequent updates.

*   **Webhooks (Vercel):**
    In a Serverless environment, errors usually result in a 500 status code response to Telegram (causing Telegram to retry delivery) or are logged to the Vercel console. You should ensure your code catches known errors gracefully. If you use `webhookCallback`, it acts as the final safety net, but you can still use `bot.catch` or `bot.errorBoundary` inside the function to log errors before the response is sent.

*   **Error Types:**
    *   **`BotError`**: The wrapper object. Contains `.error` (the actual exception) and `.ctx` (the update context).
    *   **`GrammyError`**: Thrown when the Telegram API returns `ok: false` (e.g., trying to send a message to a user who blocked the bot).
    *   **`HttpError`**: Thrown when the network request to Telegram fails entirely.

*   **Error Boundaries (Scaling):**
    For large codebases, use **Error Boundaries**. These act like "try-catch" blocks for middleware. If a module fails, the boundary catches the error, allowing the rest of the bot to remain functional. This prevents a bug in the "admin" module from crashing the "public" features.

#### Example Implementation

```typescript
import { Bot, BotError, GrammyError, HttpError, Composer } from "grammy";

const bot = new Bot(process.env.BOT_TOKEN!);

// 1. Error Boundary (Scaling Strategy)
// Create a composer for a specific feature (e.g., complex processing)
const feature = new Composer();
const safeFeature = feature.errorBoundary(async (err, next) => {
    console.error("Error in feature module:", err.error);
    // You can even reply to the user here
    if (err.ctx) await err.ctx.reply("Something went wrong in this feature.");
    // Note: Do NOT call next() unless you want to pass the error upstream
});

// Register unsafe middleware inside the boundary
safeFeature.command("risky", async (ctx) => {
    throw new Error("Oops!");
});

bot.use(safeFeature);

// 2. Global Error Handler (Long Polling & General Safety)
bot.catch((err) => {
    const ctx = err.ctx;
    console.error(`Error while handling update ${ctx.update.update_id}:`);
    
    const e = err.error;
    if (e instanceof GrammyError) {
        console.error("Error in request:", e.description);
    } else if (e instanceof HttpError) {
        console.error("Could not contact Telegram:", e);
    } else {
        console.error("Unknown error:", e);
    }
});
```

### 11. Reactions

Reactions provide a lightweight way for users and bots to interact with messages without sending new text notifications.

*   **Sending Reactions:**
    Use `await ctx.react("emoji")` to add a reaction to the message currently being processed.
    *   This is a shortcut for `api.setMessageReaction`.
    *   To remove a reaction, you typically don't need to "unreact"; usually, reactions are toggles, or you can pass an empty array to `setMessageReaction` to clear them.

*   **Receiving Updates (Configuration):**
    *   **Crucial Step:** By default, Telegram might not send reaction updates to save bandwidth. You **must** explicitly include `"message_reaction"` (for users) and `"message_reaction_count"` (for channels) in your `allowed_updates` list when calling `bot.start()` or `setWebhook`.
    *   **Listeners:**
        *   Use `bot.reaction("👍", handler)` to trigger logic specifically when a certain emoji is added.
        *   Use `bot.on("message_reaction")` to handle *any* change (additions or removals).

*   **Inspection & Diffing:**
    Telegram sends the "old list" and the "new list" of reactions. Comparing them manually is tedious.
    *   **Shortcut:** Use `ctx.reactions()`. It returns a diff object containing arrays like `emojiAdded`, `emojiRemoved`, `emojiKept`, and `emoji` (current state). This makes it trivial to detect if a user specifically *removed* a like or *added* a heart.

#### Example Implementation

```typescript
import { Bot } from "grammy";

const bot = new Bot(process.env.BOT_TOKEN!);

// 1. Sending: React to a command
bot.command("confirm", async (ctx) => {
    // Quickly adds a 'check mark' reaction to the user's message
    await ctx.react("✅");
});

// 2. Receiving: Simple Emoji Handler
// Triggers when a user adds a fire emoji
bot.reaction("🔥", async (ctx) => {
    await ctx.reply("That's hot!");
});

// 3. Receiving: Advanced Inspection (Diffing)
// Handles any reaction change to detect removals or specific patterns
bot.on("message_reaction", async (ctx) => {
    const { emojiAdded, emojiRemoved } = ctx.reactions();

    if (emojiAdded.includes("❤")) {
        await ctx.reply("Thanks for the love!", { 
            reply_parameters: { message_id: ctx.msg.message_id } 
        });
    }

    if (emojiRemoved.includes("👍")) {
        console.log(`User ${ctx.from?.id} removed their upvote.`);
    }
});
```

### 12. Deployment Checklist (Vercel Specific)

Deploying a stateful bot to a stateless Serverless environment like Vercel requires strict discipline regarding environment configuration and execution flow.

*   **1. Environment Variables (Secrets):**
    Never commit sensitive keys to GitHub. Go to your Vercel Project Settings → **Environment Variables** and add:
    *   `BOT_TOKEN`: Your Telegram Bot API token.
    *   `POSTGRES_URL`, `POSTGRES_PRISMA_URL`, etc.: Your database connection strings (automatically added if you pull Vercel Postgres integration).
    *   `NODE_ENV`: Set to `production` on Vercel (and `development` in your local `.env`).

*   **2. Registering the Webhook (Crucial Step):**
    Deploying the code does **not** automatically tell Telegram where to send messages. You must manually register your Vercel URL once.
    *   **The URL:** If your file is at `api/bot.ts`, your webhook URL is `https://<YOUR-PROJECT>.vercel.app/api/bot`.
    *   **How to Set:** Open your browser and visit:
        `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/setWebhook?url=https://<YOUR-PROJECT>.vercel.app/api/bot`
    *   **Verification:** You should see `{"ok":true, "result":true, "description":"Webhook was set"}`.

*   **3. The "Always Await" Rule:**
    In Serverless functions, the runtime process is frozen or destroyed immediately after the response is sent.
    *   **Risk:** If you fire a database call or an API request without `await` (a "floating promise"), the function will terminate before the operation completes.
    *   **Solution:** Enable the `no-floating-promises` linting rule and strictly `await` every side effect (logging, DB writes, analytics).

*   **4. Timeouts & Execution Limits:**
    *   **Vercel Limits:** Serverless functions have a max execution time (e.g., 10s on Hobby, up to 60s+ on Pro).
    *   **grammY Limits:** The `webhookCallback` has a default timeout (10s) to prevent Telegram from retrying the update if your bot is too slow.
    *   **Strategy:** For heavy tasks (e.g., processing a video or generating a large report), do not block the handler. Instead, push the job to a queue (like Vercel Cron, QStash, or Inngest) and reply to the user immediately saying "Processing...".

#### Example: Safe Handler Pattern

```typescript
import { Bot, webhookCallback } from "grammy";

// ... bot initialization ...

bot.on("message", async (ctx) => {
    // BAD: This might fail if the function freezes immediately after returning
    // ctx.db.insert(logs).values({ ... }); 

    // GOOD: Await everything
    await ctx.db.insert(logs).values({ 
        message: ctx.msg.text,
        userId: ctx.from.id 
    });

    // GOOD: Reply immediately to keep the UI responsive
    await ctx.reply("Saved!");
});

// Vercel Entry Point
export default webhookCallback(bot, "std/http", {
    // Optional: configuring the grammY timeout logic
    timeoutMilliseconds: 9_000, // Slightly less than Vercel's 10s limit
});
```