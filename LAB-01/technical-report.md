# Technical Report — LAB-01

## 1. Introduction

This case documents the inspection, maintenance and migration of a personal computing environment from a desktop workstation to a new laptop.

The procedure covered general hardware inspection, storage device assessment, personal data backup, preparation of the source workstation for transfer, and configuration of the destination environment.

Since the activities were performed before a formal documentation process was established, this report represents a retrospective reconstruction of the work carried out.

The distinction between remembered procedures, observed results and independently verifiable evidence is maintained throughout the report.

## 2. Objectives

### General Objective

Document the maintenance and migration of a personal computing environment, covering data preservation, source workstation preparation and destination system configuration.

### Specific Objectives

- Inspect the overall condition of the source hardware.
- Assess the condition of the storage devices.
- Perform an organized backup of personal data.
- Prepare the source workstation for transfer.
- Configure the new working environment.
- Verify the availability of essential files and development tools.

## 3. Hardware and Software Inventory

The equipment and software involved in this procedure are detailed in `inventario.md`.

Two main environments were involved:

- **Source workstation:** Desktop computer based on an AMD Ryzen platform.
- **Destination workstation:** ASUS TUF FA607NUQ-WS73 laptop.

## 4. Initial Assessment

The procedure began with a desktop workstation previously used as the primary working environment.

The system included two storage devices: a 480 GB NVMe SSD and a 1 TB HDD.

Before migration, general physical cleaning and hardware inspection were performed.

Diagnostic checks were also conducted using tools such as CrystalDiskInfo and a web-based utility intended to observe display behavior and refresh rate.

A complete record of the diagnostic values obtained during these checks is not available.

![Display refresh rate test](evidence/01-display-health.jpeg)
![Display refresh rate test](evidence/02-physical-workstation.jpeg)
![Display refresh rate test](evidence/03-storage-health-assessment.jpeg)
![Display refresh rate test](evidence/04-system-info.jpeg)

## 5. Data Backup and Organization

A manual backup of the information stored on the HDD was performed using an external storage device.

To facilitate data retrieval, the files were organized into separate categories within a main directory named `BACKUP`.

The purpose was to preserve the personal information required before preparing the source workstation for transfer.

No cryptographic manifest or automated file integrity verification record was generated.

## 6. Source Workstation Preparation

After completing the backup, the desktop workstation was prepared for sale.

Both storage devices were subjected to a full formatting procedure using the options available in Windows.

The purpose was to remove the previous user's data and prepare the equipment for a new configuration.

**Security consideration:** The formatting procedure should not be interpreted as certified data sanitization. No independent verification was performed to guarantee that previously stored information could not be recovered.

## 7. Destination Environment Configuration

The migration continued on an ASUS TUF FA607NUQ-WS73 laptop.

The Windows environment was prepared, and the tools required for software development and technical work were installed.

The configured tools included:

- Visual Studio Code.
- Java SDK.
- Python.

The corresponding environment configurations were performed to make the required development tools and runtimes available.

## 8. Validation

The procedure was evaluated through two main activities.

### Data Availability

The backed-up files were inspected to verify their availability and organization in the destination environment.

### Working Environment Validation

The new laptop was used during its first week of operation to confirm that the installed development tools and configured environments allowed regular activities to resume.

No formal testing protocol or quantitative performance measurements were recorded before or after the migration.

## 9. Results

The procedure achieved the following outcomes:

- Preserved an organized copy of the backed-up personal information.
- Prepared the source workstation's storage devices for transfer.
- Established a functional new computing environment.
- Restored the essential tools required for software development.
- Confirmed general usability through regular operation of the destination system.

## 10. Limitations

Due to the retrospective nature of this case, several documentation limitations remain:

- Original records of all diagnostic checks were not preserved.
- No screenshots of the initial CrystalDiskInfo results are available.
- The web-based refresh rate measurement tool has not yet been identified.
- No cryptographic hashes were generated for the backed-up files.
- No formal backup integrity test was documented.
- No evidence of secure storage sanitization is available.
- No quantitative performance measurements were recorded before and after migration.

These limitations are part of the documented scope and will not be supplemented with unverifiable information.

## 11. Conclusion

The procedure enabled a functional transition between two computing environments while preserving the required information and restoring the essential working tools on the destination device.

From a technical perspective, the case involved practical applications of preventive maintenance, basic hardware diagnostics, storage management, data backup, workstation preparation and development environment configuration.

It also highlighted opportunities for improvement in future interventions, particularly regarding technical documentation, backup integrity verification and secure storage sanitization.

This case represents a first retrospectively documented practical experience and provides a reference for establishing more rigorous procedures in future technical service activities.