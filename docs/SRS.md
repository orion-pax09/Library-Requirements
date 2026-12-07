# Software Requirements Specification: Online Library System

## 1. Version History

| Version | Date | Author | Approver | Change |
|---|---|---|---|---|
| 0.1 | 03-Dec-2026 | Muhammad Hamza Khan | | Initial draft |
| 1.0 | 07-Dec-2026 | Muhammad Hamza Khan | Library Director | Baseline approved |

## 2. Introduction

### 2.1 Purpose
This document defines the functional and non-functional requirements of the Online Library System. It describes the expected features, system behavior, and quality requirements.

### 2.2 Scope
The Online Library System will help librarians and registered members manage library operations, including member registration, login, book searching, borrowing, returning, reservations, fines, and notifications.

### 2.3 Intended Users
- Library members
- Librarians
- Library administrators

## 3. Requirements

| ID | Requirement | MoSCoW | Source | Acceptance Criteria | Status |
|---|---|---|---|---|---|
| REQ-001 | The system shall allow a visitor to register as a member using name, member ID and email. | Must | Librarian interview | Duplicate member ID is rejected; confirmation email is sent. | Approved |
| REQ-002 | The system shall allow a registered member to log in with email and password. | Must | Student survey | After 3 failed attempts the account is locked for 15 minutes. | Approved |
| REQ-003 | The system shall allow a member to search the catalogue by title, author or ISBN. | Must | Student survey | Partial title returns matches; no match shows "No results found". | Approved |
| REQ-004 | The system shall allow a registered member to borrow up to 5 books at a time. | Must | Librarian interview | A 6th borrow is refused with a message. | Approved |
| REQ-005 | The system shall allow a librarian to record the return of a book and mark it available. | Must | Issue-desk observation | After return, the book shows as Available in search. | Approved |
| REQ-006 | The system shall set a loan period of 14 days and display the due date. | Must | Library policy document | Due date = borrow date + 14 days, shown on confirmation. | Approved |
| REQ-007 | The system shall charge Rs. 20 per day for each day a book is overdue beyond a 3-day grace period. | Should | Workshop | Fine = Rs. 20 × (days late - 3), minimum 0. | Approved |
| REQ-008 | The system shall email a reminder to the member 2 days before the due date. | Should | Student survey | Email is sent 48 hours before the due date. | Approved |
| REQ-009 | The system shall allow a member to reserve a book that is currently on loan. | Should | Student survey | Member is notified on return; reservation held for 2 days. | Approved |
| REQ-010 | The system shall allow a librarian to add, edit and remove catalogue records. | Must | Librarian interview | A new record appears in search immediately after saving. | Approved |
| REQ-011 | The system shall display search results within 3 seconds for 95% of queries on a catalogue of up to 50,000 records. | Should | Workshop with IT team | Load test: 95th percentile is 3 seconds or less. | Approved |
| REQ-012 | The system shall suggest up to 5 books based on a member's borrowing history. | Could | Workshop | Suggestions exclude books already borrowed. | Approved |
| REQ-013 | The system shall provide a native mobile app. | Won't (this release) | Student survey | Not applicable: deferred. | Deferred |

## 4. Non-Functional Requirements

The system should provide the following quality characteristics:

- **Performance:** Search results should be displayed within the specified 3-second target.
- **Security:** Member accounts should be protected through email and password authentication.
- **Reliability:** Borrowing, returning, and reservation records should remain accurate.
- **Usability:** The interface should be easy to understand for members and librarians.
- **Maintainability:** The system should allow future improvements and additional features.

## 5. Assumptions and Constraints

- Users must register before accessing member-specific services.
- Only librarians can manage catalogue records.
- A registered member can borrow a maximum of five books at a time.
- The standard borrowing period is 14 days.
- A native mobile application is excluded from the current release.

## 6. Future Enhancements

The following feature is planned for a future release:

- Native mobile application for library members.

## 7. Approval

This document represents the baseline requirements for the Online Library System.

| Role | Name | Approval |
|---|---|---|
| Author | Muhammad Hamza Khan | |
| Approver | Library Director | |

