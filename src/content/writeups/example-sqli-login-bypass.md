---
title: "Example Lab: SQL Injection Login Bypass"
summary: "Found and exploited a SQL injection flaw to bypass authentication."
date: 2026-12-02
platform: "TryHackMe"
difficulty: "Easy"
tags: ["SQLi", "Web"]
draft: false
---

## Recon

```bash
nmap -sC -sV 10.10.10.10
```

## Exploitation

The login form concatenates input into the query, so `' OR 1=1-- -` bypasses authentication.

## Remediation

Use parameterized queries.
