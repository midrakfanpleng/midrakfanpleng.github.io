# 🔐 Integrity in Information Security

### Understanding Data Accuracy, Consistency & Protection

> **"Integrity ensures that information remains accurate, complete, and protected from unauthorized modification."**

Integrity is one of the three fundamental principles of Information Security. It focuses on maintaining the accuracy, completeness, consistency, and trustworthiness of information and systems.

---

## 📑 Table of Contents

1. [Introduction](#introduction)
2. [Definition of Integrity](#definition)
3. [Integrity in the CIA Triad](#cia-triad)
4. [Types of Integrity](#types)
5. [Common Threats to Integrity](#threats)
6. [How to Protect Data Integrity](#protection)
7. [Real-World Applications](#applications)
8. [Conclusion](#conclusion)

---

<a id="introduction"></a>

## 01. Introduction

Integrity is a fundamental principle of Information Security that ensures information remains accurate, complete, and reliable.

It protects data from unauthorized modification, deletion, or destruction, whether caused intentionally or accidentally.

Integrity plays an essential role in maintaining trust in information systems, databases, applications, and digital communication.

**In simple terms:**

Integrity means ensuring that information remains correct and unchanged unless modifications are properly authorized.

---

<a id="definition"></a>

## 02. Definition of Integrity

**Integrity** refers to the protection of information against improper modification or destruction while ensuring its accuracy, consistency, completeness, and authenticity.

It ensures that data is only modified by authorized individuals or processes and that any changes are properly controlled.

### Key Characteristics

- **Accuracy:** Information must be correct and free from errors.
- **Completeness:** Information must not be missing or improperly deleted.
- **Consistency:** Information must remain logically consistent across systems.
- **Authenticity:** Information must be genuine and verifiable.
- **Authorization:** Only permitted users or processes should modify information.

### Examples

- Bank account balances must not be changed without authorization.
- Student grades must not be modified by unauthorized users.
- Database records must not be deleted or altered without permission.
- Files must remain unchanged during storage and transmission.

---

<a id="cia-triad"></a>

## 03. Integrity in the CIA Triad

The CIA Triad is a fundamental model in Information Security consisting of three core principles.

| Principle | Definition | Main Purpose |
|---|---|---|
| Confidentiality | Protecting information from unauthorized access | Keeping information private |
| Integrity | Protecting information from unauthorized modification | Maintaining data accuracy |
| Availability | Ensuring information is accessible when needed | Keeping systems accessible |

### The Three Principles

**1. Confidentiality**

Ensures that sensitive information is only accessible to authorized individuals.

**2. Integrity**

Ensures that information remains accurate, complete, and protected from unauthorized modification.

**3. Availability**

Ensures that information and systems are accessible whenever authorized users need them.

Integrity ensures that information remains trustworthy throughout its lifecycle.

---

<a id="types"></a>

## 04. Types of Integrity

Integrity in Information Security can be divided into two important areas.

### 4.1 Data Integrity

Data Integrity refers to maintaining the accuracy, consistency, and completeness of data throughout its lifecycle.

It ensures that information is not modified, corrupted, or deleted without proper authorization.

**Example:**

A bank account contains $10,000. If an attacker changes the balance to $100,000 without authorization, Data Integrity has been compromised.

### 4.2 System Integrity

System Integrity refers to maintaining the correctness and reliability of a system, ensuring that it operates according to its intended design without unauthorized modification or interference.

**Example:**

An attacker modifies system files or software code to change how a program operates without the developer's authorization.

---

<a id="threats"></a>

## 05. Common Threats to Integrity

Several security threats can compromise the integrity of information and systems.

| Threat | Description |
|---|---|
| Unauthorized Modification | Changing information without permission |
| Data Deletion | Deleting information without authorization |
| Malware | Malicious software that can modify or destroy data |
| Ransomware | Malware that encrypts data and demands payment |
| Human Error | Accidental modification or deletion caused by users |
| SQL Injection | An attack that may allow unauthorized modification or deletion of database records |

### Real-World Scenario

An attacker gains unauthorized access to a university database and changes student grades.

This situation compromises Data Integrity because the information no longer reflects the original authorized records.

---

<a id="protection"></a>

## 06. How to Protect Data Integrity

Organizations use various security mechanisms to protect and verify data integrity.

| Security Mechanism | Function |
|---|---|
| Hashing (SHA-256) | Detecting whether data has been modified |
| Digital Signatures | Verifying data authenticity and integrity |
| Access Control | Restricting who can access or modify information |
| Database Constraints | Preventing invalid or inconsistent data |
| Audit Logs | Recording changes and activities within a system |
| Backup & Recovery | Restoring data after damage or loss |

### 6.1 Hashing

Hashing is a security technique that converts data into a fixed-length value called a hash.

When the original data changes, its resulting hash will generally change as well. This allows systems to detect whether information
