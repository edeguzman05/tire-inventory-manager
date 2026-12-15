
# Tire Inventory Management System

A standalone desktop inventory management application developed for
Garcia Wheels & Tires to simplify tire inventory management, sales
tracking, and store-specific inventory operations.

The application provides a local inventory management solution without
requiring an internet connection or a centralized database server.

## Project Overview

The Tire Inventory Management System was developed to address the
inventory management needs of a real-world tire business.

The application allows store employees to manage new and used tires,
search inventory by tire size, track sales, and maintain independent
inventory databases across multiple store locations.

The system is designed with usability, data persistence, input
validation, and maintainability in mind.

## Features

### Inventory Management

- New and used tire inventory management
- Barcode support
- Tire-size search
- Tire-size normalization
- Inventory quantity management
- Duplicate barcode prevention
- Input validation and error handling

### Sales and Store Management

- Sales tracking
- Store-specific inventory
- Independent databases for each store computer
- Persistent local storage
- Offline functionality

### Data Management

- SQLite database storage
- Timestamped database backups
- Persistent store configuration
- Application updates without normally replacing existing inventory data

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Python | Application development and business logic |
| SQLite | Local database and persistent storage |
| JSON | Store configuration and application settings |
| unittest | Automated unit testing |
| Git | Version control |
| GitHub | Source code hosting |
| Windows Installer | Application distribution |

## Software Engineering Highlights

- Separation of application functionality and persistent data storage.
- Input validation to prevent invalid inventory entries.
- Tire-size normalization to support different input formats.
- Duplicate barcode prevention to maintain inventory consistency.
- Inventory transaction logic to manage stock quantities.
- Automated unit testing to verify application behavior.
- Independent database architecture for multiple store locations.
- Backup functionality to reduce the risk of inventory data loss.

## Getting Started

### Run From Source

Python is required when running the application directly from its
source code.

Clone the repository:

```bash
git clone https://github.com/edeguzman05/tire-inventory-manager.git
```

Navigate to the project directory:

```bash
cd tire-inventory-manager
```

Launch the application:

```bash
python gui.py
```

## Automated Testing

The project includes 35 automated unit tests covering inventory
operations, input validation, and error handling.

Run the test suite from the project directory:

```bash
python -m unittest unitTests.testInventory
```

The test suite covers functionality including:

- Inventory creation
- Inventory quantity validation
- Barcode validation
- Duplicate barcode prevention
- Tire-size validation
- Tire-size normalization
- Inventory transaction operations
- Insufficient inventory handling

## Installation

### Windows Installation

1. Download `TireInventorySetup.exe`.
2. Double-click the installer.
3. Follow the installation prompts.
4. A **Tire Inventory** shortcut will be created on the desktop.
5. Launch Tire Inventory.
6. On first launch, enter the name of the store or location.
7. Begin adding inventory.

Python is not required to run the installed application.

### First-Time Setup

Each computer maintains its own independent inventory.

The application stores its data locally in:

```text
%LOCALAPPDATA%\TireInventory
```

This directory contains:

| File | Description |
| --- | --- |
| `inventory.db` | Inventory and sales database |
| `settings.json` | Store and location configuration |

**Important:** Do not manually delete these files once the store
begins using the application with real inventory.

## Multiple Store Locations

Install the same `TireInventorySetup.exe` on each store computer.

Each computer automatically creates its own independent database.
Inventory entered at one store will not affect the inventory at
another store.

### Deployment Architecture

```mermaid
flowchart TD
    A[Windows Installer] --> B[Store A Application]
    A --> C[Store B Application]
    A --> D[Store C Application]

    B --> E[(Local Database A)]
    C --> F[(Local Database B)]
    D --> G[(Local Database C)]

    E --> H[Store A Backup]
    F --> I[Store B Backup]
    G --> J[Store C Backup]
```

This architecture allows each store to operate independently without
requiring a centralized database or continuous internet connection.

## Database Backups

To create an inventory backup:

1. Open Tire Inventory.
2. Click **Backup Inventory**.
3. Select a backup location.
4. The application creates a timestamped SQLite database backup.

Example backup filename:

```text
Garcia_Wheels_Tires_inventory_backup_2026-10-05_18-30-00.db
```

Backups should preferably be stored somewhere other than the shop
computer, such as:

- USB flash drive
- External storage drive
- Secure cloud-backed folder

Regular backups are recommended to protect against hardware failure,
accidental deletion, and other forms of data loss.

## Updating the Application

Installing a newer version of Tire Inventory does not normally
replace the existing inventory database because application data is
stored separately under:

```text
%LOCALAPPDATA%\TireInventory
```

Before installing an update:

1. Create a database backup.
2. Close the running application.
3. Run the updated installer.
4. Launch the application and verify that existing inventory is intact.

## Windows Security Warning

Because the application is independently distributed and is not
currently digitally signed, Windows SmartScreen may display a warning.

Only install copies obtained directly from the project's trusted
distribution source.

## Current Limitations

- Inventory is maintained independently on each computer.
- Inventory is not synchronized between store locations.
- The application is currently distributed for Windows.
- The Windows installer is not currently digitally signed.

## Developer

**Emmanuel De Guzman**

- [GitHub](https://github.com/edeguzman05)
- [LinkedIn](https://www.linkedin.com/in/edeguzman05/)

Developed for Garcia Wheels & Tires.
