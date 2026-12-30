# HR Software Provider: Security Assessment

**Type:** Manual web application assessment under an authorized program
**Date:** December 2026
**Researcher:** [Artenis Alija](https://github.com/artenisalija)

> The company is not named. This page lists the procedures used and the checks that held. It is not a full account of the assessment: anything reportable goes only to the company, through its program.

---

## Overview

The business provides HR software in which every customer company has its own environment. The data is sensitive, so the main question was whether one company could reach another company's records.

---

## Ground Rules

- Scope and rules read before any request
- No automated vulnerability scanners, brute force or denial of service
- Two researcher-owned trial environments
- Customer environments and public career pages left alone
- Request rate kept within the program's limit

---

## Procedures and Results

| Procedure | What was checked | Result |
|---|---|---|
| Tenant isolation | Requesting people, documents, pay and recruiting records of the other environment | Not found; own records loaded |
| List filtering | Filtering a list by an owner in the other environment | Empty result |
| Server-side request forgery | Sending notifications to internal addresses, directly, by name and by redirect | Refused, or the redirect was not followed |
| Stored script injection | Page code in names and profile fields | Removed or shown as text |
| Internal tool access | Checking whether staff tools were reachable from outside | Protected by company login |
| Cross-origin access | Calling a product API from another website | Refused |

**Not covered:** Not every module was covered.

---

## How Results Were Confirmed

- **Control first.** Where possible, the action was shown to work for its rightful owner before it was tried from elsewhere.
- **Content over status codes.** The check was whose data came back and whether anything changed.
- **Inconclusive is not secure.** Tests that proved nothing either way are left out of the table.

---

## Lessons for Similar Systems

1. Check the tenant where the data is read, so sequential IDs are harmless.
2. Check an address after resolving its name, and do not follow redirects.
3. Clean input when saving and escape it again when showing it.

---

A short assessment cannot prove that a platform has no vulnerabilities.

*Only test systems you own or have explicit permission to test.*
