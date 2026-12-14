# Frapea Motion

Animated motion graphics made from code: the agent writes the animation, your browser renders it live, and you export a video. Free.

Works as an **Antigravity plugin** and as a **Gemini CLI extension**. It connects your agent to the remote MCP server at `https://motion.frapea.com/mcp`. No account or API key needed.

## Install

Antigravity CLI:

```
agy plugin install https://github.com/hellofrapea/frapea-motion-gemini-extension
```

Gemini CLI:

```
gemini extensions install https://github.com/hellofrapea/frapea-motion-gemini-extension
```

Or add the server to any MCP client yourself:

```json
{ "mcpServers": { "frapea-motion": { "serverUrl": "https://motion.frapea.com/mcp" } } }
```

## Use

1. Open https://motion.frapea.com in a desktop browser.
2. Ask your agent, for example: "Connect to Frapea Motion and make a 5-second animated title that says 'Morning Coffee'."
3. The agent asks for the pairing code shown on the Motion page, or gives you a link to open.

## Try

- Make a 5-second animated title that says 'Morning Coffee', 16:9
- Create a lower third: name 'Alex Rivera', role 'Product designer', brand color #FF5A1F
- Make a 15-second explainer scene with three steps: Upload, Edit, Export

More: https://motion.frapea.com/connect
