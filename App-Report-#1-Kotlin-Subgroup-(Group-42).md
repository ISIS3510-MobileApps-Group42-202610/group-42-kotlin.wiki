# Project Overview

## Introduction

The selected application for this report is the **Nextcloud Android Client**, an open-source Android application that allows mobile devices to connect to a Nextcloud server instance.

Nextcloud is an open-source cloud platform that provides file storage, synchronization, and collaboration services. The Android client acts as a mobile interface to access and manage files stored on a remote Nextcloud server.

This documentation analyzes the mobile application according to the requirements established in App Report #1, focusing on its architecture, repository structure, and business-related insights.

---

## Objectives

*   Build a stable and efficient system supporting clothing exchange and donation workflows.
*   Guarantee readability, traceability, and maintainability across all modules.
*   Strengthen collaboration by enforcing standardized practices and clear documentation.
*   Provide reliable environments for development, testing, staging, and production deployments.

---
# App Description

## Core Functionalities
Nextcloud Android Client is an open-source mobile application that allows users to:
- Synchronize files between mobile devices and a self-hosted Nextcloud server
- Upload/download documents, images, and media
- Manage shared folders and permissions
- Automatically upload photos
- Integrate with calendar, contacts, and notes addons depending on server configuration

## Revenue Model
Nextcloud operates under:
- **Open-source licensing (AGPL/GPL)**  
- **Enterprise support subscriptions**  
- **Paid professional services and hosting packages**  
The mobile app itself is free and does not monetize through ads or in-app purchases.

## Downloads and Popularity
- Available on Google Play Store and F-Droid  
- More than **5 million installs** on Google Play  
- Community-driven with active contributors and frequent updates

## Why This App Is Interesting
- Fully open-source and transparent architecture  
- Large, mature codebase suitable for academic analysis  
- Complex Android features (permissions, media sync, background services)  
- Strong modularity: core app + test modules + scanners + providers
## Architecture

### High-Level Architecture

The Nextcloud Android Client follows a client-server architecture with clear separation of responsibilities on the client side.

The Android application is responsible for:

- User interaction (UI)
- Local persistence
- Background synchronization
- Communication with a remote Nextcloud server

The server-side logic is not implemented in this repository. Instead, the application communicates with an external **Nextcloud Server instance**.

---

### Client-Side Layers

#### UI Layer
- Activities
- Fragments
- XML layouts
- View binding

Responsible for rendering and handling user interaction.

---

#### ViewModel Layer
- Manages UI state
- Coordinates business logic
- Interacts with repositories

---

#### Repository Layer

The repository layer abstracts data sources and server communication.

##### `ClientRepository.kt`

This interface provides instances of:

- `NextcloudClient`
- `OwnCloudClient`

This confirms that:

- The application communicates with a remote Nextcloud server.
- It maintains compatibility with ownCloud servers.
- Server communication is abstracted and centralized.

`ClientRepository.kt` handles backend communication logic.

---

#### Local Persistence Layer

##### `NextcloudDatabase.kt`

This file defines the local database of the application.

Key characteristics:

- Uses **Room**, Google's recommended database abstraction layer.
- Stores file metadata and cached server data.
- Enables offline access.
- Improves UI responsiveness.

Room abstracts SQLite and provides:

- Entity definitions
- DAO interfaces
- Database configuration.

---

## Technology Stack

The Nextcloud Android Client uses the following technologies:

- Kotlin (primary language)
- Java (legacy components)
- XML (UI layouts)
- Room (local database persistence)
- WebDAV protocol (server communication)
- HTTPS secure connections
- AIDL (SSO communication)
- WorkManager (background synchronization)
- Gradle Kotlin DSL (build system)
- Fastlane (Play Store deployment)

---

## Repository Structure








### Description of Core Directories

*   **`/src/domain`:** Primary domain entities, value objects, and core business abstractions.
*   **`/src/application`:** Use case logic, application flows, and orchestration mechanisms.
*   **`/src/infrastructure`:** Database operations, adapters, external service clients, and messaging.
*   **`/src/presentation`:** Controllers, API route handlers, and public-facing endpoints.
*   **`/tests`:** Organized to validate the system at unit, integration, and end-to-end levels.

---

## Development Workflow

### Branching Strategy

A structured branching strategy is recommended:

*   **`main`:** Stable production code.
*   **`develop`:** Active feature integration.
*   **`feature/*`:** Individual features under development.
*   **`fix/*`:** Patches and corrections.
*   **`release/*`:** Pre-deployment preparation.

### Commit Conventions

Follow clearly-defined commit formatting such as **Conventional Commits**:

---

## Setup Instructions

### Prerequisites

Ensure the following tools are installed:

*   Supported runtime (Node.js, Python, or Java depending on backend)
*   Package manager (npm, yarn, pip)
*   Docker environment for containerization
*   Local or cloud-based database instance

### Installation
git clone https://github.com/your-repo/project.git
cd project

#dependencies
npm install



# Environment configuration (FALTA)



# Running the project

- Local Development : 
npm run dev



- Production build : 
npm run build
npm start



- Docker run : 
docker build -t project .
docker run -p 3000:3000 project


# Test Categories : 

- Unit Tests: Validate isolated business logic and service behavior.

- Integration Tests: Validate cooperation between modules and data layers.

