# Laith ERP Architecture

## Overview

Laith ERP is an ERP system designed to manage factory operations,
including accounting, inventory, production, sales, raw materials,
workers, and financial operations.

## Main Layers

```text
Laith ERP
├── Android Apps
│   ├── General Manager
│   ├── Sales
│   ├── Raw Materials
│   ├── Production
│   └── Finance
│
├── Server
│   ├── API
│   ├── Authentication
│   ├── Controllers
│   ├── Models
│   ├── Services
│   └── Reports
│
├── Database
│   ├── Migrations
│   ├── Seeders
│   ├── Schemas
│   └── Backups
│
└── Documentation
    ├── Architecture
    ├── API
    └── Database
