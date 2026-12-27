# BU-DineSync | Backend architecture

**BU-SEN 209 · Week 5 · Member One**  
Babcock University Digital Meal Verification System

## 1. Architectural layer and step

We are at the **architectural design step**, after defining the requirements in the PRD and before implementing the backend. Our task is to decide how the system will handle a meal request, which component makes each decision and where the result is recorded.

The main focus is the **application layer**. It sits between the cafeteria screen and the data sources. The screen collects an identifier and displays a result. The backend checks staff permissions, verifies eligibility and records collection. The data layer stores local records and reads eligibility from an approved source.

A scan and a collection are separate actions. For example, if a staff member scans a pass and the student steps out of the queue, the student should still be able to collect that meal later.

## 2. Backend components

| Component | Responsibility | PRD reference |
| --- | --- | --- |
| Staff access | Sign staff in, check permissions on each request and let administrators disable accounts. | FR-01, FR-09 |
| Identifier lookup | Accept a scan or manual entry, validate the input and resolve it to a student reference. | FR-02 |
| Eligibility adapter | Read the approved source through one interface. Use controlled test records during development. | FR-03 |
| Verification service | Check the current meal entitlement and any previous collection. Return only the result and details staff need. | FR-04, FR-05, FR-10 |
| Redemption service | On staff confirmation, recheck eligibility and record the collection once under the approved meal rules. | FR-06 |
| Audit and support | Record successful and failed checks, collections and staff access changes. Provide the approved referral instructions when a check fails. | FR-07, FR-08 |

## 3. Technology choice

We propose **Python with Django and PostgreSQL** for the prototype.

- **Python** lets us express each meal rule in a small function and test it with sample records. For example, a test can check that yesterday’s lunch does not block today’s lunch.
- **Django** provides user accounts, permissions and an administration interface. We can use these for staff access and spend more time on the verification rules. Django views can also serve the cafeteria screen and handle form submissions in the same application.
- **PostgreSQL** can enforce a unique record for each single-use meal entitlement. This protects against duplicate collection even when two counters confirm the same pass at nearly the same time.

## 4. Example at the cafeteria

1. A signed-in staff member scans a student’s pass for lunch. The backend checks the approved record for that meal.
2. If the record is valid and unused, the screen displays **Eligible**. A previous collection returns **Already redeemed**.
3. When staff confirm collection, the backend checks again and saves the redemption and audit event together. Staff serve the meal after the save succeeds.
4. If the source cannot be reached, the screen displays **Verification unavailable**. If the identifier cannot be confirmed, it displays **Not verified**. In either case, staff follow the approved support procedure. The system grants no meal automatically.

The university retains control of eligibility. The prototype uses test data and cannot change meal plans or process payments.

*Project basis — BU-DineSync PRD, sections 8–13.*
