# SWE 311 – LAB EXERCISE 1.1

# LICENSE COMPLIANCE AUDIT & SPDX INTEGRATION

**Author:** joiegiver  
**Project:** swe311-lab01  
**GitHub Repository:** https://github.com/joiegiver/SWEM-LAB-01

---

## 1. Objective

The objective of this laboratory exercise was to examine software dependency licences, evaluate licence compatibility, and implement machine-readable licence identification using Software Package Data Exchange (SPDX) identifiers.

The exercise also aimed to understand the legal responsibilities associated with using and distributing third-party software.

## 2. Project Setup

A Node.js project named `swe311-lab01` was created using:

```bash
npm init -y
```

The following dependencies were installed:

```bash
npm install express lodash mysql2
```

These packages provide functionality for web application development, utility operations, and MySQL database connectivity.

## 3. Dependency Licence Audit

A dependency licence audit was performed using:

```bash
npx license-checker --summary
```

The audit identified 76 packages across four licence categories.

### Audit Results

| Licence      | Number of Packages |
| ------------ | -----------------: |
| MIT          |                 69 |
| ISC          |                  5 |
| Apache-2.0   |                  1 |
| BSD-3-Clause |                  1 |
| **Total**    |             **76** |

### Analysis

- MIT licences account for most of the project dependencies.
- ISC licences cover five packages.
- Apache-2.0 and BSD-3-Clause each account for one package.
- No GPL or AGPL packages were reported in the supplied audit summary.

The results indicate that the identified dependencies primarily use permissive open-source licences.

## 4. Licence Compatibility Analysis

The compatibility of different open-source licences was examined, particularly in relation to GPLv3 and AGPLv3.

| Licence    | GPLv3 Compatibility             | AGPLv3 Compatibility       |
| ---------- | ------------------------------- | -------------------------- |
| MIT        | Compatible                      | Compatible                 |
| Apache-2.0 | Compatible with conditions      | Compatible with conditions |
| GPLv3      | Compatible                      | Generally compatible       |
| AGPLv3     | Generally compatible with GPLv3 | Compatible                 |

### Explanation

**MIT Licence:** A permissive licence that allows modification, distribution, and commercial use, provided the required copyright and licence notices are preserved.

**ISC Licence:** A permissive licence with relatively simple conditions requiring preservation of copyright and permission notices.

**Apache License 2.0:** A permissive licence that includes express patent rights and requires preservation of relevant notices and compliance with its conditions.

**BSD-3-Clause:** A permissive licence that allows redistribution and modification subject to its copyright, disclaimer, and non-endorsement requirements.

**GPLv3:** A strong copyleft licence that requires covered derivative distributions to comply with its source-code and licensing conditions.

**AGPLv3:** A strong copyleft licence that also addresses certain network-based uses by requiring source-code availability to users interacting with covered modified versions over a network.

## 5. SPDX Integration

SPDX (Software Package Data Exchange) provides standardised identifiers for software licences.

An SPDX licence identifier was added to the JavaScript source file:

```javascript
// SPDX-License-Identifier: Apache-2.0
```

This makes the declared licence of the source file machine-readable.

The project also includes:

- `LICENSE` – contains the Apache License 2.0 legal text.
- `NOTICE` – provides relevant attribution and notice information.
- `LICENSE_AUDIT.md` – documents the dependency licence audit.
- `answers.md` – provides the laboratory exercise answers and analysis.

## 6. Compliance Findings

Based on the supplied dependency audit:

1. The project contains 76 identified packages.
2. Four licence categories were identified.
3. MIT is the most common licence among the dependencies.
4. The identified licences are generally permissive.
5. An SPDX identifier was added to the JavaScript source file.
6. The project contains a LICENSE file and a NOTICE file.

The audit summary did not report GPL or AGPL dependencies.

However, the summary alone does not establish complete compliance. Individual dependency notices, copyright statements, and applicable licence conditions should also be reviewed.

## 7. Potential Licensing Risks

Although the identified dependency licences are generally permissive, the following issues should be considered:

- Failure to preserve third-party copyright and licence notices.
- Incorrect or missing SPDX identifiers.
- Failure to include required attribution information.
- Incorrect assumptions about licence compatibility.
- Failure to review future dependency updates for licence changes.

AGPL-3.0 obligations should also be considered if an AGPL-covered component is introduced into the project in the future.

## 8. Recommendations

The following actions are recommended:

1. Maintain an up-to-date record of all project dependencies.
2. Repeat licence audits whenever dependencies are added or updated.
3. Preserve all required third-party copyright and licence notices.
4. Ensure SPDX identifiers accurately represent the licences of individual source files.
5. Keep the LICENSE and NOTICE files updated.
6. Review licence compatibility before introducing new dependencies.
7. Document any licensing risks discovered during future audits.

## 9. Conclusion

The SWE 311 Laboratory Exercise 1.1 was successfully completed.

A Node.js project was created, three primary dependencies were installed, and a dependency licence audit was performed using the license-checker tool.

The audit identified 76 packages distributed across MIT, ISC, Apache-2.0, and BSD-3-Clause licences.

A machine-readable SPDX identifier was added to the JavaScript source file, and the project was provided with Apache License 2.0 documentation and a NOTICE file.

The exercise demonstrated the importance of open-source licence identification, compatibility analysis, documentation, and ongoing software licence compliance.

## 10. GitHub Repository

The completed project is maintained in the following GitHub repository:

https://github.com/joiegiver/SWEM-LAB-01.git

**End of SWE 311 Laboratory Exercise 1.1.**