- End-to-End Tests: Validate complete application workflows from input to output.


## Api Documentation: 


Provide endpoint-level details, request structures, and response models.


# Example Endpoint: 
Endpoint: POST /api/v1/donations
Description: Registers a new clothing donation entry.




# Request body:
{
"userId": "uuid",
"category": "shirts",
"condition": "good"
}


# Response: 
{
"donationId": "uuid",  
"timestamp": "2026-01-30T12:00:00Z"
}


## Deployment: 
# CI/CD
A CI/CD pipeline should:

- Execute automated tests on every commit or pull request.

- Build the application on integration branches.

- Deploy designated builds to staging or production automatically.

- Provide status feedback to contributors.

# Environments
- Development: Iterative coding and testing.

- Staging: Pre-production validation.

- Production: Live environment.


# Repository Analysis

## Technologies and Languages
The Nextcloud Android Client repository uses the following languages:
- **Kotlin** (~70%)
- **Java** (~20%)
- **XML** (~8%)
- **Miscellaneous build/config files** (~2%)
## Repository Statistics (GitHub)

- 5.1k stars
- 1.9k forks
- 187 watching
- 312 branches
- 1901 tags
- 29,780 commits
- 275 releases
- Latest release: 3.35.2



## Lines of Code (LoC)
The project contains approximately:
- **200k+ lines of Kotlin/Java**
- **20k+ XML lines**
- **5k+ Gradle scripts and configuration files**

## Structure of the Repo
The repository is divided into:
- `app/` – main Android client
- `app/src/main/` – core logic, UI, controllers
- `app/src/androidTest/` – UI and instrumentation tests
- `appscan/` – module for scanning and analyzing files
- `nextcloud-commons/` – shared libraries across modules
- `manifests/` – multiple manifests for test/debug/release

# Business Questions

## Type 2 – BQ #1
**Question:** Which files are recently modified by the user?

**Data Source:**  
- Local database cache  
- Nextcloud WebDAV file metadata  
- `lastModified` timestamps

**Displayed in the App:**  
Shown in the "Recent Files" screen, ordered chronologically.

---

## Type 2 – BQ #2
**Question:** How much storage space is currently used versus available?

**Data Source:**  
- Server storage quota API  
- User account metadata

**Displayed in the App:**  
Displayed in the account settings as a usage progress bar.

---

## Type 4 – BQ #3
**Question:** Which features increase user engagement and retention?

**Data Source:**  
- Feature usage logs  
- Sync frequency  
- Upload/download events

**Business Benefit:**  
Helps Nextcloud prioritize development efforts (e.g., auto-upload usage indicates need for better camera sync performance).



## Contribution Guides

# Code Style:

- Respect formatting and linting rules defined by the project.

- Maintain clear function boundaries and consistent abstractions.

- Utilize pure functions and dependency injection when appropriate.


# Pull Request:

- Reference related issues or tickets.

- Provide a clear summary of changes.

- Include necessary tests.

- Request review from team members before merging.




# Code important part (MANIFEST OF USAGE):
 
## Android Manifest Overview
<img width="1169" height="907" alt="image" src="https://github.com/user-attachments/assets/bd5a4a09-3efe-4de2-8b4c-5e6dfbd35ec4" />

This section documents the contents and purpose of the Android Manifest used in the testing module of the project.  
The manifest defines key permissions, test-only activities, and runtime behaviors required for UI automation, locale switching, and internal test execution.

---

## Permissions

### `android.permission.DISABLE_KEYGUARD`
Allows automated UI tests to unlock the device and wake the screen programmatically.  
This ensures test flows are not blocked by lock screens.

### `android.permission.WAKE_LOCK`
Enables the application to keep the device awake during UI test execution.  
Prevents the system from entering sleep mode, which would interrupt test automation.

### `android.permission.CHANGE_CONFIGURATION`
Allows the application to programmatically switch locale and configuration settings.  
Used for validation of multi-language features and configuration-specific behaviors.  
This permission is normally restricted; the manifest uses. 


# Screenshots

This section contains visual references that help contributors understand the internal structure of the Android module and how the manifest integrates into the project.

## 1. Project Structure Overview
<img width="611" height="970" alt="image" src="https://github.com/user-attachments/assets/ecf48d3a-1b0b-4870-bfec-f6e81996bf8f" />
**Description:**  
Shows the entire Android module folder tree, including:

- `manifests/`
- `kotlin+java/` source sets (`androidTest`, `generic`, `test`, `debug`)
- `resources/`
- `appscan/` module

This screenshot helps contributors identify the physical location of manifests, activities, and test-related files.

## 2. Manifest Location (Merged Manifest)

**Description:**  
Displays Android Studio’s *Merged Manifest* panel with the manifest selected.  
This visualization clarifies:

- Where the test manifest is located.
- How permissions merge from different modules.
- What values are overwritten or injected at build time.

## 3. Test Activities Folder
<img width="1780" height="960" alt="image" src="https://github.com/user-attachments/assets/d895557a-89ef-47ba-b3be-d7c5fa3a1902" />
**Description:**  
Displays the `com.nextcloud.test` package containing:

- `InjectionTestActivity`
- `TestActivity`

This allows contributors to visually connect manifest declarations to actual code files.

---


