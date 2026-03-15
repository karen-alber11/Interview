# ABM Egypt – Python Developer Assessment

## Candidate

Karen Alber - 01202022521 - karenalber.work@gmail.com

## Overview

This repository contains my submission for the **ABM Egypt Python Developer (Automation & Crawling) Assessment**.
The tasks focus on **browser automation, network interception, scraping, and scalable system design**.

The repository includes:

* Automation experiments and trials for **Task 1 and Task 2**
* Video demonstrations of the execution
* Architecture designs for **Task 4**
* Supporting notes and comments

---

# Repository Structure

```
.
├── Task_1_&_Task_2.ipynb
├── hint.txt
├── Task 1 CELL 1.webm
├── TASK 1 CELL 2.webm
├── TASK 1 CELL 4.webm
├── Task 4.pdf
└── README.md
```

---

# Task 1 – Automation (Stealth Assessment)

### Objective

Use Python with Playwright to:

* Open the test page
* Solve the **Cloudflare Turnstile verification**
* Submit the form
* Retrieve the **Turnstile token**
* Run the process **10 times**
* Achieve a **minimum success rate of 60%**
* Demonstrate execution in both **headless and headed modes**
* Record the process via video

### Implementation

All experiments and trials are implemented in:

```
Task_1_&_Task_2.ipynb
```

The notebook includes:

* Playwright setup
* Automation logic
* Token retrieval
* Retry logic
* Success-rate calculation
* Headless / non-headless testing

### Execution Videos

The following recordings demonstrate the notebook outputs:

| Video                  | Description                               |
| ---------------------- | ----------------------------------------- |
| **Task 1 CELL 1.webm** | Output demonstration for Cell 1 in Task 1 |
| **TASK 1 CELL 2.webm** | Output demonstration for Cell 2 in Task 1 |
| **TASK 1 CELL 4.webm** | Output demonstration for Cell 4 in Task 1 |

These correspond directly to the **commented sections inside the notebook**.

---

# Task 2 – Network Interception

### Objective

Using Python Playwright:

* Load the page
* Intercept and block the **Turnstile captcha script**
* Capture captcha parameters including:

  * Sitekey
  * Pageaction
  * cdata
  * pagedata
* Inject a **valid token obtained from Task 1**
* Submit the form to obtain:

```
Success! Verified
```

### Implementation

The interception logic and token injection are also implemented in:

```
Task_1_&_Task_2.ipynb
```

The notebook demonstrates:

* Network interception using Playwright routing
* Capturing captcha parameters
* Preventing the captcha from loading
* Injecting the verification token manually
* Verifying the submission result

---

# hint.txt

```
hint.txt
```

This file contains **comments and observations related to Task 1 and Task 2**, including:

* Notes about Turnstile behavior
* Token limitations (single-use tokens)
* Handling retries and timing issues
* Implementation considerations during experimentation

This file is provided as **documentation of my reasoning and testing approach**.

---

# Task 4 – System Architecture Design

```
Task 4.pdf
```

This document contains **two architecture designs** for a scalable automation and crawling system.

The architecture includes:

### Core Components

* **Message Queue**

  * RabbitMQ for distributed task scheduling

* **Worker Nodes**

  * Horizontally scalable crawler workers

* **SQL Database**

  * Storage for scraped data and task metadata

* **Microservices**

  * Task manager
  * Worker service
  * Monitoring services

### Monitoring Stack

The architecture includes monitoring for:

* System health
* Worker load
* Queue depth
* Error logging
* Performance metrics

### Reliability Features

* Worker auto-scaling
* Failover mechanisms
* Task retry strategies
* Monitoring-based alerts
* Recovery pipelines

Both architectures illustrate **different approaches to scaling and fault tolerance**.

---

# Technologies Used

* Python
* Playwright
* Google Colab
* Network Interception
* Browser Automation
* JSON data processing
* System Architecture Design

---

# Notes

* The automation experiments were conducted using **Google Colab environments**.
* Some trials are included to demonstrate **iterative experimentation and debugging**.
* Videos demonstrate the runtime behavior of the implemented solutions.

---

# Submission

As required by the assessment instructions:

* All scripts and files are uploaded to this public GitHub repository
* Videos are included for **Task 1**
* Architecture diagrams are included for **Task 4**

The repository link and video files have been submitted via email to:

```
HR@abmegypt.com
```
