
# Docker Foundation Notes

## 1. Introduction to Docker

Docker is a containerization platform used to package and run applications in isolated environments called containers.

### Important Docker Concepts

- **Docker Image:** A read-only template used to create containers.
- **Docker Container:** A running or stopped instance of an image.
- **Docker Hub:** A registry for storing and sharing Docker images.
- **Port Mapping:** Connects a host machine port to a container port.
- **Docker Engine:** Responsible for building and running containers.

### Images Used in This Practical

| Image | Purpose |
|---|---|
| `nginx:latest` | Web server |
| `ubuntu:latest` | Linux operating system |

---

## 2. Listing Docker Containers

### Command

```bash
docker ps -a
```

Displays all containers, including running and stopped containers.

### Important Commands

| Command | Description |
|---|---|
| `docker ps` | Lists running containers |
| `docker ps -a` | Lists all containers |
| `docker ps -q` | Displays running container IDs |
| `docker ps -aq` | Displays all container IDs |

### Understanding Container Status

| Status | Meaning |
|---|---|
| Up | Container is running |
| Exited (0) | Container stopped successfully |
| Exited (1) | Container stopped with an error |
| Created | Container created but not started |

**Important:** A container stops when its main process finishes or is terminated.

---

## 3. Running an Nginx Container

### Command

```bash
docker run -p 9999:80 nginx:latest
```

This command creates and starts an Nginx container with port mapping.

### Command Breakdown

| Part | Meaning |
|---|---|
| `docker run` | Creates and starts a container |
| `-p` | Publishes a port |
| `9999` | Host machine port |
| `80` | Container port |
| `nginx:latest` | Docker image |

### Port Mapping

Port mapping connects a port on the host machine to a port inside the container.

**Syntax:**

```bash
docker run -p HOST_PORT:CONTAINER_PORT IMAGE
```

Example:

```bash
docker run -p 9999:80 nginx:latest
```

Browser URL:

```text
http://localhost:9999
```

In GitHub Codespaces, access the forwarded port through the Ports tab.

### Understanding Nginx Logs

Example:

```text
"GET / HTTP/1.1" 200 896
```

- GET: HTTP request method.
- `/`: Requested homepage.
- 200: Successful HTTP response.
- 896: Response size in bytes.

Another example:

```text
"GET /favicon.ico HTTP/1.1" 404
```

This means the requested favicon file was not found.

| HTTP Status | Meaning |
|---|---|
| 200 | OK |
| 301 | Redirect |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

---

## 4. Running Containers in Detached Mode

### Command

```bash
docker run -d -p 9999:80 nginx:latest
```

The `-d` option runs the container in detached mode (background).

### Command Breakdown

- `-d`: Detached mode.
- `-p`: Port mapping.
- `9999`: Host port.
- `80`: Container port.
- `nginx:latest`: Image name.

Docker returns a container ID.

Example:

```text
eb8a56a21a8a0507a249e179f5e3932d3ad317263b14a4e0c9ecacafb910152e
```

### Foreground vs Detached Mode

| Foreground | Detached |
|---|---|
| `docker run nginx` | `docker run -d nginx` |
| Attached to terminal | Runs in background |
| Logs displayed directly | Logs accessed separately |
| Ctrl+C stops the foreground process | Host terminal remains available |

### View Container Logs

```bash
docker logs CONTAINER_ID
```

Follow logs continuously:

```bash
docker logs -f CONTAINER_ID
```

---

## 5. Accessing a Running Container Using Docker Exec

The `docker exec` command executes commands inside an already running container.

### Incorrect Command

```bash
docker exec -it CONTAINER_ID
```

Error:

```text
docker exec requires at least 2 arguments
```

Reason: Docker exec requires a container ID/name and a command.

### Correct Command

```bash
docker exec -it CONTAINER_ID bash
```

### Understanding the Command

| Option | Meaning |
|---|---|
| `docker exec` | Execute a command inside a container |
| `-i` | Interactive mode |
| `-t` | Allocate a terminal |
| `bash` | Start Bash shell |

After executing the command, the terminal prompt changes:

```bash
root@eb8a56a21a8a:/#
```

This means you are inside the container.

### Useful Commands Inside a Container

Check current user:

```bash
whoami
```

Check current directory:

```bash
pwd
```

List files:

```bash
ls
```

Change directory:

