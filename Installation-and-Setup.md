## Prerequisites
- A computer or server with Docker and Docker Compose installed.
- A Discord bot token (create one at the [Discord Developer Portal](https://discord.com/developers/applications)).
- PostgreSQL database access (handled via Docker).

## Step-by-Step Setup
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/The-LukeZ/CrossBan.git
   cd CrossBan
   ```

2. **Prepare Environment File**:
   - Copy the example: `cp .env.example .env.local`
   - Edit .env.local with your details:
     - `BOT_TOKEN`: Your Discord bot token.
     - `GUILDS`: Comma-separated list of server IDs (e.g., "123456789,987654321").
     - `DATABASE_URL`: Connection string for PostgreSQL (e.g., "postgresql://<username>:<passowrd>@database_dev/crossban_dev").
       - `database_dev` stands for the container name, so you don't have to change that.
       - `crossban_dev` is the name of the database, and you shouldn't change that, if you're an unexperienced user.
     - Other fields like `NODE_ENV` (set to "development" for testing).

3. **Start the Bot**:
   ```bash
   pnpm docker:dev:build # run this only once, otherwise data will be lost
   pnpm docker:dev       # use this once you have built the container
   ```
   - This builds and runs the app in containers. Check logs with Docker desktop or the command `docker logs bot_dev`.
     You may have to change the container name.

4. **Invite the Bot**:
   - Use the Discord Developer portal to generate an invite link with permissions for managing bans and messages, and most importantly seeing Audit Logs.

5. **Verify**:
   - The bot should appear online in your servers. Run config to start configuring.

For production, use `docker-compose.prod.yml` and `.env.production`. Stop with `pnpm docker:dev:down` / `pnpm docker:prod:down`.