# MSNS-LMS — Enterprise School ERP & Learning Management System

[![CI](https://github.com/MSNS-DEV/msns-build/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/MSNS-DEV/msns-build/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/MSNS-DEV/msns-build?include_prereleases&style=flat-square)](https://github.com/MSNS-DEV/msns-build/releases) [![Discussions](https://img.shields.io/github/discussions/MSNS-DEV/msns-build?style=flat-square)](https://github.com/MSNS-DEV/msns-build/discussions)
[![Live Portal](https://img.shields.io/badge/Live-lms.msns.edu.pk-10b981?style=flat-square)](https://lms.msns.edu.pk/sign-in)

Organization repository for **MSNS-LMS** ([https://lms.msns.edu.pk](https://lms.msns.edu.pk/sign-in)) — the production school ERP, academic LMS, monthly QR fee challan engine, and Capacitor 8 Android mobile platform for **M. S. Naz High School**.

## 📸 Screenshot

![MSNS-LMS Portal](docs/screenshots/lms-signin.png)

## ✨ Core Features

- **Role-Based Portals**: Admin, Teacher, Clerk, and Student workspaces.
- **Academic & Financial Workflows**: Sessions, classes, subject allotments, assignments, grading, monthly fee challan generation (`pdf-lib` + QR codes), concessions, and payroll.
- **Native Android Companion**: Capacitor 8 bridge (`capacitor.config.ts`, `android/`) with offline SQLite cache and MLKit barcode scanning.

## 🚀 Getting Started

```bash
git clone https://github.com/MSNS-DEV/msns-build.git
cd msns-build
npm ci
cp .env.example .env
npx prisma generate
npm run dev
```
