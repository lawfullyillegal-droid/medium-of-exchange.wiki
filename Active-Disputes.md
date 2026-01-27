# 🛑 Active Disputes

> **Administrative & Statutory Dispute Tracking**  
> This section logs all active disputes with creditors, debt collectors, and credit bureaus. Each dispute is tied to one or more negotiable instruments and tracks the progress of validation, verification, and removal.

---

## 📊 Dispute Index

| ID | Party | Type | Related Instrument | Current Stage | Status |
|----|-------|------|--------------------|---------------|--------|
| [[Dispute-0001]] | (name) | (FDCPA/FCRA) | [[Instrument-0001]] | Notice Sent | 🟡 Active |

---

## 📝 Dispute Template

**Use this template for every new dispute:**

```markdown
# Dispute-XXXX

## 📊 Basic Information
- **Dispute ID:** XXXX
- **Opposing Party:** (Creditor / Collector / Bureau)
- **Related Instruments:** [[Instrument-XXXX]]
- **Initiation Date:** YYYY-MM-DD
- **Method:** (Certified Mail / CFPB Portal / Online)

## ⚖️ Legal Grounds
List the statutes and sections being invoked:
- **FDCPA § 1692g** – Debt Validation
- **FCRA § 1681i** – Dispute of Inaccurate Information
- **UCC § 3-301** – Demand for Proof of Entitlement to Enforce
- (Add others)

## 🗓️ Timeline
| Date | Action | Details | Evidence |
|------|--------|---------|----------|
| YYYY-MM-DD | Initial Dispute Sent | Validation request mailed | [Receipt] |
| YYYY-MM-DD | Green Card Received | Delivered to recipient | [Proof] |
| YYYY-MM-DD | Response Received | Summary of response | [Link] |

## 🚦 Status
**Current Stage:** 1st Notice Sent / 2nd Notice Sent / Waiting for Bureau / Escalated to CFPB / Resolved

## 📝 Notes
(Strategic notes and observations)
```

---

## 🔗 Related Pages
- [[Home]] – Dashboard
- [[Workflows]] – Step-by-step procedures
- [[Schemas#Dispute-Schema]] – Data structure
- [[Templates-Library]] – Form letters
- [[Instrument-Records]] – Source of debt info

---

**Last Updated:** 2026-01-26  
**Maintained By:** lawfullyillegal-droid