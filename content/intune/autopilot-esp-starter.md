
---
title: "Autopilot + ESP — Clean Starter Setup"
date: 2025-09-28
draft: false
summary: "Zero-to-first-run: create a Windows Autopilot profile with ESP, policy order, and validation steps."
tags: ["Intune","Autopilot","ESP"]
categories: ["Intune"]
---

## Prerequisites
- Windows 10/11 device
- Intune admin role
- Test Azure AD group

## Steps
1. Create a dynamic group for POC devices.
2. Build Autopilot deployment profile (User‑Driven, Azure AD join).
3. Configure ESP with blocking apps: Company Portal, OneDrive.
4. Assign compliance + config profiles.
5. Enroll a test device and validate.

## Validation
- Check `MDM Diagnostics` and `Enrollment Status` screens.
- Confirm policy arrival order and completion.

> Replace this outline with your full SOP when ready.
