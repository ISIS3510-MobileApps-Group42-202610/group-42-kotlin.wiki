
# Project Overview

## Abstract

This report presents a structured architectural analysis of the **NextCloud Android Client**, this is an open-source Android application designed to interface that allows mobile devices to connect to a NextCloud Server Instance. The study evaluates the client-side architecture, the persistence mechanism and background processing models.

The objetive is to evaluate how architectural decisions support scalability, maintainability, modularity, and long-term sustainability in an open-source ecosystem.

## Introduction

The Nextcloud client for Android lets you securely access, sync, and share files, photos, and documents from your self-hosted server, offering an open-source alternative to platforms like Google Drive or Dropbox. Available on Google Play and F-Droid.

NextCloud operates under an open-source licensing model, prioritizing transparency, data ownership and extensibility. From this research, this application is interesting because is fully open-source, supports a lot of installations and demosnstrates mature Android architectural practices that we could use in the development of the application.

---
## Objectives

The objectives of this architectural analysis are:

- Identify and describe the architectural layers implemented in the Nextcloud Android Client.
- Analyze how the client communicates with remote Nextcloud server instances.
- Examine the local persistence strategy used for offline capabilities.
- Evaluate how architectural decisions support scalability, maintainability, and modularity.
- Understand how background processing and synchronization are handled on Android.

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

## Architectural Patterns and Design Principles

Nextcloud's Android client follows a layered architectural model influenced by **MVVM (Model-View-ViewModel)** and **Clean Architecture**.

### MVVM Characteristics

- The Activity and the Fragment are responsible for rendering the user interface and managing user interactions, respectively.

- The View Model manages the user interface state and lifecycle-oriented logic.

- The repository abstracts the network and data source.

This separation:

- Reduces the connection between the user interface and business logic.

- Improves the testability of unit tests.

- Facilitates long-term maintenance.

### Clean Architecture Metrics

While this repository is not strictly implemented according to the Clean Architecture project, it incorporates the following:

- Clear separation between the presentation layer and the data layer.

- Encapsulates network logic within the client abstraction layer.

- Achieves persistence isolation through Rooms.

This layered approach facilitates scalable and controlled codebase development.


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

The Nextcloud Android repository is organized into multiple modules and source sets that support different build variants and distribution targets.

### Root-Level Directories

- `app/` – Main Android application module.
- `appscan/` – Separate module responsible for file scanning functionality.
- `doc/` – Documentation resources.
- `drawable_resources/` – Shared icon and drawable assets.
- `fastlane/` – Play Store and deployment automation scripts.
- `gradle/` – Gradle wrapper and build configuration.
- `scripts/` – Auxiliary automation scripts.
- `user_manual/` – End-user documentation.
- `LICENSES/` – License declarations and compliance information.

---

### Application Module Structure (`app/`)

Inside the `app` module:

- `src/main/` – Production source code and resources.
- `src/androidTest/` – Instrumentation tests.
- `src/test/` – Unit tests.
- `src/debug/` – Debug-specific configurations.
- `src/release/` – Release-specific configurations.
- `src/gplay/` – Google Play specific configuration.
- `src/huawei/` – Huawei store specific configuration.
- `src/qa/` – Quality assurance builds.
- `src/versionDev/` – Development version configurations.
- `schemas/` – Database schema definitions (Room).

This structure demonstrates:

- Multi-variant build support.
- Separation between test and production code.
- Environment-specific configurations.
- Store-specific distribution strategies.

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


---

## Scalability and Performance Considerations

### Offline-First Strategy

By caching metadata using Room:

- The app reduces dependency on network availability.
- Improves perceived responsiveness.
- Enables file browsing in offline mode.

### Background Synchronization

Using WorkManager ensures:

- Scheduled synchronization.
- Automatic retries.
- Battery-aware execution.

This improves reliability under unstable network conditions.

### Distributed Scalability

Because each mobile client connects to independent server instances:

- Scalability is horizontally distributed.
- Enterprise clients can scale backend infrastructure independently.
- The mobile client does not become a central bottleneck.

---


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

## 4. Application Usage

<p align="center">
  <img width="285" height="447" alt="Register screen" src="https://github.com/user-attachments/assets/4fe33889-91b9-4cb1-844e-85925981169a" />
  <img width="287" height="447" alt="Login screen" src="https://github.com/user-attachments/assets/cb47aa0d-af5b-468b-8497-1060aa11a502" />
</p>

In these images we can see the registration and login screens of the application. These pages are essential because they provide users with secure access to the platform and the services it offers.

In the first image (left), the registration page allows users to create an account by entering their email address and accepting the terms and conditions of the Nextcloud app. This step ensures proper authentication and account setup.

In the second image (right), the login screen requires users to enter an HTTPS server address. This address corresponds to the specific Nextcloud server where the user's data is hosted. This reflects Nextcloud's decentralized architecture, as users connect to their own server instance rather than a centralized system.

<p align="center">
  <img width="286" height="185" alt="image" src="https://github.com/user-attachments/assets/08202401-fa87-419e-a46c-2c527f6a2893" />
</p>

The image shows a system permissions screen on an Android device related to file access; This setting gives NextCloud permission to read, modify, and delete files across your device, including files stored on shared storage.

<p align="center">
  <img width="270" height="556" alt="image" src="https://github.com/user-attachments/assets/a9612eee-2e46-4fe0-bd7d-c6fb7583028f" />
</p>

The image shows the main interface of the cloud storage application "The Good Cloud". At the top there is a search bar and in the middle there is a welcome message informing users that they can enjoy a 180-day free trial. Users are informed that after the trial period ends, they will need to upgrade to a subscription to continue using the service. Otherwise, the account will be closed and the data will be permanently deleted. This message reflects the platform's freemium business model.

At the bottom of the screen there is a navigation bar for quick access to various sections: "All files", "Favorites" and "Multimedia". There is also a "+" button to upload or create new files or folders.

<p align="center">
  <img width="267" height="546" alt="image" src="https://github.com/user-attachments/assets/30b36e28-77b2-455a-b1d5-32426926d24b" />
</p>

The image illustrates the side menu of the TheGood.Cloud mobile application. This menu facilitates access to the main sections of the platform in a structured way.

At the top, the app's logo and name are displayed, along with quick access icons that lead to additional features like Talk, Notations, and more. These shortcuts suggest that collaboration and productivity tools should be part of the cloud platform. The menu has multiple navigation options: All Files, Personal File Favorites, Shared Activity, Media, Uploads, and Offline Availability. This designates a well-defined information architecture that classifies files by ownership, shared status, and usage.

At the bottom, you can access additional sections related to the system, such as "Privacy Policy", "Service Status" and "Support and FAQs". A storage usage indicator is also present, which provides information about account limitations. This element increases the freemium nature of the platform by displaying the storage capacity directly in the interface.

---


