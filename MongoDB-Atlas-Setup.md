# StealOR MongoDB Atlas Setup

Create a MongoDB Atlas cluster and connect it to the StealOR Node.js backend. The backend connects through Mongoose and loads `MONGODB_URI` from `backend/.env` using `dotenv`. If your team already has a cluster, start with [Join an existing StealOR project](#10-join-an-existing-stealor-project).

## 1. Create a MongoDB Atlas account

Open [MongoDB Atlas](https://www.mongodb.com/atlas) and use **Get Started** to create an account or **Sign In** to use an existing account.

![MongoDB homepage with Get Started and Sign In](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/mongodb-atlas-setup/01-mongodb-home.png)

![MongoDB account sign-in screen](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/mongodb-atlas-setup/02-sign-in.png)

## 2. Create an Atlas project

1. In your Atlas organization, open **All Projects** and click **New Project**.

   ![All Projects screen with New Project](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/mongodb-atlas-setup/03-all-projects.png)

2. Enter `StealOR` as the project name and click **Next**.

   ![Create a Project form with StealOR entered](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/mongodb-atlas-setup/04-name-project.png)

3. Add teammates if needed, assign their roles, then click **Create Project**.

   ![Add Members screen with Create Project](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/mongodb-atlas-setup/05-create-project.png)

## 3. Create a database deployment

1. From the **StealOR Overview**, click **Create** in the **Create a cluster** panel.

   ![Project overview with the Create a cluster panel](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/mongodb-atlas-setup/06-create-cluster.png)

2. On **Deploy your cluster**, switch from **Production** to **Test / Development**.

   ![Deployment screen with the environment selector](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/mongodb-atlas-setup/07-deployment-options.png)

3. Select **Free** (M0).

   ![Test / Development deployment screen with the Free tier selected](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/mongodb-atlas-setup/08-free-tier.png)

4. Name the cluster `tor-platform`. Choose AWS or Google Cloud, and select **Singapore** if available for your provider and tier. Leave **Preload sample dataset** unchecked unless you need it. Click **Create Deployment**.

   ![Free cluster configuration showing tor-platform, AWS, and Singapore](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/mongodb-atlas-setup/09-cluster-settings.png)

## 4. Create a database user

If **Automate security setup** was enabled, Atlas creates an initial database user and displays its credentials in the **Connect** dialog. You can also create a password-based user under **Security → Database & Network Access → Database Users**. For the StealOR backend, use a dedicated user with read and write access to the application database. Store its password securely.

![Atlas connection security dialog with credentials and IP address redacted](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/mongodb-atlas-setup/10-connection-security.png)

## 5. Configure network access

Under **Security → Database & Network Access → IP Access List**, select **Add IP Address** and allow the public IP of the machine or server running the backend. For local development, choose **Add Current IP Address**. If Atlas added your IP during automated setup, verify that the entry matches your current network. [Atlas IP access list documentation](https://www.mongodb.com/docs/atlas/security/ip-access-list/)

## 6. Get the MongoDB connection string

1. Open the cluster and click **Connect**. If the security dialog appears, click **Choose a connection method**.
2. Click **Drivers and Client Libraries**.

   ![Connection methods with Drivers and Client Libraries](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/mongodb-atlas-setup/11-drivers.png)

3. Select **JavaScript** for **Language** and **Node.js Driver** for **Client Library**. If Atlas shows a driver version selector, keep the recommended version. Under **Configure connection string**, click the copy icon.

   ![Node.js Driver configuration with the connection string redacted](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/mongodb-atlas-setup/12-nodejs-connection-string.png)

4. Fill in your database username and password. Percent-encode reserved characters in the credentials. Add the database name after the hostname and before the `?`, preserving the options Atlas supplied. Use `stealor_db` for the example below or the existing name from **Browse Collections** when joining a shared cluster. [Atlas driver connection documentation](https://www.mongodb.com/docs/atlas/driver-connection/)

## 7. Configure the backend environment

Create or update `backend/.env` in the StealOR application checkout. Use your Atlas connection string for `MONGODB_URI`.

```dotenv
PORT=5000
MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@YOUR_CLUSTER.mongodb.net/stealor_db?appName=tor-platform
```

`YOUR_CLUSTER.mongodb.net` represents the full hostname from Atlas. Keep any other settings already present in `backend/.env`. For example, if the `tor-platform` cluster lists your app collections under the database named `test`, use `/test` in the URI. The database name is separate from the cluster name, and specifying it explicitly ensures the backend opens the intended database.

## 8. Protect the environment file

Keep `backend/.env` out of Git. From the StealOR application root, run `git check-ignore backend/.env` to verify the ignore rule. Use placeholders in any shared environment template.

## 9. Install dependencies and verify the connection

From the StealOR application root, run the following. The backend lockfile installs the MongoDB driver, Mongoose, and dotenv with the rest of the dependencies.

```bash
cd backend
npm ci
npm run dev
```

Look for `MongoDB Atlas connected` in the backend logs. If authentication fails, verify the database credentials and percent-encoding. If the connection times out, check the cluster status and the IP access list for the machine running the backend.

## 10. Join an existing StealOR project

1. Ask the project owner to invite the email address you use for Atlas. Sign in and accept the **StealOR** project invitation.
2. Create a personal password-based database user with access to the existing application database, or ask a project administrator to create one if your Atlas role lacks permission.
3. Add the public IP of the machine running your backend to the project's IP access list, or ask a project administrator to add it.
4. Use **Connect** on the shared cluster and follow [steps 6–9](#6-get-the-mongodb-connection-string) with your own database credentials.

## 11. Troubleshoot local sign-in after a network change

If Google sign-in returns to StealOR with `AccessDenied` and the frontend logs show that user sync returned HTTP 503, check the backend health endpoint:

```bash
curl http://localhost:5000/health
```

`"mongoState":1` means MongoDB is connected. `"mongoState":0` means it is disconnected, even if the health endpoint returns HTTP 200. Atlas Data Explorer can show your collections while the local backend is unable to connect.

If the same URI worked on a different Wi-Fi network or VPN, check **Security → Database & Network Access → IP Access List** for your current public IP. An expired or outdated entry can prevent the backend from connecting. Add the current IP if needed. Teammates can connect concurrently using their own database users and allowed IPs. [Atlas connection troubleshooting](https://www.mongodb.com/docs/atlas/troubleshoot-connection/)

After updating the IP access list, restart the backend so it reconnects. If you changed `MONGODB_URI` in `backend/.env`, recreate the Docker container so it loads the updated value:

```bash
docker compose up -d --force-recreate backend
```

If you run the backend directly, stop and rerun `npm run dev` from `backend/`. Check for `"mongoState":1` before trying sign-in again.
