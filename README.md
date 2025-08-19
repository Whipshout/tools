# Tools Collection

A collection of tools developed in **Rust** during my time at Klarna, designed to streamline workflows, automate repetitive tasks, and improve efficiency in the migration and management of connectors, secrets, and newsletters. These tools were built to address specific challenges faced during the integration of Stocard's infrastructure into Klarna's after their acquisition.

---

## Table of Contents
- [AWS TUI Tool](#aws-tui-tool)
- [Newsletters Creation Tool](#newsletters-creation-tool)
- [Connectors Migration Tool](#connectors-migration-tool)
- [Content Management Tool](#content-management-tool)
- [Grond Management Tool](#grond-management-tool)
- [GDPR Compliance Tool](#gdpr-compliance-tool)
- [AWS Lambda Update Tool](#aws-lambda-update-tool)
- [Offers Tool](#offers-tool)
- [Contact](#contact)

---

## AWS TUI Tool

**Problem**: During the migration of connectors from Stocard to Klarna, updating secrets in AWS Lambda functions was time-consuming and error-prone.

**Solution**: A Terminal User Interface (TUI) tool built in Rust using a viral TUI crate. It enables fuzzy search across all Lambda functions, allowing users to select a Lambda and update its secrets directly from the terminal.

**Demo (Click to open youtube video)**:  
[![AWS TUI Tool Demo](images/youtube/klarna-tui.png)](https://www.youtube.com/watch?v=b-66HQxRaHo)

**Key Features**:
- Fuzzy search to quickly locate Lambda functions.
- Seamless secret updates within the terminal.
- Intuitive interface for efficient secret management.

---

## Newsletters Creation Tool

**Problem**: Before implementing an AI-based automation, creating newsletters manually for Klarna's app (scraping content, products, etc.) took 15-20 minutes per newsletter. This was a significant bottleneck, especially with thousands of newsletters to process weekly.

**Solution**: A Rust tool that reduces newsletter creation time to 1-2 minutes. It generates an HTML file for manual newsletter content copying (the only manual step) and a JSON configuration file with details like title, description, and date. The tool also handles cover image uploads to Klarna's private S3 CDN, updates the configuration with the image URL, and uploads the JSON to S3.

**Screenshots**:  
![Newsletter Creation 1](images/newsletter/1.png)

![Newsletter Creation 2](images/newsletter/2.png)

![Newsletter Creation 3](images/newsletter/3.png)  

![Newsletter Creation 4](images/newsletter/4.png)  

![Newsletter Creation 5](images/newsletter/5.png) 

![Newsletter Creation 6](images/newsletter/6.png)  

![Newsletter Creation 7](images/newsletter/7.png)  

![Newsletter Creation 8](images/newsletter/8.png)

**Key Features**:
- Generates HTML and JSON configuration files.
- Uploads cover images to Klarna’s S3 CDN and updates configurations.
- Saves significant engineering time by automating repetitive tasks.

---

## Connectors Migration Tool

**Problem**: Migrating nearly 1,000 connectors from Stocard’s infrastructure to Klarna’s (post-acquisition) was a manual process that could take 1-3 hours per connector due to differences in architecture.

**Solution**: A Rust tool that automates connector migration. It offers three options: create connectors (by region and name), download Stocard’s Lambda ZIP files from AWS, generate TypeScript scaffolding (15-20 files per connector), extract Lambda contents, install dependencies, and recover secrets to a text file for easy upload to Klarna’s AWS.

**Demo (Click to open youtube video)**:
[![Connector Migration Demo 1](images/youtube/create.png)](https://www.youtube.com/watch?v=arRJON_pmgE)

**Demo (Click to open youtube video)**:
[![Connector Migration Demo 2](images/youtube/update.png)](https://www.youtube.com/watch?v=0O-O78RLQLk)

**Demo (Click to open youtube video)**:
[![Connector Migration Demo 3](images/youtube/krn.png)](https://www.youtube.com/watch?v=GBZYEEn-fX8)

**Key Features**:
- Automates creation of TypeScript scaffolding for connectors.
- Downloads and extracts Lambda ZIPs from Stocard’s AWS.
- Recovers secrets and prepares them for Klarna’s AWS.
- Note: Dependency installation cannot be parallelized due to monorepo constraints.

---

## Content Management Tool

**Problem**: Managing connector configuration files stored in S3 was slow, requiring manual navigation through AWS Console folders and JSON modifications.

**Solution**: A Rust tool that simplifies connector configuration management directly from the terminal. It detects the connector repository, offers configuration options (e.g., including files in the Docker section for testing), and allows JSON edits with automatic uploads to S3.

**Demo (Click to open youtube video)**:
[![Content Management Tool Demo](images/youtube/content.png)](https://www.youtube.com/watch?v=fhLZJGjOR2c)

**Key Features**:
- Detects connector repository and streamlines configuration.
- Edits and uploads JSON configurations to S3.
- Supports Docker integration for testing connectors.

---

## Grond Management Tool

**Problem**: Klarna’s internal CLI tool had extensive, hard-to-navigate documentation, making it difficult to find and use commands. Generating secure passwords and hashes per Klarna’s policy was also a manual process.

**Solution**: A Rust tool with an interactive menu-based interface for navigating and selecting frequently used commands. It constructs the final command, copies it to the clipboard, and automates the creation of secure passwords and hashes in a single step.

**Screenshots**:  
![Grond Management Tool 1](images/grond/1.png)  

![Grond Management Tool 2](images/grond/2.png)  

![Grond Management Tool 3](images/grond/3.png)

**Key Features**:
- Interactive menu for command navigation and selection.
- Automatically constructs and copies commands to the clipboard.
- Generates secure passwords and hashes following Klarna’s policy.

---

## GDPR Compliance Tool

**Problem**: Users could request deletion of their data from Klarna’s systems, which was managed via CSVs sent by email containing user IDs. The process used Kafka directly, but our services lacked Kafka integration, requiring a fast solution.

**Solution**: A Rust tool that selects a CSV file from a specified folder, reads its name to determine the region, constructs the KRN (Klarna Resource Name) using the user ID and region, and calls the data deletion endpoint for each ID in the CSV. It handles errors, tracks deletion counts, and provides a summary in the terminal upon completion.

**Key Features**:
- Automatically processes CSVs to extract user IDs and regions.
- Constructs KRNs and calls the deletion endpoint for each ID.
- Error handling and summary reporting in the terminal.

---

## AWS Lambda Update Tool

**Problem**: Over 600 security violations were reported due to outdated Node.js versions in the AWS Lambda functions for Klarna’s connectors. Manual updates were slow, requiring changes to each Lambda individually.

**Solution**: A Rust tool that iterates through all Lambda functions, updates the runtime to the appropriate Node.js version, and updates associated layers (e.g., Datadog) to compatible versions, ensuring continued functionality.

**Key Features**:
- Automates runtime updates for all Lambda functions.
- Updates associated layers to maintain compatibility.
- Significantly reduces manual update time.

---

## Offers Tool

**Problem**: Activating or deleting scraped offers in Stocard’s portal was a manual process requiring three clicks per offer with significant loading times, making it inefficient for brands with over 500 offers.

**Solution**: A Rust CLI tool that connects to Stocard’s bastion and sends requests to the offers service to activate or delete offers by group-id, drastically reducing processing time. Additionally, a desktop application built with Rust and Tauri was created for Stocard’s sales team, featuring persistent username storage, auto-login, and two tabs for activating or deleting offers via group-id, with a confirmation popup for safety.

**Key Features**:
- CLI tool for batch activation/deletion of offers via Stocard’s bastion.
- Tauri-based desktop app with user-friendly interface for sales team.
- Confirmation popups to prevent accidental operations.

---

## Contact

For questions, feedback, or collaboration opportunities, feel free to reach out via [GitHub Issues](https://github.com/Whipshout/tools/issues) or [whipshout@gmail.com](mailto:whipshout@gmail.com).

---
