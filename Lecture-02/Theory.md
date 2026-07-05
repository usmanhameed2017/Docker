# Dockerize a Node.js Application

Create a file named **`Dockerfile`** in the root directory of your project. The file name must be exactly **`Dockerfile`** (without any file extension).

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 8000

CMD ["npm", "start"]
```

## Explanation

### `FROM node:22-alpine`

* `FROM` specifies the base image for the application.
* `node:22-alpine` is the official Node.js image based on Alpine Linux.
* Alpine is a lightweight Linux distribution, making the final Docker image significantly smaller than a standard Node.js image.
* Every Dockerfile must begin with a `FROM` instruction.

---

### `WORKDIR /app`

* Sets `/app` as the working directory inside the container.
* Any subsequent commands such as `COPY`, `RUN`, or `CMD` are executed relative to this directory.
* If the directory does not already exist, Docker automatically creates it.

---

### `COPY package*.json ./`

* Copies `package.json` and `package-lock.json` from the host machine into the container.
* Only dependency files are copied at this stage instead of the entire application.

This is an important optimization because it enables **Docker layer caching**.

---

### `RUN npm install`

* Installs all project dependencies defined in `package.json`.
* The installed dependencies are stored as a separate Docker image layer.

Because this instruction depends only on the previous `COPY package*.json` layer, Docker can reuse the cached `npm install` layer whenever the dependency files remain unchanged.

For example:

* If you modify only `server.js`, Docker **does not** run `npm install` again.
* If you install a new package or modify `package.json`, Docker invalidates the cache and executes `npm install` again.

This significantly reduces build time during development.

---

### `COPY . .`

* Copies the remaining application source code into the container.
* This step is intentionally placed **after** `npm install`.

If the application code changes frequently but the dependencies remain the same, Docker only rebuilds this layer while reusing the cached dependency layer.

This is the recommended Dockerfile structure for Node.js applications.

---

### `EXPOSE 8000`

* Documents that the application listens on port `8000` inside the container.
* This instruction does **not** publish the port to the host machine.
* To access the application from the host, use the `-p` flag when running the container.

Example:

```bash
docker run -p 8000:8000 my-image
```

---

### `CMD ["npm", "start"]`

* Defines the default command that runs when the container starts.
* In this example, Docker executes:

```bash
npm start
```

* The command runs the application using the `start` script defined in `package.json`.

---

## Understanding Docker Layer Caching

Every instruction in a Dockerfile creates a new **image layer**.

For the Dockerfile above, Docker creates layers in the following order:

1. `FROM node:22-alpine`
2. `WORKDIR /app`
3. `COPY package*.json ./`
4. `RUN npm install`
5. `COPY . .`
6. `EXPOSE 8000`
7. `CMD ["npm", "start"]`

When rebuilding the image, Docker checks whether each layer has changed.

### Scenario 1: Only Application Code Changes

Suppose you only modify `server.js`.

Docker can reuse the cached layers for:

* `FROM`
* `WORKDIR`
* `COPY package*.json`
* `RUN npm install`

Only the `COPY . .` layer (and the layers after it) need to be rebuilt.

As a result, the image builds much faster because dependencies are not reinstalled.

### Scenario 2: Dependencies Change

Suppose you install a new package:

```bash
npm install express-rate-limit
```

This updates `package.json` and `package-lock.json`.

Since the dependency files changed:

* `COPY package*.json` is rebuilt.
* `RUN npm install` runs again.
* All subsequent layers are rebuilt.

This ensures the container always contains the latest project dependencies.

---

## Why is this Dockerfile structure recommended?

If you copied the entire project before running `npm install`:

```dockerfile
COPY . .
RUN npm install
```

then **every source code change** would invalidate the cache, forcing Docker to execute `npm install` again.

By copying the dependency files first and the application code later, Docker can reuse the cached dependency layer whenever possible, resulting in much faster image builds.