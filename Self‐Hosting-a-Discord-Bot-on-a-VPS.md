This guide provides a step-by-step process to self-host the CrossBan Discord bot on a Virtual Private Server (VPS). CrossBan is a bot for synchronizing bans across multiple Discord servers, built with TypeScript, Discord.js, and PostgreSQL. It's containerized with Docker for easy deployment.

> [!IMPORTANT]
> This bot is licensed under the PolyForm Noncommercial License 1.0.0. You may not use it for commercial purposes or to make money. Self-hosting is for personal or non-profit use only.

## Prerequisites

### Minimum VPS Requirements
- **OS**: Ubuntu 22.04 LTS or similar Linux distribution (recommended for Docker compatibility).
- **RAM**: At least 2GB because Docker is known for eating RAM for breakfast.
- **Storage**: 10GB+ free space (for Docker images, database, and logs). 20GB+ is better.
- **CPU**: 2 cores (sufficient for moderate usage).

> [!NOTE]
> Usually servers with those requirements cost around 2-5€ / month. You don't have to have the exact requirements - the more the better.

<span style="font-size:2rem;">This is big text</span>

### Software Requirements

#### Server Requirements
- **Docker**: Version 27+ (use the newest version so you don't have to update it for a longer time)
- **Docker Compose**: Version 2.39 (same thinking as above)
- **Git**: For cloning the repository.
- **SSH Access**: To your VPS for remote management.

#### Local Requirements
- An SSH client like [Termius](https://termius.com/) to safely connect to your VPS and have an easy to use user interface.

### Other Requirements
- A Discord bot token (create one at the [Discord Developer Portal](https://discord.com/developers/applications)).
  A guide to that later on.

---

## Step 1: Prepare Your VPS

1. **Connect to Your VPS**:
// TODO

2. **Update the System**:
   ```
   sudo apt update && sudo apt upgrade
   ```

   Remember that you don't see the password you type in for safety reasons.

3. **Install Docker and Docker Compose**:
  Please refer to the offical [Docker Docs](https://docs.docker.com/engine/install/) for the correct installation method for your OS.

4. **Install Git**:
   ```
   sudo apt install git
   ```

5. **Verify Installations**:
   ```
   docker --version
   docker compose version
   git --version
   ```

## Step 2: Clone and Set Up the Repository

1. **Clone the Repository**:
   ```
   git clone https://github.com/The-LukeZ/CrossBan.git
   cd CrossBan
   ```

2. **Create Environment File**:
   - Copy the example environment file:
     ```
     cp .env.example .env.production
     ```
   - Edit `.env.production` with your details:
     ```
     nano .env.production
     ```
     Fill in the following (replace placeholders):
     - `BOT_TOKEN`: Your Discord bot token.
     - `GUILDS`: Comma-separated list of Discord server IDs (e.g., `123456789,987654321`).
     - `DATABASE_URL`: PostgreSQL connection string (e.g., `postgresql://crossban:yourpassword@crossban_ive/crossban`).
     - `POSTGRES_USER`: Database user (e.g., `crossban`).
     - `POSTGRES_PASSWORD`: Secure password for the database.
     - `POSTGRES_DB`: Database name (recommended: `crossban_live`).
     - `NODE_ENV`: Set to `production`.
     - `LOGGING_WEBHOOK`: Optional Discord webhook URL for logging (create via server settings > Integrations > Webhooks).
       - This is currently only usable in development mode, but it may be usable too in live mode.

     Example .env.production:
     ```
     BOT_TOKEN=your-discord-bot-token-here
     GUILDS="123456789,987654321"
     DATABASE_URL='postgresql://crossban:securepassword@localhost:5432/crossban'
     POSTGRES_USER=crossban
     POSTGRES_PASSWORD=securepassword
     POSTGRES_DB=crossban
     NODE_ENV=production
     LOGGING_WEBHOOK=https://discord.com/api/webhooks/...
     ```

3. **Invite the Bot to Your Servers**:

   1. Go to the Discord Developer Portal.
   2. Disable the General Install Link and only allow Guild Install.
   3. Go to the Bot page and disable The Public bot and Regenerate your Bot's Token.

   <img alt="image" src="https://github.com/user-attachments/assets/cafeddaa-0177-4371-b98a-8b7644041bdb" style="margin: 1rem auto" />

   <img alt="image" src="https://github.com/user-attachments/assets/1f4efb96-e104-49f1-ae43-a77da590b314" style="margin: 1rem auto" />

   - Under your bot application, go to **OAuth2** > ** OAuth2 URL Generator**.
   - Select scopes: `bot`, `applications.commands`.
   - Select permissions: `Ban Members`, `View Audit Log`, `Send Messages`, `Use Slash Commands`.
   - Use the generated URL to invite the bot to your servers.

## Step 3: Configure and Run the Bot

1. **Build and Start the Bot**:
   - Use the production Docker Compose file:
     ```
     pnpm run docker:dev:build
     ```
   - This builds the Docker images (blueprint -> house), starts the bot and PostgreSQL database (start living in the house), and runs them in detached mode (so they run in the background, even when you disconnect from the server).

2. **Verify the Setup**:
   - Check container status:
     ```
     docker compose -f docker-compose.prod.yml ps
     ```
   - View logs:
     ```
     docker compose -f docker-compose.prod.yml logs -f
     ```
   - The bot should appear online in your Discord servers. Run `/config` in Discord to configure settings.

3. **Initial Configuration in Discord**:
   - Use slash commands like `/config sources-of-truth` to set trusted users.
   - Configure ban sync settings per server.

## Step 4: Monitoring and Maintenance

### Logs
- View real-time logs:
  ```
  docker compose -f docker-compose.prod.yml logs
  ```
- In development mode, logs are also sent to the configured webhook if set.

### Updates

- Pull the latest code:
  ```
  # Go into directory where the code is located
  cd CrossBan
  # Pull the latest code
  git pull origin main
  ```

- Restart:
  ```
  pnpm run docker:prod:restart
  ```

<details>
  <summary>Developer Note</summary>
Yes, it would be better to also rebuild the image, but as long as that doesn't change, it works with just restarting the bot.
Additional documentation will be added when that needs to be done.
</details>

### Backups

- Backup the database volume:
  ```bash
  # REMEMBER TO SWAP THE DATABASE NAME AND POSTGRES USER NAME AND DELETE THE BRACKETS! 
  docker compose exec postgres pg_dump -U {POSTGRES_USER} {POSTGRES_DB} > backup.sql
  ```
- Store `backup.sql` securely (e.g., off-VPS).

### Stopping the Bot
```
pnpm run docker:down
```

### Restarting
```
pnpm run docker:restart
```

---

## Troubleshooting

### Common Issues
- **Bot Not Starting**: Check `.env` for errors. Ensure `BOT_TOKEN` is valid and permissions are correct.
- **Database Connection Failed**: Verify `DATABASE_URL` and that PostgreSQL is running (`docker compose ps`).
- **Permissions Errors**: Ensure the bot has `Ban Members` and `View Audit Log` in all servers.
- **Container Crashes**: Use `docker compose logs` to diagnose. Common causes: invalid env vars or port conflicts.
  If a container is stuck in a restart-loop (containers restart themselves if they fail) stop the containers with `pnpm run docker:down` and open a Github Issue so we can resolve this together.

### Database Issues
- If PostgreSQL fails to start, delete the volume and restart:
  ```bash
  docker compose down -v
  docker compose up -d --build
  ```

> [!WARNING]
> This deletes all data; use only if necessary.

### Performance
- For high-traffic servers, increase VPS resources.

## Security Considerations
- **Environment Variables**: Never commit `.env` to Git (This is done by default with the `.gitignore` file). Use strong passwords.
- **Updates**: Keep Docker and the system updated to patch vulnerabilities.
- **Access**: Limit SSH access with key-based authentication. (For advanced users)

## Additional Resources
- [Discord.js Documentation](https://discord.js.org/)
- [Docker Compose Docs](https://docs.docker.com/compose/)
- [PostgreSQL Docs](https://www.postgresql.org/docs/)
- This Repository: [CrossBan on GitHub](https://github.com/The-LukeZ/CrossBan)

If you encounter issues, check the repository's issues or logs for more details. Happy hosting!