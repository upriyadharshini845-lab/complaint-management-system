# Deployment guide

## 1. Build the backend JAR

```
cd complaint-backend
mvn clean package
```

The runnable file is `target/complaint-management-0.0.1-SNAPSHOT.jar`. Add `-DskipTests` to skip tests.

## 2. Prepare MySQL

Create a dedicated database user instead of using root:

```sql
CREATE DATABASE complaint_db;
CREATE USER 'cms_user'@'%' IDENTIFIED BY 'a-strong-password';
GRANT ALL PRIVILEGES ON complaint_db.* TO 'cms_user'@'%';
FLUSH PRIVILEGES;
```

Tables are created on the first start. To create them by hand, run `database/schema.sql`.

## 3. Run with the production profile

All secrets are read from environment variables (`application-prod.properties`).

Windows PowerShell:
```
$env:DB_PASSWORD="a-strong-password"
$env:DB_USERNAME="cms_user"
$env:JWT_SECRET="a-long-random-text-of-at-least-40-characters"
$env:ADMIN_PASSWORD="a-strong-admin-password"
$env:CORS_ORIGINS="https://your-frontend-address"
java -jar target/complaint-management-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
```

Linux:
```
export DB_PASSWORD=... DB_USERNAME=cms_user JWT_SECRET=... ADMIN_PASSWORD=... CORS_ORIGINS=https://your-frontend-address
java -jar target/complaint-management-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
```

| Variable | Required | Meaning |
|---|---|---|
| `DB_PASSWORD` | yes | Database password |
| `JWT_SECRET` | yes | Random text, 32 characters or more |
| `ADMIN_PASSWORD` | yes | Password of the first admin account |
| `DB_URL`, `DB_USERNAME` | no | Defaults to local MySQL and root |
| `ADMIN_EMAIL` | no | Defaults to admin@cms.com |
| `CORS_ORIGINS` | no | Comma separated frontend addresses |
| `FRONTEND_URL` | no | Used in password reset links |
| `UPLOAD_DIR` | no | Folder for complaint images. Keep it on persistent storage |

The server listens on port 8080 (`server.port`). Check `http://localhost:8080/api/health`.

The admin account is created once, when the users table is empty. Demo accounts are not created in the prod profile.

## 4. Deploy the frontend (choose one)

### Option A: one JAR for everything

1. Copy the contents of `complaint-frontend` into `complaint-backend/src/main/resources/static/`.
2. In `static/js/config.js` change `API_BASE_URL` to `'/api'`.
3. Run `mvn clean package` again and start the JAR. Open `http://localhost:8080/login.html`.

The frontend and the API share one address, so no CORS setup is needed.

### Option B: separate static hosting

Upload `complaint-frontend` to any static host (Netlify, GitHub Pages, Nginx, Apache). In `js/config.js` set `API_BASE_URL` to the public backend address, for example `https://api.example.com/api`, and add the frontend address to `CORS_ORIGINS`.

## 5. Production checklist

- [ ] Strong values for `JWT_SECRET`, `DB_PASSWORD`, `ADMIN_PASSWORD`
- [ ] Demo accounts are off (prod profile)
- [ ] HTTPS in front of the backend (reverse proxy such as Nginx)
- [ ] MySQL user is not root, database backups are scheduled
- [ ] `UPLOAD_DIR` is on persistent storage and backed up
- [ ] Reset links are written to the log. To send real emails, replace the log line in `PasswordResetService` with a `JavaMailSender` call
- [ ] `tests/api-tests.ps1` passes against the deployed backend (needs the demo accounts, so run it on a test copy)

## 6. Troubleshooting

| Problem | Fix |
|---|---|
| `Port 8080 was already in use` | Stop the old process: `netstat -ano \| findstr LISTENING \| findstr :8080`, then `taskkill /PID <pid> /F`, or set `server.port` |
| `Access denied for user` | Wrong `DB_PASSWORD` or user without rights |
| `Could not resolve placeholder 'JWT_SECRET'` | A required environment variable is missing |
| Browser shows "Failed to fetch" | Backend is not running, or the frontend address is missing in `CORS_ORIGINS` |

## 7. Free cloud deployment (Render + TiDB Cloud)

This puts the whole project online with one link. The Dockerfile in the repository root builds one container that contains the API and the frontend pages.

Free plans change often. Check the current limits on the provider pages before you start.

What to expect from the free plans:
- Render free web service sleeps after 15 minutes without traffic and needs about a minute to wake up. Open the link two minutes before a demo.
- Render free web services have no persistent disk. Complaint images are lost when the service restarts or redeploys. Everything else is stored in the database.
- The overdue check (scheduler) does not run while the service sleeps.
- MySQL is not free on Render, so the database comes from TiDB Cloud Starter, which is MySQL compatible and has a free quota.

### 7.1 Database: TiDB Cloud Starter

1. Sign up at tidbcloud.com and create a Starter instance (MySQL compatible, free).
2. Open the instance, click Connect, and generate a password. Note the host, port (4000), user name and password.
3. Open the SQL editor and run: `CREATE DATABASE complaint_db;`
4. Your JDBC URL is:
   `jdbc:mysql://HOST:4000/complaint_db?sslMode=VERIFY_IDENTITY&enabledTLSProtocols=TLSv1.2,TLSv1.3`
   If the connection fails with a certificate error, use `sslMode=REQUIRED` instead.

### 7.2 Web service: Render

1. Push the repository to GitHub (the root must contain `Dockerfile`, `complaint-backend` and `complaint-frontend`).
2. Sign up at render.com with GitHub. Click New, Web Service, choose the repository.
3. Language/Runtime: Docker. Instance type: Free. Region: the one nearest to your database.
4. Environment variables:

| Name | Value |
|---|---|
| `DB_URL` | the JDBC URL from 7.1 |
| `DB_USERNAME` | the TiDB user name (looks like `xxxx.root`) |
| `DB_PASSWORD` | the TiDB password |
| `JWT_SECRET` | a long random text (40 characters or more) |
| `ADMIN_PASSWORD` | a strong password for admin@cms.com |
| `FRONTEND_URL` | your Render address, for example `https://complaint-management.onrender.com` (used in reset links) |

5. In Settings set Health Check Path to `/api/health`.
6. Click Create Web Service. The first build takes 5 to 10 minutes. Open the Render address and log in as admin@cms.com with your `ADMIN_PASSWORD`.

The first start creates the tables, departments and categories automatically. Demo users are not created (prod profile). To create them for a portfolio demo, add the variable `APP_SEED_DEMO_USERS=true` before the first start and publish the demo passwords in the README. Create staff accounts from the admin Users page.

### 7.3 If something fails

| Message in the Render logs | Fix |
|---|---|
| `Could not resolve placeholder 'JWT_SECRET'` (or `DB_PASSWORD`, `ADMIN_PASSWORD`) | Add the missing environment variable |
| `Communications link failure` or SSL error | Check host and port. Try `sslMode=REQUIRED` |
| `Access denied for user` | Wrong `DB_USERNAME` or `DB_PASSWORD`. TiDB user names contain a prefix before `.root` |
| `Unknown database 'complaint_db'` | Run `CREATE DATABASE complaint_db;` in the TiDB SQL editor |
| Foreign key or table creation error at start | Send the log. As a fallback, run `database/schema.sql` in the TiDB SQL editor and restart |
| Page opens but API calls fail | Open `/api/health` on the same address and read the logs |

### 7.4 Alternative: demo video

Free hosting sleeps and loses images. For placements a 3 minute screen recording of the demo script (docs/DEMO_SCRIPT.md) linked from the README is just as convincing and never goes down.
