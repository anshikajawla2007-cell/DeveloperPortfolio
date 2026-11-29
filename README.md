# 🚀 DeveloperPortfolio — Beginner Developer Ecosystem Portfolio

Welcome to my **Beginner Developer Ecosystem Portfolio**, created as part of my semester capstone project. This repository showcases the technical skills, tools, and practical knowledge I developed throughout the semester, covering Linux fundamentals, Bash scripting, Git & GitHub, REST API interaction, documentation, and professional development.

The project demonstrates my journey as a beginner developer through hands-on tasks, automation scripts, API integration, documentation, and a personal portfolio website.

---

## 👩‍💻 About Me

Hi! I'm **Anshika Jawla**, a beginner developer passionate about technology, programming, problem-solving, and continuous learning.

This portfolio represents my learning journey throughout the semester and provides evidence of my practical work in Linux, Shell Scripting, Git, APIs, and web development.

---

## 🎯 Project Objectives

- Learn and practice Linux commands.
- Understand system hardware and software information.
- Automate tasks using Bash shell scripts.
- Develop Git and GitHub version-control skills.
- Interact with REST APIs using `curl`.
- Process JSON data using `jq`.
- Write structured technical documentation using Markdown.
- Build a professional resume and developer profile.
- Create and deploy a portfolio website using GitHub Pages.

---

## 📂 Repository Structure

```text
DeveloperPortfolio/
│
├── Linux/
│   ├── system_profile.md
│   └── commands_output.txt
│
├── ShellScripts/
│   ├── sysinfo.sh
│   ├── sysinfo_output.txt
│   └── backup.sh
│
├── API/
│   ├── github_profile.json
│   ├── sample_posts.json
│   └── api_summary.md
│
├── Portfolio/
│   ├── resume.pdf
│   └── learning_roadmap.md
│
├── Screenshots/
│   ├── backup_demo.png
│   ├── github_profile.png
│   └── linkedin_profile.png
│
├── .gitignore
├── index.html
└── README.md
```

---

## 📚 Lab 1: Linux Commands & System Documentation

**Course Outcome: CO1**

This section demonstrates the use of Linux commands for system information gathering, file management, process monitoring, disk usage, and memory analysis.

### Topics Covered

- Linux command-line fundamentals
- File permissions and directory listing
- CPU and hardware information
- RAM and storage information
- Operating system and kernel details
- Binary number conversion

### Commands Practiced

| Command | Purpose |
|---|---|
| `ls -la` | Lists files and directories with permissions |
| `lscpu` | Displays CPU architecture and specifications |
| `free -h` | Displays memory usage |
| `lsblk` | Displays storage devices |
| `uname -a` | Displays kernel and system information |
| `ps aux` | Lists running processes |
| `df -h` | Displays filesystem disk usage |

### Deliverables

- `Linux/system_profile.md` — System specifications and binary conversion documentation.
- `Linux/commands_output.txt` — Saved Linux command outputs.

---

## ⚙️ Lab 2: Shell Scripting & Automation

**Course Outcome: CO2**

This section demonstrates practical automation using Bash shell scripts.

### Script 1: `sysinfo.sh`

Generates a system information report containing:

- Developer name, roll number, and date
- CPU model and core count
- Total and used RAM
- Top three processes by CPU usage
- Formatted report output

Run the script:

```bash
./ShellScripts/sysinfo.sh
```

Save the report:

```bash
./ShellScripts/sysinfo.sh > ShellScripts/sysinfo_output.txt
```

### Script 2: `backup.sh`

Automates folder backup by:

- Validating user input
- Checking whether the source folder exists
- Creating compressed `.tar.gz` backups
- Adding timestamps to backup filenames
- Displaying backup file size
- Logging backup operations

Run the script:

```bash
./ShellScripts/backup.sh ~/DeveloperPortfolio
```

Make scripts executable:

```bash
chmod +x ShellScripts/sysinfo.sh
chmod +x ShellScripts/backup.sh
```

---

## 🌐 Lab 3: GitHub Repository & API Interaction

**Course Outcome: CO3**

This section demonstrates version control, repository management, and REST API interaction.

### Git & GitHub Skills

- Repository creation and management
- Git initialization and cloning
- Staging and committing files
- Conventional commit messages
- `.gitignore` configuration
- Git history management
- GitHub repository documentation

