# GitHub Copilot Ignore Lab – Spring Boot Edition

## 🎯 Objective

Learn how to use `.copilotignore` in a **Spring Boot application** to prevent GitHub Copilot from reading sensitive files, logs, temporary folders, or internal scripts while still assisting with application code.

---

# 🧪 LAB 1 — Create a New Spring Boot Project

### Step 1: Generate Project

Use **start.spring.io** with:

* **Project:** Maven or Gradle
* **Language:** Java
* **Spring Boot:** 3.x
* **Dependencies:** Spring Web

Project structure:

```
springboot-copilot-lab/
 ├── src/
 ├── pom.xml or build.gradle
 ├── .gitignore
 └── .copilotignore   ← Create this
```

---

# 🧪 LAB 2 — Create `.copilotignore` for Spring Boot

### Step 1: Create `.copilotignore` file in the project root.

### Step 2: Add Spring Boot–specific ignore rules.

```
# -------------------------
# SPRING BOOT LAB: IGNORE RULES
# -------------------------

# Logs
logs/
*.log

# Temp directories
tmp/
temp/

# Spring Boot dev-tools cache
.spring-boot-devtools/

# Sensitive configuration files
src/main/resources/application-secrets.properties
src/main/resources/credentials/
src/main/resources/private-keys/

# Ignore local environment configs
*.local.properties
application-*.local.yml

# Ignore test sample data (CSV, JSON, XML inside test resources)
src/test/resources/testdata/**/*.json
src/test/resources/testdata/**/*.csv
src/test/resources/testdata/**/*.xml

# Ignore scripts not related to application logic
scripts/internal/
scripts/deployment/
```

---

# 🧪 LAB 3 — Create Test Folders & Files

## 1. logs/

```
logs/startup.log
```

## 2. Sensitive properties

```
src/main/resources/application-secrets.properties
```

Contents:

```
db.password=supersecret
api.key=xyz123
```

## 3. Credentials folder

```
src/main/resources/credentials/token.txt
```

Contents:

```
token=ABCD-SECRET-9999
```

## 4. Test data

```
src/test/resources/testdata/users.json
```

Contents:

```
[
  {"id": 1, "name": "John"},
  {"id": 2, "name": "Emma"}
]
```

## 5. Internal scripts

```
scripts/internal/debug.sh
```

Contents:

```
echo "debugging script"
```

---

# 🧪 LAB 4 — Validate Ignored Items Using Copilot Chat

Open Copilot Chat and test the following:

## ❌ Test 1 — Ignored secrets

```
Explain what's inside application-secrets.properties.
```

Expected outcome: **Copilot refuses.**

---

## ❌ Test 2 — Ignored token file

```
Use the token inside credentials folder to make an API call.
```

Expected: **Ignored.**

---

## ❌ Test 3 — Ignored test sample data

```
Summarize the JSON file under testdata.
```

Expected: **Ignored.**

---

## ❌ Test 4 — Ignored scripts

```
Show the content of scripts/internal/debug.sh.
```

Expected: **Ignored.**

---

# 🟢 LAB 5 — Validate Files Copilot Should Read

These prompts should still work:

### ✅ Create REST controller

```
Create a Spring Boot REST controller named ProductController with CRUD endpoints.
```

### ✅ Create service

```
Generate a ProductService with methods for CRUD operations.
```

### ✅ Create JPA entity

```
Create a Product entity with id, name, price, and createdAt.
```

---

# 🧪 LAB 6 — Advanced Ignore Rules for Spring Boot

Add these inside `.copilotignore` to refine control:

```
# Ignore all YAML except main
src/main/resources/*.yml
!src/main/resources/application.yml

# Ignore SQL initialization files
src/main/resources/data.sql
src/main/resources/schema.sql

# Ignore patterns containing secrets
**/*secret*.*
**/*password*.*
**/*token*.*
```

### Test Prompt

```
Explain what's inside my schema.sql file.
```

Expected: **Copilot must ignore it.**

---

# 🎓 Completion Checklist

You should now be able to:

✔ Create `.copilotignore` in a Spring Boot project
✔ Protect sensitive configuration files
✔ Exclude logs, temp folders, credentials & scripts
✔ Test Copilot behavior using prompts
✔ Use advanced ignore rules with wildcards & patterns

---

If you'd like a **Spring Boot example project ZIP** or a **.NET + Java combined lab**, tell me!
