
---
title: "Autopilot Starter Guide"
date: 2025-09-28
draft: false
summary: "Zero-to-first-run: create a Windows Autopilot profile with ESP and policy checklist."
tags: ["Intune","Autopilot"]
categories: ["Intune"]
---

## Prerequisites
- Windows 10/11 device
- Intune admin role
- Test Azure AD group

## Steps
1. Create a dynamic group for test devices.
2. Build an Autopilot deployment profile (User-Driven, Azure AD join).
3. Configure ESP with blocking apps like Company Portal, OneDrive.
4. Assign compliance + config profiles.
5. Enroll a test device and validate.
