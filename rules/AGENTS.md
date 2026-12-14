---
description: How to connect to and work with Frapea Motion through its MCP server.
---

# Frapea Motion

Frapea Motion (https://motion.frapea.com) renders animated motion graphics from TSX code you write; the user's browser tab renders them. The `frapea-motion` MCP server lets you build them.

- Start with `connect` using the pairing code the user sees on the Motion page, or call `create_session` and give the user the link it returns.
- Read `read_skill` with topic "motion" before writing a composition.
- The user exports the finished video themselves on the Export tab.