```bash
cd /usr/share/nginx/html
```

**Important:** `docker exec` works only with running containers.

---

## 6. Understanding the Nginx Web Root Directory

Nginx serves static website files from:

```bash
/usr/share/nginx/html
```

Navigate to this directory:

```bash
cd /usr/share/nginx/html
```

List its contents:

```bash
ls
```

Default output:

```text
50x.html
index.html
```

### Important Files

- `index.html`: Default Nginx homepage.
- `50x.html`: Default server error page.

### Removing Default Website Files

Command:

```bash
rm -rf *
```

This removes all visible files and directories in the current directory.

### Important Linux Commands

| Command | Description |
|---|---|
| `pwd` | Displays current directory |
| `ls` | Lists files |
| `cd directory` | Changes directory |
| `rm file` | Removes a file |
| `rm -r directory` | Removes a directory recursively |
| `rm -rf *` | Forcefully removes matching contents |

**Warning:** `rm -rf` is destructive. Always verify your location using `pwd` before running it.

---

## 7. Installing Packages Inside a Container

### Update Package Repository

```bash
apt update
```

Purpose:

- Downloads the latest package information.
- Refreshes the local package index.
- Does not automatically upgrade installed packages.

### Install Git

```bash
apt install git
```

Git is a version control system used to manage source code and clone repositories.

### Important APT Commands

| Command | Description |
|---|---|
| `apt update` | Updates package information |
| `apt install git` | Installs Git |
| `apt upgrade` | Upgrades installed packages |
| `apt remove git` | Removes Git |
| `apt list --upgradable` | Lists upgradeable packages |

**Important Docker Concept:**

Installing Git inside a container does not install Git on the host machine.

The installation belongs to the container's writable filesystem layer.

---

## 8. Cloning a Git Repository Inside a Container

After installing Git, clone the project repository.

### Command

```bash
git clone https://github.com/devopsinsiders/StreamFlix
```

This downloads the repository into the current working directory.

Our current location:

```bash
/usr/share/nginx/html
```

Therefore, Git creates:

```text
/usr/share/nginx/html/StreamFlix/
```

Navigate into the project:

```bash
cd StreamFlix/
```

List project files:

```bash
ls
```

Example output:

```text
README-Linux.md
README.md
assets
avatar.png
favicon.ico
index.html
logo192.png
logo512.png
manifest.json
robots.txt
```

These files contain the website's HTML, images, assets, and supporting resources.

---

## 9. Copying Website Files into the Nginx Web Root

The objective is to make the cloned website accessible through Nginx.

### Copy Command

```bash
cp -r * /usr/share/nginx/html
```

### Command Breakdown

| Part | Meaning |
|---|---|
| `cp` | Copy files |
| `-r` | Copy directories recursively |
| `*` | All visible files and directories in the current directory |
| `/usr/share/nginx/html` | Destination directory |

After copying, the structure looks like:

```text
/usr/share/nginx/html/
│
├── README-Linux.md
├── README.md
├── assets/
├── avatar.png
├── favicon.ico
├── index.html
├── logo192.png
├── logo512.png
├── manifest.json
├── robots.txt
└── StreamFlix/
```

### Removing the Nested Project Directory

Command:

```bash
rm -r StreamFlix/
```

Final structure:

```text
/usr/share/nginx/html/
│
├── README-Linux.md
├── README.md
├── assets/
├── avatar.png
├── favicon.ico
├── index.html
├── logo192.png
├── logo512.png
└── robots.txt
```

Now Nginx can serve the project's `index.html` as its default homepage.

**Important:** Cloning a repository into a subdirectory does not automatically make its homepage available at the root URL. The website files must be placed in the Nginx document root.

### Better Copy Command

An alternative that also copies hidden files is:

```bash
cp -a StreamFlix/. .
```

This copies the contents of `StreamFlix`, including hidden files, into the current directory.

---

## 10. Docker Commands – Quick Revision Sheet

| Command | Description |
|---|---|
| `docker images` | Lists downloaded images |
| `docker pull nginx` | Downloads an image |
| `docker ps` | Lists running containers |
| `docker ps -a` | Lists all containers |
| `docker run nginx` | Creates and runs Nginx |
| `docker run -d nginx` | Runs in detached mode |
| `docker run -p 9999:80 nginx` | Runs with port mapping |
| `docker exec -it ID bash` | Opens container shell |
| `docker logs ID` | Views container logs |
| `docker stop ID` | Stops a container |
| `docker start ID` | Starts a stopped container |
| `docker restart ID` | Restarts a container |
| `docker rm ID` | Removes a stopped container |
| `docker rmi IMAGE` | Removes an image |

