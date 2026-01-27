# 📋 Schemas

> **Data Structures & Templates**  
> This page defines the consistent data structures used throughout the system. Using these schemas ensures your records are complete, organized, and ready for export as legal evidence.

---

## 📂 Index of Schemas

- [[Schemas#Instrument-Schema]]
- [[Schemas#Dispute-Schema]]
- [[Schemas#Credit-Report-Item-Schema]]
- [[Schemas#Evidence-Log-Schema]]
- [[Schemas#Violation-Tracker-Schema]]

---

## 📝 Instrument Schema

**Used in:** [[Instrument-Records]]  
**Purpose:** Comprehensive documentation of a negotiable instrument.

| Field | Type | Description |
|-------|------|-------------|
| `Instrument ID` | String | Sequential ID (e.g., `0001`) |
| `Type` | Enum | Note, Draft, Check, Other |
| `Original Creditor` | String | Initial party owed |
| `Current Holder` | String | Party claiming entitlement to enforce |
| `Face Amount` | Currency | Original amount of instrument |
| `UCC Analysis` | Object | 6-element check from [[Definitions]] |
| `Chain of Title` | List | Record of all endorsements |
| `Status` | Enum | New, Disputed, Discharged, Litigation |

---

## ⚖️ Dispute Schema

**Used in:** [[Active-Disputes]]  
**Purpose:** Tracking an administrative or legal dispute.

| Field | Type | Description |
|-------|------|-------------|
| `Dispute ID` | String | Unique ID for the dispute |
| `Related Instruments` | List | IDs of instruments involved |
| `Opposing Party` | String | Collector, Bureau, or Creditor |
| `Statutes Invoked` | List | FCRA, FDCPA, UCC sections |
| `Timeline` | List | Log of notices and responses |
| `Violations Logged` | List | Specific legal violations identified |
| `Current Stage` | Enum | Notice Sent, Waiting, Response Received, Escalated |

---

## 📊 Credit Report Item Schema

**Used in:** [[Credit-Reports]]  
**Purpose:** Tracking bureau tradelines and reporting accuracy.

| Field | Type | Description |
|-------|------|-------------|
| `Bureau` | Enum | Experian, Equifax, TransUnion |
| `Tradeline Name` | String | As it appears on report |
| `Reported Balance` | Currency | Current amount reported |
| `Last Updated` | Date | Date of report |
| `Dispute Status` | Enum | Not Disputed, Pending, Verified, Deleted |
| `Inaccuracy Notes` | Text | Detailed list of errors |

---

## 📎 Evidence Log Schema

**Used in:** All pages  
**Purpose:** Standardizing how evidence is linked and verified.

| Field | Type | Description |
|-------|------|-------------|
| `Evidence ID` | String | Unique file or record ID |
| `File Path` | String | Location in repo (e.g., `evidence/0001/doc.pdf`) |
| `Type` | Enum | Scan, Receipt, Recording, Statement |
| `Verification` | String | Method of proof (e.g., Certified Mail Tracking) |
| `Date Obtained` | Date | When you received/created the file |

---

## ⚠️ Violation Tracker Schema

**Used in:** [[Active-Disputes]]  
**Purpose:** Cataloging legal violations for damage claims.

| Field | Type | Description |
|-------|------|-------------|
| `Statute` | String | e.g., 15 U.S.C. § 1692g |
| `Violation Type` | String | e.g., Failure to Validate |
| `Date of Occurrence` | Date | When the violation happened |
| `Evidence Ref` | String | Link to notice or report proving violation |
| `Potential Remedy` | String | Statutory damages, actual damages, etc. |

---

## 🔗 Related Pages

- [[Home]] – Dashboard
- [[Workflows]] – How to apply these schemas
- [[Instrument-Records]] – Data entry
- [[Active-Disputes]] – Dispute tracking
- [[Templates-Library]] – Notice templates

---

**Last Updated:** 2026-01-26  
**Maintained By:** lawfullyillegal-droid