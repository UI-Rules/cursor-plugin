# UI Rules for Cursor

UI Rules keeps your brand guidelines and design system in one place and gives them to the AI tools you build with. Connect it once, and Cursor can follow your brand as it builds, and manage your rules and design system from the same chat.

## Build on brand

Before Cursor builds a page or writes copy, it can read from UI Rules:

- Your rules for components, layout, accessibility and writing
- Your design tokens, as CSS or Tailwind
- Your components, with their props and variants
- Your icons, logo and other brand assets
- Facts about your business, such as what you offer and who it's for

## Manage UI Rules from your chat

Ask Cursor to make a change, and it's made in your UI Rules account, where every connected tool can use it:

- Create a brand
- Add and edit rules, and organize them into groups
- Update design tokens, or import them from CSS
- Update your business facts
- Sync tokens and components from your code

Your AI shows you a preview before it replaces or removes anything. If a brand is synced from code or Figma, token changes wait for approval in UI Rules.

## Check work in your chat

Cursor sends its work to UI Rules, and the result comes back in the same chat:

- Compare a stylesheet with your design tokens
- Compare a shadcn/ui configuration with the one you saved
- Go through the rules that apply and list any your AI says it didn't follow

UI Rules doesn't scan your codebase or your live site through this connection.

## Connection

This plugin connects to the remote UI Rules MCP server at `https://mcp.uirules.com/mcp` using OAuth 2.0. You need a UI Rules account, and Cursor can only reach what your account can. UI Rules keeps a log of the requests your AI makes for 12 months.

## Links

- Documentation: <https://uirules.com/docs>
- Support: <https://uirules.com/support>
- Privacy Policy: <https://uirules.com/privacy>
- Terms of Service: <https://uirules.com/terms>
