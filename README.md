# 🏷️ Guild Tag Bot

A comprehensive Discord bot designed to manage and track clan/guild tags within your server. Built with Discord.js and KynuxDB, it provides both Slash Commands and Prefix Commands for maximum flexibility.

## 📖 Overview

The **Guild Tag Bot** offers a robust system for keeping track of members sporting your community's official tag. Whether you are running an esports team, a gaming clan, or a tight-knit community, this bot helps you monitor member participation, update roles, and track tag-related statistics effortlessly.

## ✨ Features

- **Hybrid Command System:** Supports both modern Slash Commands (`/`) and traditional Prefix Commands (`!`).
- **Database Integration:** Utilizes `@kynuxcloud/kynuxdb` for reliable data storage and tracking.
- **Dynamic Event Handling:** Modular structure for handling Discord events cleanly.
- **Statistics Tracking:** View detailed statistics about tag usage across your server.
- **Easy Configuration:** Managed entirely through `.env` for secure credential handling.

## 🛠️ Commands & Usage

| Command | Type | Description |
|---|---|---|
| `/baslat` | Slash | Initializes the tag tracking system for the server. |
| `/stats` | Slash | Displays statistics regarding tag usage and members. |
| `!baslat` | Prefix | Same as `/baslat` but via text prefix. |
| `!stats` | Prefix | Same as `/stats` but via text prefix. |

*(Prefix is customizable via the `.env` file)*

## 🚀 Installation & Setup

1. **Clone the repository and navigate to the project directory:**
   ```bash
   cd "guild tag"
   ```

2. **Install the dependencies:**
   *(Ensure you have Node.js v16.9.0 or higher installed)*
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   Create or edit the `.env` file in the root directory:
   ```env
   BOT_TOKEN=your_discord_bot_token_here
   CLIENT_ID=your_bot_client_id
   GUILD_ID=your_development_guild_id
   PREFIX=!
   ```

4. **Run the bot:**
   ```bash
   node clan.js
   ```

---
Developed by z3itt
