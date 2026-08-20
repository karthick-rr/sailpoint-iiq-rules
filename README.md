# SailPoint IdentityIQ — Custom Rules Portfolio

A curated set of custom BeanShell rules I've written while building hands-on
IAM/IGA experience with SailPoint IdentityIQ. Each rule was developed and
tested against a real IdentityIQ 8.3p3 instance (Tomcat 9, MySQL, OpenDJ)
running locally, covering common extension points in the identity lifecycle:
account aggregation, identity creation/correlation, lifecycle events, and
provisioning.

## Tech Stack

- **SailPoint IdentityIQ** 8.3p3
- **BeanShell** (Java-based scripting used for IIQ Rules)
- **Java** 21 / Eclipse IDE
- **Apache Tomcat** 9
- **MySQL** 8.0, **OpenDJ** (LDAP)

## Rules in This Repo

| Rule | Type | What It Does |
|---|---|---|
| [BeforeProvisioningRule.bsh](rules/BeforeProvisioningRule.bsh) | BeforeProvisioning | Forces certification-driven remediation plans to Disable the account instead of whatever operation the review produced, preserving the account for audit history. |
| [BuildMapRule_FinanceApp.bsh](rules/BuildMapRule_FinanceApp.bsh) | BuildMap | Extends the DelimitedFile connector's default column mapping to auto-flag accounts as `IIQDisabled` when the source CSV marks their status as inactive. |
| [CreationRule_AuditorProvisioning.bsh](rules/CreationRule_AuditorProvisioning.bsh) | IdentityCreation | Grants a default Capability to newly-created Identities whose job title indicates an audit role, and seeds initial password/attributes. |
| [CustomizationRule_TimeTrackingAdminFlag.bsh](rules/CustomizationRule_TimeTrackingAdminFlag.bsh) | ResourceObjectCustomization | Reads a multi-valued entitlement attribute and derives a boolean `isAdmin` flag for downstream correlation/reporting. |
| [IdentityTriggerRule_ActiveEmployeeCheck.bsh](rules/IdentityTriggerRule_ActiveEmployeeCheck.bsh) | IdentityTrigger | Lifecycle Event trigger condition -- fires only for fully onboarded, currently active employees. |

## Debugging Highlights

A few real issues I ran into and root-caused while building these (the kind
of thing that doesn't show up in a tutorial):

- **Case-sensitive attribute lookups**: an application schema declared an
  attribute as `capability` (lowercase), but the rule queried it as
  `Capability`. `Attributes.get()` is case-sensitive, so the lookup silently
  returned `null` -- no exception, no log entry, just a flag that never got
  set. Root-caused by diffing the rule against the raw schema XML.
- **Wrong-package imports**: `sailpoint.fam.model.Application` (a different
  SailPoint product's class) vs. the correct `sailpoint.object.Application`
  -- visually identical names, completely different classes, silent runtime
  failure with a misleading error.
- **Missing nested-class imports**: BeanShell requires an explicit import
  for inner classes like `ProvisioningPlan.AccountRequest` even when the
  outer class is already imported, otherwise it throws
  `Class: AccountRequest not found in namespace`.
- **Null-unsafe lookups**: `context.getObjectByName(Capability.class, "")`
  with an empty/incorrect name returns `null` rather than throwing --
  always null-check before using the result.

## About Me

Building toward an IAM/IGA career — currently deep in SailPoint IdentityIQ
rule development, provisioning, aggregation, and workflow configuration.

---
*Rules in this repo are adapted from a personal training environment and
contain no real company or production data.*