---

## 11. Complete Practical Workflow

The following sequence reproduces the Nginx website deployment.

### Step 1: Run Nginx Container

```bash
docker run -d -p 9999:80 --name streamflix nginx:latest
```

### Step 2: Access the Container

```bash
docker exec -it streamflix bash
```

### Step 3: Navigate to Nginx Web Root

```bash
cd /usr/share/nginx/html
```

### Step 4: Remove Default Nginx Files

```bash
rm -rf *
```

### Step 5: Update Package Repository

```bash
apt update
```

### Step 6: Install Git

```bash
apt install git -y
```

### Step 7: Clone Website Repository

```bash
git clone https://github.com/devopsinsiders/StreamFlix
```

### Step 8: Copy Website Files

```bash
cp -a StreamFlix/. .
```

### Step 9: Remove Cloned Repository Directory

```bash
rm -rf StreamFlix
```

### Step 10: Verify Website Files

```bash
ls
```

### Step 11: Open Website

```text
http://localhost:9999
```

In GitHub Codespaces, access port 9999 through the forwarded Ports tab.

---

## 12. Important Docker Concepts

### A. Docker Image vs Container

| Docker Image | Docker Container |
|---|---|
| Template | Instance of an image |
| Read-only base | Has a writable layer |
| Used to create containers | Runs applications |
| Example: `nginx:latest` | Example: `streamflix` |

### B. Docker Run vs Docker Exec

| docker run | docker exec |
|---|---|
| Creates and starts a container | Executes a command in an existing container |
| Uses an image | Uses a container ID or name |
| Can run in foreground/background | Works inside a running container |

### C. Container Filesystem Persistence

When you install Git, delete files, and copy website files inside a container, these changes are stored in its writable layer.

Important points:

- Stopping a container does not delete its changes.
- Restarting the same container preserves its writable-layer changes.
- Removing a container deletes its writable layer.
- Creating a new container from the original image starts with the original image contents.

For permanent and reusable application data, Docker volumes and bind mounts are commonly used.

### D. Manual Changes vs Dockerfile

In this practical, Git was installed and website files were copied manually inside the container.

This is useful for learning Docker fundamentals.

However, real-world DevOps commonly uses a Dockerfile to automate these steps and build a reusable custom image.

---

## 13. What to Learn Next

After completing Docker fundamentals, follow this learning sequence:

1. **Docker Images:** `docker pull`, `docker images`, `docker rmi`.
2. **Container Lifecycle:** `create`, `start`, `stop`, `restart`, `rm`.
3. **Dockerfile:** Build your own custom Nginx image.
4. **Docker Volumes:** Persist website data outside containers.
5. **Docker Networking:** Understand communication between containers.
6. **Docker Compose:** Run multiple services together.
7. **Docker Hub:** Push and pull custom images.
8. **Docker + CI/CD:** Automate image building and deployment.

---

## 14. Practice Questions

1. Which command displays both running and stopped containers?
2. What does `-d` mean in `docker run -d`?
3. What does `docker exec -it container bash` do?
4. What does `-p 9999:80` mean?
5. What is the default Nginx document root?
6. What happens when you remove a container?
7. What is the difference between `docker run` and `docker exec`?
8. What does `apt update` do?
9. Why do we use `git clone`?
10. Why do we copy website files into `/usr/share/nginx/html`?

---

## 15. Final Summary

In this practical, we learned:

- How to list Docker containers.
- How to understand container statuses.
- How to run Nginx containers.
- How to use port mapping.
- How to run containers in detached mode.
- How to access containers using Docker Exec.
- How to navigate Linux directories.
- How to install Git inside a container.
- How to clone a GitHub repository.
- How to copy website files into the Nginx document root.
- How to serve a static website using Nginx.

**Key Takeaway:** Docker allows us to run applications in isolated containers. We used an Nginx container, installed Git, cloned a website repository, and deployed its static files through the Nginx web server.

This practical provides a foundation for learning Dockerfiles, Docker Volumes, Docker Networking, Docker Compose, and containerized DevOps deployments.
