Welcome to the tatsu wiki!

## 1. Running everything Locally without Docker (server and database)

### Prerequisites

- Node.js 18+ installed
- PostgreSQL 12+ installed



### PostgreSQL Setup

#### 1.1. Install PostgreSQL

**Fedora/RHEL**

```bash
sudo dnf install postgresql postgresql-server
sudo postgresql-setup --initdb
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

**macOS (Homebrew)**

```bash
brew install postgresql@15
brew services start postgresql@15
```

> [!NOTE]
> Add the PostgreSQL binaries to your PATH if the `psql` command is not found:
> ```bash
> echo 'export PATH="/opt/homebrew/opt/postgresql@15/bin:$PATH"' >> ~/.zshrc
> source ~/.zshrc
> ```

For other operating systems, refer to the [official PostgreSQL documentation](https://www.postgresql.org/download/).



#### 1.2. Create Database User and Database

Connect to PostgreSQL as the postgres superuser:

```bash
# Fedora/RHEL
sudo -u postgres psql

# macOS
psql postgres
```

Create a user with a password and the necessary privileges:

```sql
-- Create user with password
CREATE USER myuser WITH PASSWORD 'mypass';

-- Grant create database privilege (required for Prisma migrations)
ALTER USER myuser CREATEDB;

-- Create the database with myuser as owner
CREATE DATABASE tastuDB OWNER myuser;

-- Exit psql
\q
```


#### 1.3. Verify Connection

Test that you can connect with the new user:

```bash
psql -U myuser -d tastuDB -h localhost -W
```

Enter your password when prompted. If successful, you'll see the psql prompt. Type `\q` to exit.


### Application Setup

Install dependencies:

```bash
npm install
```

Copy `.env.example` to `.env` and update with your PostgreSQL credentials:

```bash
DATABASE_URL="postgresql://myuser:mypass@localhost:5432/tastuDB"
```

Run Prisma migrations to set up the database schema:

```bash
npx prisma migrate dev --name init
```

This will create all the necessary tables in your database.

Start the development server:

```bash
npm run dev
```

Then, open http://localhost:3000 in your browser.

---

### Common Issues

#### Cannot connect using password authentication (Fedora/RHEL)

By default, PostgreSQL on Fedora/RHEL uses `ident` authentication, which may prevent password-based login. If you are unable to connect using `psql -U myuser -d tastuDB -h localhost -W`, edit the PostgreSQL configuration file to allow password authentication:

```bash
sudo nano /var/lib/pgsql/data/pg_hba.conf
```

Change the following lines from `ident` to `md5`:

```
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
# IPv6 local connections:
host    all             all             ::1/128                 md5
```

Restart PostgreSQL to apply changes:

```bash
sudo systemctl restart postgresql
```

### Additional Prisma Commands

- **Generate Prisma Client**: `npx prisma generate`
- **Open Prisma Studio** (database GUI): `npx prisma studio`
- **Reset database** (drops all data): `npx prisma migrate reset`