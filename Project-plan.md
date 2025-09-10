# Project Report Template

## Common

The project demo should include:

- [ ] High-level flow/pipeline diagram  
- [ ] Repository containing pipeline code  
- [ ] Functioning pipeline demonstration  
- [ ] Duration **≤ 10 minutes**  

### Application Requirements

- [ ] Versioning support  
- [ ] Embedded database  
- [ ] User data storage  

> Example applications may include any item from this [list of CMS platforms](https://en.wikipedia.org/wiki/List_of_content_management_systems).

---

## Continuous Integration (CI)

Design and implement CI:

- **Application Git repository**
  - [ ] Branching strategy defined  
  - [ ] `README.md` with description and usage  

- **Pipeline Git repository**
  - [ ] Branching strategy defined  
  - [ ] `README.md` with documentation  

- **Pipeline triggers** (push/merge/commit):
  - [ ] Code validation (linting, formatting, static analysis)  
  - [ ] Container build and deployment  
  - [ ] Automated tests (unit, integration, functional)  

---

## Continuous Delivery (CD)

Design and implement CD pipelines:

- [ ] **Green deployment** (zero downtime)
- [ ] **Upgrade flow** (preserve user data)
- [ ] **Rollback mechanism** (automatic/manual rollback on failure)
- [ ] **Notification system** (alerts on pipeline events)
- [ ] **Pipeline performance testing** (execution time, stability)

---

## Example of Project Report

**Project Reporter:** First Name, Last Name  
**Group Number:** m-sa2-XX-XX  

---

### 1. Application Description

- **Application name:** `<insert name>`  
- **Programming language(s):** `<insert language>`  
- **Database type:** `<insert DB>`  
- **Repository / site / package link:** `<insert link>`  

---

### 2. Pipeline – High-Level Design

*(Insert diagram here, e.g., PNG, Mermaid, PlantUML)*  

---

### 3. Technologies Used

- **Orchestration:** Jenkins, GitLab Runners, Cron, KubePlayer, ...  
- **Automation tools:** Ansible, Puppet, Bash, Python, ...  
- **CI implementation:** Trigger type (hook/schedule/poll), tests, checks ...  
- **Deployment flows:**  
  - New deployment  
  - Upgrade deployment  

- **Rollback strategy:**  
  - Rollback process description  
  - Trigger conditions  
  - Implementation details  

---

### 4. References & Links

- [Pipeline code repository](#)  
- [Additional resource 1](#)  
- [Additional resource 2](#)  