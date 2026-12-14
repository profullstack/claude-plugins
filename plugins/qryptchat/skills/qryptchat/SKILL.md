---
name: qryptchat
description: Read and send end-to-end encrypted qrypt.chat messages with the qc MCP tools. Use when the user wants Claude to message them or a team when a task finishes, read a chat, start a direct message with someone on qrypt.chat, or @mention a person in a chat.
---

# Chatting on qrypt.chat with qc

The `qryptchat` MCP server is `qc mcp`, the qrypt.chat terminal client running
locally. Messages are encrypted and decrypted on this machine (ML-KEM-1024);
the qrypt.chat server only relays ciphertext.

Sign in once before the tools work: the user runs `npx -y @profullstack/qryptchat login`
(or `qc login` if qc is installed with `curl -fsSL https://qrypt.chat/install.sh | sh`).
Over SSH, `qc login --oob`. Keys are sealed with the OS keychain; on a machine
without one, set `QC_PASSPHRASE` in the environment Claude Code starts from.

1. `list_chats` gives each chat's id and name. A chat can be named by any
   unique part of its name.
2. `read_chat` returns the latest messages, decrypted.
3. `send_message` sends to every participant. An `@partial` that matches
   exactly one person is written out as their `@username`; `list_mentions`
   shows who an `@partial` completes to.
4. `start_direct_chat` opens (or reopens) a DM with anyone by `@username`.

Send only what the user asked for. For "tell me when it's done", send one short
message to the chat they name (or their note-to-self chat) when the task ends.
