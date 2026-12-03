# KuzaDev Day 2 – Building and Running a Custom Website with Docker

## 1. Project Overview

Day 2 focused on building and deploying a simple website using Docker and Apache HTTP Server.

The practical demonstrated how to create a custom HTML webpage, package it into a Docker image, and run it inside a container. Instead of installing and configuring Apache directly on the host computer, Docker provided an isolated environment in which the web server could run.

This exercise introduced the process of turning application files into a reusable Docker image and using that image to create a running container.

## 2. Learning Objectives

By the end of this practical, the following objectives were addressed:

- Understand how Docker images can be used to package web applications.
- Create a basic HTML webpage.
- Understand the role of a Dockerfile in image creation.
- Use an existing Apache Docker image as a base image.
- Build a custom Docker image.
- Run a container from a custom image.
- Understand port mapping between the host and a container.
- Access a containerized website through a web browser.
- Inspect and manage Docker containers.

## 3. Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Docker | Building and running containers |
| Apache HTTP Server (`httpd:2.4`) | Serving the website |
| HTML | Creating the webpage |
| Dockerfile | Defining image build instructions |
| Ubuntu on WSL 2 | Running Docker commands |
| Windows 11 | Host operating system |

## 4. Project Structure

The project was organised in a working directory named `Day2`.

```text
Day2/
│
├── Dockerfile
└── index.html
```

- `index.html` contains the website content.
- `Dockerfile` contains the instructions used to build the custom Docker image.

## 5. Implementation Steps

### Step 1: Creating the Working Directory

A directory was created to keep the project files organised.

```bash
mkdir Day2
cd Day2
```

### Step 2: Creating the HTML Website

An HTML file named `index.html` was created. It contained a welcome message and information identifying the webpage as a Docker-hosted website.

The HTML file provided the actual content that Apache would deliver to visitors.

### Step 3: Creating the Dockerfile

The Dockerfile contained two instructions:

```dockerfile
FROM httpd:2.4
COPY index.html /usr/local/apache2/htdocs/
```

**Explanation:**

- `FROM httpd:2.4` specifies the official Apache HTTP Server image as the base image. This provides the web server environment.
- `COPY index.html /usr/local/apache2/htdocs/` copies the custom webpage into Apache's default document directory, where it can be served to browser requests.

### Step 4: Building the Docker Image

The following command was used to build the custom image:

```bash
docker build -t edith-first-website .
```

**Explanation:**

- `docker build` instructs Docker to build an image.
- `-t` assigns a name or tag to the image.
- `edith-first-website` is the name assigned to the custom image.
- `.` specifies the current directory as the build context, allowing Docker to access the Dockerfile and website file.

The resulting image contained the Apache web server and the custom HTML webpage.

### Step 5: Running the Container

The custom image was used to create and start a container:

```bash
docker run -d -p 8080:80 --name edith-website edith-first-website
```

**Explanation:**

- `docker run` creates and starts a container.
- `-d` runs the container in detached mode, meaning it runs in the background.
- `-p 8080:80` maps port 8080 on the host computer to port 80 inside the container.
- `--name edith-website` assigns a name to the container.
- `edith-first-website` specifies the image used to create the container.

### Step 6: Accessing the Website

The website was accessed through a browser using:

```text
http://localhost:8080
```

The browser request reached port 8080 on the host computer and was forwarded to port 80 inside the container, where Apache served the HTML webpage.

This demonstrated how a service running inside a Docker container can be accessed from outside the container through port mapping.

### Step 7: Inspecting Docker Resources

Several Docker commands were used to inspect the image and running container.

```bash
docker images
docker ps
docker port edith-website
```

Additional commands allowed inspection of the website files inside the container:

```bash
docker exec edith-website ls /usr/local/apache2/htdocs/
docker exec edith-website cat /usr/local/apache2/htdocs/index.html
```

These commands helped verify the image, container status, port mapping, and location of the website file.

### Step 8: Cleaning Up

After completing the practical, the container was stopped and removed.

```bash
docker stop edith-website
docker rm edith-website
```

Stopping a container halts its running processes, while removing it deletes the stopped container. The custom image remains available locally unless it is separately removed.

## 6. Key Concepts Learned

### Dockerfile

A Dockerfile provides instructions for building a Docker image. It helps make image creation repeatable.

### Base Image

A base image provides the starting environment for a custom image. In this practical, the Apache `httpd:2.4` image supplied the web server.

### Docker Image

A Docker image is a packaged, reusable template containing the application files and the environment required to run them.

### Docker Container

A container is a running instance of an image. The `edith-website` container ran the Apache web server and served the custom webpage.

### Port Mapping

Port mapping makes a service inside a container accessible through a port on the host computer. In this exercise, host port `8080` was mapped to container port `80`.

## 7. Learning Outcomes

The practical demonstrated that:

- A simple HTML website can be packaged into a Docker image.
- Existing Docker Hub images can be reused as the foundation for custom images.
- A Dockerfile makes it possible to define how an image should be built.
- Docker containers can run web servers without requiring Apache to be installed directly on the host.
- Port mapping enables communication between the host computer and a container.
- Docker provides commands for inspecting, stopping, and removing containers.

## 8. Conclusion

Day 2 provided practical experience in building and deploying a custom website using Docker. By combining an HTML webpage with the Apache HTTP Server image, a custom Docker image was created and used to run a website inside a container.

The exercise established an understanding of the relationship between Dockerfiles, images, containers, and port mapping. These concepts provide a foundation for deploying more complex applications using Docker.

## 9. Author

**Edith Ronoh**

**Project:** KuzaDev Docker Learning Journey
