# 🚀 DevOps Practical Assessment — Submission

<div align="center">

**Student:** Vinay Budde  
**GitHub:** [@Vinay-Budde](https://github.com/Vinay-Budde)  
**Date:** July 2026

---

![Linux](https://img.shields.io/badge/Linux-Terminal-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-Version%20Control-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## 📋 Table of Contents

- [Question 1 — Linux](#-question-1--linux-10-marks)
- [Question 2 — Git](#-question-2--git-20-marks)
- [Question 3 — GitHub](#-question-3--github-30-marks)
- [Question 4 — Docker](#-question-4--docker-40-marks)
- [Important Links](#-important-links)

---

## 🐧 Question 1 — Linux (10 marks)

> All tasks performed in the terminal. The folder `devops-test/` was created in the home directory and used throughout.

---

### Task 1a — Navigate to Home Directory & Print Full Path

**Command used:** `cd ~` then `pwd`

![Q1a - Home Directory](Question1/q1a.png)

---

### Task 1b — Create Folder Structure `devops-test/scripts/` and `devops-test/logs/`

**Commands used:** `mkdir -p devops-test/scripts` and `mkdir -p devops-test/logs`

![Q1b - Folder Structure](Question1/q1b.png)

---

### Task 1c — Create `setup.sh` with Content & Display

**Commands used:** `nano setup.sh` → added `echo 'DevOps Bootcamp'` → saved → `cat setup.sh`

![Q1c - setup.sh Created](Question1/q1c.png)

---

### Task 1d — Create a Hidden File with Content

**Command used:** `nano .hiddenfile` → added `I am hidden.` → saved → `cat .hiddenfile`

![Q1d - Hidden File](Question1/q1d.png)

---

### Task 1e — List All Files with Hidden, Sizes & Permissions

**Command used:** `ls -la`

![Q1e - ls -la](Question1/q1e.png)

---

### Task 1f — Create an Empty File in `logs/`

**Command used:** `touch empty.txt`

![Q1f - Empty File in logs/](Question1/q1f.png)

---

### Task 1g — Delete `logs/` Directory & Confirm

**Commands used:** `rm -rf logs/` → `ls`

![Q1g - Delete logs/](Question1/q1g.png)

---

## 🔧 Question 2 — Git (20 marks)

> All Git tasks were performed inside the `devops-test/` folder created in Question 1.

---

### Task 2a — Initialize Git Repository

**Command used:** `git init` then `git status`

![Q2a - git init](Question2/q2a.png)

---

### Task 2b — Configure Git Name & Email

**Commands used:**
```bash
git config user.name "Vinay Budde"
git config user.email "vinay851@example.com"
```

![Q2b - Git Config](Question2/q2b.png)

---

### Task 2c — Create `README.md` & Check `git status` Before/After

**Commands used:** `git status` → `nano README.md` → `git status`

![Q2c - README.md & git status](Question2/q2c.png)

---

### Task 2d — Stage README.md & First Commit

**Commands used:**
```bash
git add README.md
git commit -m "feat: initial commit with README"
git log -1
```

![Q2d - First Commit](Question2/q2d.png)

---

### Task 2e — Update README & Second Commit

**Commands used:**
```bash
echo "Status: Completed README.md." >> README.md
git add README.md
git commit -m "docs: update README status"
git log --oneline
```

![Q2e - Update README](Question2/q2e.png)

---

### Task 2f — Create `.gitignore` for `*.log` Files

**Commands used:**
```bash
nano .gitignore       # added: *.log
git add .gitignore
git commit -m "chore: added .gitignore"
```

![Q2f - .gitignore](Question2/q2f.png)

---

## 🐙 Question 3 — GitHub (30 marks)

> A public GitHub repository `devops-test` was created and linked to the local repository. A feature branch was created, a script committed, and a Pull Request was opened and merged.

---

### Task 3a — Create Public GitHub Repository

![Q3a - GitHub Repo Created](Question3/q3a.png)

---

### Task 3b — Link Remote & Push to `main`

![Q3b - Push to GitHub](Question3/q3b.png)

---

### Task 3c — Create & Switch to `feature-1` Branch

![Q3c - feature-1 Branch](Question3/q3c.png)

---

### Task 3d — Create `deploy.sh` & Commit on `feature-1`

![Q3d - deploy.sh](Question3/q3d.png)

---

### Task 3e — Push Branch, Open PR & Merge

![Q3e - PR Pushed & Merged](Question3/q3e.png)

---

## 🐳 Question 4 — Docker (40 marks)

> Docker Desktop was running throughout. All tasks used the `docker` CLI.

---

### Task 4a — Pull `nginx:latest` & List Images

![Q4a - Pull nginx:latest](Question4/q4a.png)

---

### Task 4b — Run `test-nginx` Container on Port 8090

![Q4b - Run test-nginx](Question4/q4b.png)

---

### Task 4c — Create `app.py` & `requirements.txt`

![Q4c - app.py & requirements.txt](Question4/q4c.png)

---

### Task 4d — Write the `Dockerfile`

![Q4d - Dockerfile](Question4/q4d.png)

---

### Task 4e — Build `flask-test:1.0` Image

![Q4e - Build Image](Question4/q4e.png)

---

### Task 4f — Run Container & Verify in Browser

![Q4f - Run Flask Container](Question4/q4f.png)

---

### Task 4g — Push Image to Docker Hub

![Q4g - Push to Docker Hub](Question4/q4g.png)

---

### Task 4h — Stop, Remove Container & Remove nginx Image

![Q4h - Cleanup](Question4/q4h.png)

---

## 🔗 Important Links

| Resource | URL |
|----------|-----|
| 📦 **devops-test Repo** | https://github.com/Vinay-Budde/devops-test |
| 🔀 **Pull Request #1** | https://github.com/Vinay-Budde/devops-test/pull/1 |
| 🐳 **Docker Hub Image** | https://hub.docker.com/r/vinay851/flask-test/tags |

---

<div align="center">

Made with ❤️ by **Vinay Budde**

</div>
