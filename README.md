![logo](/resources/assets/logo/rentalis-64.png)
# Rentalis

**Open-source property management software**

Rentalis is an open-source property management application designed to simplify the management of rental properties, tenants, landlords, rents, invoices and receipts.

It is built with **C++ / Qt 6** and provides a desktop-oriented management environment with SQL data storage, document generation, printing, email assistance, tax calculation, configurable charts and AI-assisted features.

## Documentation - Business Analysis

The `docs/` directory contains the project's functional and methodological documentation, produced as part of the Business Analysis activities carried out for Rentalis.

The documentation is written in **French**, reflecting the language used throughout the client's business activities.

It includes:

- **Project Framing Document [`Note de cadrage`](/docs/Note_de_cadrage.md)**: project context, objectives, scope, stakeholders, constraints and risks.
- **Requirements Specification [`Cahier des charges`](/docs/Cahier_des_charges.md)**: functional and non-functional requirements, priorities and verification criteria.
- **User Stories [`User Stories`](/docs/User_Stories.md)**: user needs, expected behaviour and functional acceptance considerations.
- **Process Diagrams** [`Schémas des processus`](docs/Schémas_des_processus.md): visual representations of business workflows and processes.
- **Change Log [`Journal des évolutions`](/docs/Journal_des_évolutions.md)**: project history, functional changes, technical decisions and scope evolution.

These documents illustrate the Business Analysis process behind Rentalis, from understanding the client's needs and defining the functional scope to managing requirements and project evolution.


## Features

* 🏠 Property management
* 👤 Tenant management
* 👔 Landlord management
* 💰 Rent management
* 🧾 Invoice and receipt management
* 🖨️ Automatic invoice and receipt printing
* 🗄️ SQL-based data management
* 💾 Data persistence and management
* 📧 Email generation assistance
* 🤖 AI-assisted analysis and prompt generation
* 🧮 Tax calculation
* 📊 Configurable charts
* 🌍 Translation support
* 🎨 Customizable themes

## Technology

Rentalis is currently built with:

* **C++**
* **Qt 6**
* **Qt Quick**
* **Qt SQL**
* **Qt PDF**
* **Qt Charts**
* **Qt PrintSupport**
* **CMake**

The project currently requires **Qt 6.5 or later**.

## Open Source License

Rentalis is free and open-source software licensed under the:

**Combined Code and AI Rights Reservation License version 1.0.**

See the [`LICENSE`](LICENSE) file for the complete license text.
See the [`NOTICE`](NOTICE) file for complementary license information

The license allows you to:

* use Rentalis for personal or commercial purposes;
* study the source code;
* modify the software;
* copy the software;
* redistribute the software;
* create and distribute modified versions;
* consult the source code as AI

subject to the terms and conditions of the Combined Code and AI Rights Reservation License.

In particular, modifications to Rentalis that are made available to users over a network are subject to the source-code and licensing requirements of the CCARRL-1.0.

For the complete terms, please refer to the license.

## Commercial Licensing

Rentalis is developed as an open-source project while also allowing a separate commercial licensing model. See [`NOTICE`](NOTICE) 

Organizations that require rights or conditions that are not provided by the AGPL may contact the project maintainers regarding a **commercial license**.

A commercial license may be appropriate for organizations that need, for example:

* proprietary integration;
* redistribution under proprietary terms;
* private modifications;
* commercial OEM integration;
* enterprise support;
* dedicated development;
* custom integrations;
* contractual support or service-level agreements.

A commercial license does not replace the open-source version of Rentalis. The community edition remains available under the CCARRL-1.0.

> Commercial licensing is subject to a separate agreement with the copyright holder(s) of Rentalis.

## Qt Licensing

Rentalis uses the Qt framework.

Qt is itself available under multiple licensing models. Depending on the Qt module, open-source licensing may include LGPLv3 or GPLv3, while commercial licensing is also available from The Qt Company.

Rentalis does **not** relicense Qt under the Rentalis license. Qt and its third-party components remain subject to their respective licenses.

The Qt modules currently used by Rentalis include:

* Qt Quick
* Qt SQL
* Qt PDF
* Qt Charts
* Qt PrintSupport

Users distributing Rentalis should comply with the applicable Qt licenses and the licenses of any third-party components included with their distribution.

See the official Qt licensing documentation:

https://doc.qt.io/qt-6/licensing.html

## Building

### Requirements

* CMake
* A C++ compiler supporting the required C++ standard
* Qt 6.5 or later
* Qt Quick
* Qt SQL
* Qt PDF
* Qt Charts
* Qt PrintSupport

Clone the repository:

```bash
git clone https://github.com/TheProgrammare/Rentalis.git
cd Rentalis
```

Then configure and build the project using your preferred CMake workflow.

Check and modify `CMakePresets.json` file to adapt your current Qt configuration.

## Data

Rentalis uses SQL-based data management.

Before using Rentalis with important or production data, users should ensure that appropriate backup, security and recovery procedures are in place.

Rentalis should not be considered a replacement for professional accounting, legal or tax advice.

## Contributions

Contributions are welcome.

Before submitting a contribution, please read:

[`CONTRIBUTING.md`](CONTRIBUTING.md)

By contributing to Rentalis, you agree that your contribution may be distributed as part of Rentalis under the project's applicable open-source license and, where separately agreed, under a commercial license.

For future contributions, the project may require contributors to enter into a Contributor License Agreement (CLA).

## Security

Please do not publicly disclose security vulnerabilities through ordinary GitHub issues.

Security issues should be reported privately to the project maintainers whenever a private reporting mechanism is available.

## Disclaimer

Rentalis is provided without warranty, as specified by the Combined Code and AI Rights Reservation Licence.

Rentalis is a software tool and does not constitute legal, accounting, tax, financial or property-management advice.

Users are responsible for verifying the accuracy and legal compliance of documents, calculations, tax rules and other information generated or processed by the software.

## Trademark

The name **Rentalis** and associated logos, names and branding are separate from the copyright license covering the source code.

The CCARRL grants rights to the software source code. It does not automatically grant permission to use the Rentalis name, logo or branding to imply official endorsement or affiliation.

Forks and modified versions should clearly distinguish themselves from the official Rentalis project.

## Copyright

Rentalis - © 2026 Florian Foz - CCARRL-1.0

Source: https://github.com/TheProgrammare/Rentalis

The **Rentalis name, logo, wordmark and associated branding are separate from the source-code license and are reserved**.

Rentalis is maintained as an open-source project.

## Links

* CCARRL-1.0: [LICENSE](/LICENSE.md)
* Qt Licensing: https://doc.qt.io/qt-6/licensing.html

