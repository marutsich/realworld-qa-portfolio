# RealWorld Authentication

## Environment and Playwright MCP

- UI: [demo.realworld.show](https://demo.realworld.show/)
- API: [api.realworld.show/api/](https://api.realworld.show/api/)

Use Playwright MCP for both browser sign-in methods below. The server is configured in [.codex/config.toml](../../.codex/config.toml) and [.vscode/mcp.json](../../.vscode/mcp.json). Use the tool names exposed in the current session; the client may add a server prefix.

## Sign In or Register Through the UI

1. Call `browser_navigate` with the UI URL and `browser_snapshot` to locate **Sign in** or **Sign up**.
2. Use `browser_click` to open the form and `browser_fill_form` or the available text-entry tool to fill it. The hosted demo periodically removes accounts. For a fresh session, register a test user with a unique username and email.
3. Submit the form with `browser_click`. Take another snapshot and confirm the expected username appears in the navigation.

## Use a Saved Playwright Browser State

1. Set `REAL_WORLD_PROJECT_DATA` using [example.env](../../example.env). Set `baseUrl` and `apiBaseUrl` for the intended environment. In each user entry, `name` is the signup username and `username` is the signup email.
2. From the repository root, generate or refresh the state:

   ```bash
   npm run test:setup
   ```

   The [setup spec](../../src/realworld/tests/users.setup.ts) submits registration and saves `.auth/realworld-<name>.json`. The regular `npm test` run invokes this setup through the `realworld` project's dependency.
3. For a browser session through MCP, open the configured UI with `browser_navigate`. Use the Playwright code tool, named `browser_run_code_unsafe` in the current Codex config, to load the state in a fresh context. Substitute the absolute path to the state file as seen by the MCP server and the UI URL for the same environment used to generate it.

   ```js
   async (page) => {
     const browser = page.context().browser();
     const context = await browser.newContext({
       storageState: '<absolute path to .auth/realworld-NAME.json>',
     });

     try {
       const authenticatedPage = await context.newPage();
       await authenticatedPage.goto('<configured UI URL>');
       await authenticatedPage
         .getByRole('link', { name: '<expected username>', exact: true })
         .waitFor();

       // Use authenticatedPage for browser actions in this context.
       return { url: authenticatedPage.url(), signedIn: true };
     } finally {
       await context.close();
     }
   }
   ```

   The authenticated page belongs to the new context. Put any further browser actions for that context inside the same code call.

Keep credentials in local environment configuration. Keep passwords, tokens and generated browser state out of reports and commits.
