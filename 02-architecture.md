# BU-DineSync | System design and hosting

**BU-SEN 209 · Week 5 · Member Two**  
Babcock University Digital Meal Verification System

## 1. Shape of the system

We propose a **client–server system with a modular monolith**. Cafeteria staff and administrators use a web browser. One Django application handles requests through separate modules for staff access, verification, redemption and audit records. The application reads eligibility from an approved source and stores local records in PostgreSQL.

This fits our project because a single meal collection involves several closely related checks. One application can check permission, verify the meal and record the collection without coordinating several separately deployed services. Our team can run the whole prototype on one laptop and test it with two browser windows.

The trade-off is that an application outage affects every counter. We will keep the verification source separate from the meal rules so we can replace the test dataset with an approved university connection later. During an outage, staff follow the agreed fallback procedure.

## 2. Database decision

We chose **PostgreSQL** because collections must be linked to staff accounts and meal entitlements. Database constraints can enforce those relationships when several counters are active.

| Record | Main fields | Purpose |
| --- | --- | --- |
| Staff account | Staff ID, role, active status | Control access using Django accounts and groups. |
| Test entitlement | Entitlement ID, student reference, service date, meal period, eligibility status | Simulate the approved source using fictional records. |
| Redemption | Unique entitlement ID, staff ID, confirmation time | Record who confirmed each single-use meal. |
| Audit event | Event ID, staff ID, event type, outcome, time, relevant reference | Support authorised review without storing raw pass codes. |

**Example:** Assume the test policy allows one lunch per student per day. Both counters scan the same lunch entitlement before either confirms it. The first confirmation saves a redemption and its audit event in one transaction. A unique constraint on the entitlement ID blocks the second insertion. The second counter sees **Already redeemed**, and the failed attempt is logged separately. Dinner has its own entitlement ID, so it remains available.

This assumes each single-use entitlement has a distinct identifier. Before live use, the university must confirm the rule and provide a shared redemption process covering both digital passes and existing ID cards. A local record alone cannot prevent collection through another system.

## 3. Hosting plan

1. **Development:** Run Django and PostgreSQL locally with fictional students and test staff accounts. Test repeated scans, simultaneous confirmations and unavailable records.
2. **Group demonstration:** Deploy the Django application to a managed web host such as Render with a managed PostgreSQL database. Use HTTPS, restrict database access to the application, keep credentials outside Git and disable debug mode. Use only test data.
3. **University pilot:** Obtain written approval for the host, data connection and fallback procedure. Configure backups, test a restore and restrict audit access before connecting to official records.

## 4. What to buy, reuse or build

| Decision | Item | Reason |
| --- | --- | --- |
| Buy or subscribe if needed | Managed application hosting, database hosting and backups | Avoid maintaining a server during the pilot. Confirm the cost and backup coverage before subscribing. |
| Reuse | Django authentication, permissions and administration tools | Staff accounts and role management are standard features. |
| Reuse with approval | University eligibility source and compatible scanners | Keep the official office in control of entitlements and test existing equipment before purchasing hardware. |
| Build | Scan and lookup screen, result messages and support guidance | Staff need a quick decision and a clear next step when a pass fails. |
| Build | Eligibility adapter, confirmation workflow, duplicate checks and audit reports | These depend on Babcock’s meal rules and the questions administrators need to investigate. |

The prototype requires no purchase to run locally. Payments, menu ordering and changes to official student records remain outside its scope.

*Project basis — BU-DineSync PRD, sections 5 and 8–13.*
