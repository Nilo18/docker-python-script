# docker-python-script

This project demonstrates Docker containers, a custom Python image, and named volumes. The commands were run in the GitHub Codespaces terminal.

## Part 1 – Run containers and check internet access

### 1. Run the Hello World container

```bash
docker run hello-world
```

Docker pulled the image on the first run. The container printed `Hello from Docker!`.

![Docker pulls and runs the Hello World image](screenshots/hello-world.png)

### 2. Start an interactive Ubuntu container

```bash
docker run -it ubuntu bash
```

The `root@…:/#` prompt shows that Bash is running inside the Ubuntu container.

![Ubuntu image pull and interactive root prompt](screenshots/ubuntu-shell.png)

### 3. Install curl and check internet access

Run these commands inside the Ubuntu container.

```bash
apt-get update
apt-get install -y curl
curl -I https://google.com
```

The first two commands refresh the package index and install curl. The last command requests HTTP headers. The `HTTP/2 301` response and the redirect to `https://www.google.com/` confirm the container reached Google.

![curl receives an HTTP 301 response inside Ubuntu](screenshots/curl-response.png)

### 4. Exit the Ubuntu container

```bash
exit
```

This exits Bash and returns to the Codespaces repository terminal.

## Part 2 – Build and run a Python image

### 1. Open the project folder

The GitHub repository was created before opening Codespaces. In the Codespaces terminal, the project folder is `/workspaces/docker-python-script`.

```bash
cd /workspaces/docker-python-script
```

### 2. Create the Python script

Create [app.py](app.py) in the repository root using GitHub’s web editor and commit it to `main`. The script prints `Hello, World!` when the container runs.

```python
print("Hello, World!")
```

### 3. Create the Dockerfile

In the same folder, create and commit a file named `Dockerfile` with a capital D and no extension. It starts from the Python 3.12 slim image, copies the script into `/app`, and sets the command that runs when the container starts.

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY app.py .
CMD ["python", "app.py"]
```

In the Codespaces terminal, pull the commits made on GitHub.

```bash
git pull
```

### 4. Build the image

```bash
docker build -t docker-python-script .
```

The final dot uses the current directory as the build context. Docker builds the image and saves it as `docker-python-script:latest`.

![Build output showing the Python base image, copied script, and resulting image](screenshots/image-build.png)

### 5. Run the image

```bash
docker run --rm docker-python-script
```

The container runs the script and prints `Hello, World!`. The `--rm` flag removes the container after it exits.

![The custom container prints Hello, World!](screenshots/python-output.png)

### 6. Tag and list images

```bash
docker tag docker-python-script docker-python-script:v1
docker images
```

The tag command adds `v1` to the image. Use `docker images` to list all local images. The screenshot shows the focused check below, where `latest` and `v1` share image ID `99fb3cdae6cf`.

```bash
docker images docker-python-script
```

![The latest and v1 tags share the same image ID](screenshots/image-tags.png)

## Part 3 – Persist data with a named volume

### 1. Create the named volume

```bash
docker volume create assignment-data
```

Docker prints the name of the created volume, `assignment-data`.

![Docker creates the assignment-data volume](screenshots/volume-create.png)

### 2. Mount the volume and write a file

```bash
docker run --rm -v assignment-data:/data ubuntu sh -c 'echo "Saved in the volume" > /data/message.txt'
```

This mounts the volume at `/data` and writes `message.txt` inside it. The redirect sends the text to the file, so there is no terminal output. The container is removed when it exits.

![An Ubuntu container writes message.txt to the mounted volume](screenshots/volume-write.png)

### 3. Read the file from a second container

```bash
docker run --rm -v assignment-data:/data ubuntu cat /data/message.txt
```

A new container mounts the same volume and prints `Saved in the volume`. This confirms that the file persisted after the first container was removed.

![A second container reads the saved file from the same volume](screenshots/volume-read.png)

