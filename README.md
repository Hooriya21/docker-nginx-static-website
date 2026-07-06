# Dockerized Static Website Deployment with Nginx

A simple static website containerized using **Docker** and served through the **Nginx** web server.

This project demonstrates the basics of containerization by packaging HTML and CSS files into a Docker image and running them inside a container.

---

## 🚀 Technologies Used

- Docker
- Nginx
- HTML5
- CSS3

---

## 📂 Project Structure

```
docker-nginx-static-website/
│── Dockerfile
│── .dockerignore
│── index.html
│── style.css
│── README.md
└── screenshots/
    ├── website.png
    ├── commands.png
    └── docker-ps.png
```

---

## 🐳 Docker Commands

### Build the Docker Image

```bash
docker build -t docker-static-website:v1 .
```

### Run the Container

```bash
docker run -d --name docker-static-container -p 8080:80 docker-static-website:v1
```

### View Running Containers

```bash
docker ps
```

---

## 📸 Screenshots

### Website

![Website](screenshots/website.png)

### Docker Build & Image

![Docker Commands](screenshots/commands.png)

### Running Container

![Docker PS](screenshots/docker-ps.png)

---

## 📚 Key Learnings

- Building Docker images
- Running Docker containers
- Writing a Dockerfile
- Port Mapping
- Serving static websites using Nginx
- Understanding Docker build context

---

## 👩‍💻 Author

**Hooriya Naaz**

B.Tech Computer Science Engineering Student