# GitHub Actions CI/CD Guide 


  **Automate Build • Test • Deploy using GitHub Actions**


---

# What is CI/CD?

### Continuous Integration (CI)

* Automatically build & test code on every push

### Continuous Deployment (CD)

* Automatically deploy code after successful tests

---

# What is GitHub Actions?

**GitHub Actions** is a CI/CD tool by GitHub that allows you to:

* Automate workflows
* Run tests
* Build Docker images
* Deploy to servers/cloud

---

# Core Concepts

| Concept  | Meaning                |
| -------- | ---------------------- |
| Workflow | Automation file        |
| Job      | Group of steps         |
| Step     | Single task            |
| Runner   | Machine executing jobs |
| Action   | Reusable task          |

---

# Project Structure

```bash
.github/
└── workflows/
    └── ci.yml
```

---

# 1. Your First Workflow

## Create file: `.github/workflows/ci.yml`

```yaml
name: CI Pipeline

on:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test
```

---

# 2. Common Triggers

```yaml
on:
  push:
  pull_request:
  workflow_dispatch:
```

---

# 3. Run Tests

```yaml
- name: Run tests
  run: npm test
```

---

# 4. Build Docker Image

```yaml
- name: Build Docker image
  run: docker build -t my-app .
```

---

# 5. Push to Docker Hub

```yaml
- name: Login to Docker Hub
  run: echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin

- name: Push Image
  run: |
    docker tag my-app username/my-app
    docker push username/my-app
```

---

# 6. Secrets Management

Go to:

```
GitHub → Repo → Settings → Secrets → Actions
```

Add:

* `DOCKER_USERNAME`
* `DOCKER_PASSWORD`

Use in workflow:

```yaml
${{ secrets.SECRET_NAME }}
```

---

# 7. Deploy to Server (SSH)

```yaml
- name: Deploy to server
  uses: appleboy/ssh-action@v1
  with:
    host: ${{ secrets.HOST }}
    username: ${{ secrets.USER }}
    key: ${{ secrets.SSH_KEY }}
    script: |
      cd /app
      git pull
      docker-compose up -d --build
```

---

# 8. Multi-Job Pipeline

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build"

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploy"
```

---

# 9. Matrix Builds (Advanced)

```yaml
strategy:
  matrix:
    node-version: [16, 18, 20]
```

---

# 10. Caching Dependencies

```yaml
- uses: actions/cache@v3
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

---

# 11. Full CI/CD Pipeline Example

```yaml
name: Full CI/CD

on:
  push:
    branches: [ "main" ]

jobs:
  ci-cd:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Install
        run: npm install

      - name: Test
        run: npm test

      - name: Build Docker
        run: docker build -t my-app .

      - name: Login Docker
        run: echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin

      - name: Push Docker
        run: |
          docker tag my-app username/my-app
          docker push username/my-app
```

---

# 12. Debugging Workflows

* Check "Actions" tab in GitHub
* Add debug step:

```yaml
- run: echo "Debugging..."
```

---

# 13. Artifacts

```yaml
- uses: actions/upload-artifact@v3
  with:
    name: build-files
    path: dist/
```

---

# 14. Best Practices

* Use caching
* Use secrets (never hardcode)
* Keep workflows modular
* Separate CI & CD jobs
* Use Docker for consistency

---

# Real-world Architecture

For your microservices:

* Each service has its own workflow
* Build Docker image per service
* Push to registry
* Deploy via SSH / Kubernetes

---

# One-line Summary

 GitHub Actions = **Automate your entire development lifecycle**

---
