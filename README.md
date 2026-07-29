# 🌀 Teleport System

A custom Minecraft teleport request system designed to provide a safer and more advanced alternative to basic teleport commands. Players can send, accept, deny, and manage teleport requests with built-in protection against abuse.

## ✨ Features

- TPA requests
- TPAHere requests
- Interactive confirmation menus
- Clickable teleport requests
- Request expiration system
- Teleport cooldown protection
- Combat restrictions
- Player teleport preferences
- Friends-only teleport settings
- Request cancellation and denial
- Auto teleport options

## 🎮 How It Works

Players can send teleport requests to other players using `/tpa` or `/tpahere`.

Before sending a request, players are shown a confirmation menu. Once sent, the receiving player can accept or deny the request through a clickable message or command.

Requests automatically expire after a set amount of time, preventing old requests from being accepted later.

## ⌨️ Commands

### 🌀 TPA

Usage: `/tpa (player)`

- Sends a request to teleport to another player
- Requires the other player to accept unless auto teleport is enabled

### 📍 TPAHere

Usage: `/tpahere (player)`

- Requests another player to teleport to you

### ✅ Accept

Usage: `/tpaccept (player)`

- Accepts a pending teleport request

### ❌ Deny

Usage: `/tpadeny (player)`

- Denies a pending teleport request

### 🚫 Cancel

Usage: `/tpacancel (player)`

- Cancels your own teleport requests
- Can clear all active requests

### ⚙️ Auto Teleport

Usage: `/tpauto`

- Cycles between:
  - Enabled
  - Friends only
  - Disabled

## 🛡️ Safety Features

- Players cannot teleport while in combat
- Teleport cooldown prevents immediately leaving after teleporting
- Requests expire automatically
- Prevents duplicate requests
- Prevents teleporting to yourself

## 🎥 Demo

[▶️ Watch Demo](https://youtu.be/owQ0NSrI6R4)

## 📞 Contact

Discord: [inqy.](https://discord.com/users/728286346996613190)
