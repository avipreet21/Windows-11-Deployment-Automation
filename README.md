# Windows 11 Deployment Automation

An unattended Windows 11 installation solution designed to automate
operating system deployment, reduce repetitive manual tasks, and
standardize workstation provisioning.

## Project Overview

This project originated from a real-world IT support challenge involving
the deployment of Windows 11 across 50+ computers within a limited
timeframe.

Instead of manually installing and configuring Windows on individual
computers, I developed an XML-based unattended installation configuration
with AI assistance to streamline the deployment process.

## Key Features

- Automated Windows 11 installation
- Automatic GPT disk partitioning and formatting
- Automated operating system configuration
- Interactive account provisioning for improved security
- Automatic computer naming
- Automated regional and language settings
- Optional hardware compatibility configurations
- Reduced manual technician intervention

## Technologies Used

- Windows 11
- XML
- Windows Unattended Setup
- Windows Preinstallation Environment (WinPE)
- UEFI, GPT and NTFS

## Deployment Workflow

```mermaid
flowchart TD
    A[Prepare Windows Installation Media] --> B[Add Autounattend.xml]
    B --> C[Boot from USB]
    C --> D[Automated Disk Partitioning]
    D --> E[Windows 11 Installation]
    E --> F[Interactive Account Setup]
    F --> G[Account Provisioning]
    G --> H[Deployment Verification]
```

## Installation

1. Download the official Windows 11 installation media.
2. Create a bootable USB drive.
3. Review and customize the `Autounattend.xml` file.
4. Place the XML file in the root directory of the USB drive.
5. Test the configuration in a disposable virtual machine.
6. Boot an authorized target computer from the USB drive.
7. Verify the installation and system configuration.

## When to Use This Solution

This solution is particularly useful for:

- Environments without centralized endpoint management.
- Bare-metal operating system deployment.
- Workstations requiring clean Windows installations.
- Reinstalling corrupted operating systems.
- Standardizing configurations across multiple computers.

Unlike centrally managed in-place upgrades, this approach focuses
on clean installations and initial workstation provisioning.

## Security Considerations

> [!WARNING]
> This configuration performs a clean installation and can erase
> all existing data on the target disk. Verify the target disk
> and back up important files before deployment.

- Never store production passwords or product keys in public repositories.
- Test all configurations before deploying to physical computers.
- Use supported Windows 11 hardware whenever possible.
- Review administrator account and automatic logon settings.

## Project Objectives

- Reduce repetitive manual installation tasks.
- Improve deployment consistency.
- Streamline workstation provisioning.
- Demonstrate practical IT infrastructure automation.

## AI-Assisted Development

AI was used as a development assistant to generate and refine XML
configurations. The project emphasizes defining technical requirements,
reviewing generated configurations, and validating their behavior
before deployment.

## Author

**Avipreet Singh**

Computer Science Student | Simon Fraser University

IT Support | Infrastructure Automation | System Deployment

[GitHub Profile](https://github.com/avipreet21)
