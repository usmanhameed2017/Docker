# ENVIRONMENT VARIABLES

Before dockerizing your Node.js application, create a file named **`.dockerignore`** in the root directory of your project. The file name must be exactly **`.dockerignore`**.

The purpose of this file is to exclude unnecessary files and folders from the Docker build context, resulting in faster image builds, smaller image sizes, and improved security.

A typical `.dockerignore` file looks like this:

```text
node_modules
.git
.env
npm-debug.log
Dockerfile
```

> **Important:** It is a best practice **not to copy your `.env` file into the Docker image**, as it may contain sensitive information such as API keys, database credentials, or secrets. Instead, provide environment variables when starting the container.

---

## Passing Environment Variables

There are multiple ways to provide environment variables to a Docker container.

### 1. Using the `-e` Flag

You can pass individual environment variables using the `-e` flag.

```bash
docker run -it -e PORT=8000 -e MONGO_URL=mongodb_connection_string -p 8000:8000 --name my-container my-image
```

**Explanation:**

* `-e` stands for **environment variable**.
* Each `-e` flag passes a single environment variable to the container.
* This approach is suitable when your application has only a few environment variables.

---

### 2. Using the `--env-file` Flag (Recommended)

If your application contains many environment variables, writing multiple `-e` flags becomes cumbersome. Instead, place all variables in a `.env` file and provide it using the `--env-file` option.

```bash
docker run -it --env-file E:\Usman\demo\.env -p 8000:8000 --name my-container my-image
```

Docker reads the specified `.env` file and injects all environment variables into the container automatically.

This is the preferred approach for most applications because it is cleaner and easier to maintain.

---

### 3. Using a Relative Path

If your terminal is already opened in the directory that contains the `.env` file, you only need to specify the file name.

```bash
docker run -it --env-file .env -p 8000:8000 --name my-container my-image
```

**For example, if your project structure is**:

```text
demo/
│── .env
│── Dockerfile
│── package.json
│── server.js
```

Open the terminal inside the `demo` directory and run the command above. Docker will automatically read the `.env` file from the current working directory.