# Facility-Specific Test Menu Configuration

## Introduction

Before release 1.0.1, laboratory administrators lacked granular control over their facility's test catalog. Clinicians saw the organization's entire master test list regardless of which tests their lab actually performed, leading to invalid orders for tests not available at their location. Version 1.0.1 introduces facility-specific test menu customization, allowing laboratory administrators to configure and maintain their own active test catalog aligned with their facility's capabilities and resources. [SCRUM-3]

This release delivers a complete test menu management system enabling administrators to activate or deactivate tests, define specimen requirements, configure turnaround times and pricing, create test panels, and schedule test availability. Laboratory administrators can now ensure clinicians order only from tests their facility performs, reducing ordering errors and administrative overhead while maintaining consistency with the organization's master catalog. [SCRUM-3]

## What's New

Version 1.0.1 introduces a dedicated Test Menu Configuration interface accessible from the administrator dashboard, enabling granular control over laboratory test catalogs. [SCRUM-3] The interface supports test activation and deactivation, custom test configuration (display name, specimen type, turnaround time, reference ranges, and pricing), and creation of custom test panels or bundles. [SCRUM-3]

- **Test activation and deactivation** — Administrators select from the master catalog to activate or deactivate tests for their facility
- **Customizable test properties** — Display name, specimen type, turnaround time, reference ranges, cost, and special handling instructions
- **Test panels and bundles** — Group related tests together with optional discounted pricing for bulk ordering
- **Specimen type management** — Define specimen types used by the lab and link tests to appropriate types
- **Availability scheduling** — Set which tests are available on specific days and times, with cutoff times for result delivery
- **Bulk operations** — Import test menu from CSV, export current configuration, and clone menus from other facilities

Additional capabilities include marking tests as stat-capable, bulk activation or deactivation of multiple tests, and automatic prevention of incompatible test-specimen combinations. [SCRUM-3] All menu changes are automatically logged with audit history showing who made changes, when, and what was modified. [SCRUM-3]

## Impacts & Benefits

The Test Menu Configuration system is available to laboratory administrators and implementation teams managing multi-facility deployments. This release reduces errors in test ordering while enabling flexible, facility-specific test catalog management.

- **Accurate test catalogs** — Administrators control which tests appear in the ordering interface, ensuring clinicians only see tests their facility performs
- **Flexible test customization** — Each facility can customize test properties independently, supporting variations in specimen requirements, turnaround times, and pricing
- **Operational efficiency through bundling** — Test panels enable faster clinician ordering workflows and support facility-specific pricing strategies
- **Scheduled availability management** — Administrators can temporarily restrict test availability without deletion, supporting temporary capacity constraints or maintenance windows
- **Governance and compliance** — Complete audit trail of all menu changes provides traceability for facility oversight and regulatory compliance

For detailed configuration steps, prerequisites, and field-level reference, see the Test Menu Configuration guide and related task topics in your documentation.
