# 📊 Credit Reports

> **Bureau Tradeline & Accuracy Tracking**  
> This section logs all entries appearing on your credit reports from Experian, Equifax, and TransUnion. Use this to track inaccuracies, dispute history, and removal status for every negotiable instrument.

---

## 📂 Bureau Logs

- [[Credit-Reports#Experian]]
- [[Credit-Reports#Equifax]]
- [[Credit-Reports#TransUnion]]

---

## 📝 Tradeline Tracker

| Bureau | Account Name | Account # (partial) | Balance | Status | Related Instrument |
|--------|--------------|---------------------|---------|--------|--------------------|
| Experian | (name) | XXXX | $0.00 | 🟡 Disputed | [[Instrument-0001]] |

---

## 📋 Credit Report Item Template

**Use this template for every specific tradeline you are tracking:**

```markdown
# [Bureau]-[Account-Name]

## 📊 Tradeline Info
- **Bureau:** (Experian / Equifax / TransUnion)
- **Account Name:** 
- **Account Number:** (Partial)
- **Reported Balance:** $
- **Last Updated:** YYYY-MM-DD
- **Related Instrument:** [[Instrument-XXXX]]

## ⚖️ Reported Inaccuracies
List every error found on the report:
- [ ] Incorrect balance
- [ ] Incorrect status (e.g., "charged off" instead of "discharged")
- [ ] Incorrect dates (e.g., date of first delinquency)
- [ ] Furnisher failed to update after dispute

## 🗓️ Dispute History
- **YYYY-MM-DD:** 1st Dispute filed (Method: [Link])
- **YYYY-MM-DD:** Response received (Outcome: [Link])

## 🚦 Status
**Current Status:** Not Disputed / Pending / Verified / Deleted / Updated
```

---

## 🔗 Related Pages
- [[Home]] – Dashboard
- [[Workflows#Credit-Report-Item-Dispute]] – Procedure
- [[Schemas#Credit-Report-Item-Schema]] – Data structure
- [[Active-Disputes]] – Linked dispute records
- [[Instrument-Records]] – Source instrument data

---

**Last Updated:** 2026-01-26  
**Maintained By:** lawfullyillegal-droid