### API Interaction

#### GitHub REST API

Fetches public GitHub profile information using:

```bash
curl https://api.github.com/users/anshikajawla2007-cell
```

The response is saved in:

```text
API/github_profile.json
```

Extract profile information using `jq`:

```bash
cat API/github_profile.json | jq '{name:.name, repos:.public_repos, followers:.followers, joined:.created_at}'
```

#### JSONPlaceholder API

Fetch sample posts:

```bash
curl https://jsonplaceholder.typicode.com/posts > API/sample_posts.json
```

Count the returned JSON records:

```bash
cat API/sample_posts.json | jq length
```

### Deliverables

- `API/github_profile.json`
- `API/sample_posts.json`
- `API/api_summary.md`

---

## 💼 Lab 4: Developer Portfolio & Career Roadmap

**Course Outcome: CO4**

This section focuses on professional development, career planning, and showcasing technical skills.

### 📄 Technical Resume

A professional one-page resume containing:

- Contact information
- GitHub profile
- LinkedIn profile
- Education
- Technical skills
- Projects

Location:

```text
Portfolio/resume.pdf
```

### 🗺️ Learning Roadmap

A semester-wise roadmap outlining future learning goals, technical skill development, certifications, and specialization plans.

Location:

```text
Portfolio/learning_roadmap.md
```

### 👩‍💻 GitHub Profile

- Professional profile
- Developer bio
- Skills
- Profile README
- Pinned repositories

### 💼 LinkedIn Profile

- Professional headline
- Education details
- Technical skills
- Projects
- Professional networking

### 🌍 Portfolio Website

A personal portfolio website built using HTML and CSS and deployed using GitHub Pages.

Website features:

- About Me section
- Skills section
- Projects section
- Contact information
- GitHub and LinkedIn links

---

## 🛠️ Technologies & Tools

| Technology / Tool | Purpose |
|---|---|
| Linux / Ubuntu | Command-line environment |
| Bash | Shell scripting and automation |
| Git | Version control |
| GitHub | Repository hosting |
| Markdown | Technical documentation |
| `curl` | API requests |
| `jq` | JSON data processing |
| HTML | Portfolio website structure |
| CSS | Website styling |
| GitHub Pages | Website deployment |

---

## 📸 Screenshots & Evidence

Screenshots demonstrating project execution and completion are stored in the `Screenshots/` folder.

| Screenshot | Description |
|---|---|
| `backup_demo.png` | Successful folder backup execution |
| `github_profile.png` | GitHub profile |
| `linkedin_profile.png` | LinkedIn profile |

---

## 📈 Learning Outcomes

Through this capstone project, I gained practical experience in:

- Navigating and using Linux systems.
- Executing and understanding Linux commands.
- Writing and executing Bash automation scripts.
- Creating compressed backups and log files.
- Managing projects using Git and GitHub.
- Understanding REST API requests and responses.
- Processing JSON data using `jq`.
- Writing professional Markdown documentation.
- Creating a technical resume.
- Developing a career learning roadmap.
- Building and deploying a personal website.
- Improving problem-solving and technical skills.

---
## 🔗 Connect With Me

- **GitHub:** [Anshika Jawla](https://github.com/anshikajawla2007-cell)
- **GitHub Repository:** [DeveloperPortfolio](https://github.com/anshikajawla2007-cell/DeveloperPortfolio)
- **LinkedIn:** [Connect with me on LinkedIn](https://www.linkedin.com/in/anshika-jawla-36b9a842a/)
- **Portfolio Website:** [Visit My Portfolio](https://anshikajawla2007-cell.github.io/DeveloperPortfolio/)

## 🚀 Deployment

This portfolio website is hosted using **GitHub Pages**.

Once enabled, it can be accessed at:

https://anshikajawla2007-cell.github.io/DeveloperPortfolio/

---

## 📌 Conclusion

The Beginner Developer Ecosystem Portfolio represents the practical application of the skills learned throughout the semester. It combines Linux system knowledge, automation, version control, API interaction, technical documentation, and professional portfolio development into one organized repository.

This capstone serves as a foundation for future learning, projects, and career development in software engineering.

---

⭐ *Thank you for visiting my DeveloperPortfolio repository!*
