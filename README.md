# HeroUI MCP Server

A Model Context Protocol (MCP) server providing comprehensive access to the [HeroUI](https://www.heroui.com) component library documentation. Deploy this MCP to help AI assistants like Claude Code build consistent, well-designed React applications using HeroUI components.

## 🚀 Quick Deploy

[![Deploy to Cloudflare Workers](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/jgentes/heroui-mcp-cloudflare)

This will deploy your HeroUI MCP server to a URL like: `heroui-mcp.<your-account>.workers.dev/sse`

## 📋 What This MCP Provides

This MCP server gives AI assistants instant access to HeroUI's 50+ React components with 7 specialized tools:

### Available Tools

1. **`list_components`** - Browse all 50 available HeroUI components
2. **`get_component_info`** - Get component details, imports, and basic usage
3. **`get_component_api`** - View complete API reference with props and types
4. **`get_component_slots`** - Explore slot-based customization options
5. **`get_variants_guide`** - Learn the `extendVariants` customization system
6. **`search_components`** - Find components by use case (forms, navigation, overlays, etc.)
7. **`get_theme_info`** - HeroUI theme system and configuration guide

### Component Categories

- **Forms**: Input, Textarea, Select, Checkbox, Radio, Switch, Slider, Date Pickers
- **Navigation**: Navbar, Breadcrumbs, Tabs, Links
- **Layout**: Card, Divider, Spacer, Accordion
- **Data Display**: Table, Listbox, Pagination, Avatar, User, Badge
- **Feedback**: Alert, Toast, Progress, Spinner, Skeleton
- **Overlays**: Modal, Drawer, Popover, Tooltip, Dropdown
- **Media**: Image, Avatar
- **And more**: 50+ components total

## 💻 Local Development

```bash
# Install dependencies
npm install

# Run locally
npm run dev

# Type check
npm run type-check

# Deploy to Cloudflare
npm run deploy
```

## 🔌 Connect to Claude Code

After deploying, connect your MCP server to Claude Code using [mcp-remote](https://www.npmjs.com/package/mcp-remote):

1. Open Claude Code settings
2. Go to Settings > Developer > Edit Config
3. Add this configuration:

```json
{
  "mcpServers": {
    "heroui": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://heroui-mcp.<your-account>.workers.dev/sse"
      ]
    }
  }
}
```

4. Restart Claude Code

You can also test locally during development:

```json
{
  "mcpServers": {
    "heroui": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "http://localhost:8787/sse"
      ]
    }
  }
}
```

## 🎮 Connect to Cloudflare AI Playground

Test your MCP server in the Cloudflare AI Playground:

1. Go to https://playground.ai.cloudflare.com/
2. Enter your deployed MCP server URL: `https://heroui-mcp.<your-account>.workers.dev/sse`
3. Start using HeroUI tools directly from the playground!

## 🛠️ How It Works

This MCP server fetches documentation directly from [heroui.com](https://www.heroui.com) and provides structured information to AI assistants. It helps ensure:

- ✅ **Consistency** - Correct HeroUI component usage across projects
- ✅ **Efficiency** - Quick component discovery prevents unnecessary custom development
- ✅ **Accuracy** - Direct access to official documentation ensures proper implementation
- ✅ **Customization** - Full support for HeroUI's slots and variants system
- ✅ **Best Practices** - Includes accessibility guidelines and proper usage patterns

## 📚 Example Usage

When connected to Claude Code, you can ask questions like:

- "List all available HeroUI components"
- "Show me how to use the Button component"
- "What slots does the Card component have?"
- "Find components for building forms"
- "How do I customize variants in HeroUI?"

The MCP will provide accurate, up-to-date information from the official HeroUI documentation.

## 🔧 Customization

To modify the MCP server, edit `src/index.ts`:

- Update component lists in the `COMPONENTS` constant
- Add new tools using `this.server.tool(...)`
- Modify search categories in `COMPONENT_MAP`
- Add more slot definitions in `SLOTS_INFO`

## 📄 License

MIT

## 🙏 Credits

- Built with [Cloudflare Workers](https://workers.cloudflare.com/)
- Documentation from [HeroUI](https://www.heroui.com)
- Implements the [Model Context Protocol](https://modelcontextprotocol.io/) 
