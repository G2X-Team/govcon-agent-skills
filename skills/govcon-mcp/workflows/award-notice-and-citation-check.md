# Workflow: award notice and citation check

Use this sequence when a capture or pricing lead wants to verify an incumbent award or contract vehicle against its matched SAM Award Notice, cited summary, exact totals and vendor socioeconomic status before relying on it in a bid decision.

## Steps

1. **Calibrate the session.** Call `g2x_calibrate_session` so the user's company context stays distinct from the target awardee or incumbent.
2. **Pull the award or vehicle record.** Call `g2x_get_record` for the award or contract vehicle identifier, or run `g2x_query` (`awards get` or `vehicles get`) to inspect the record along with any matched SAM Award Notice and cited summary.
3. **Check spending totals cleanly.** Use `g2x_query` (`awards aggregate` or `awards count`), `g2x_vehicle_usage` or `g2x_company_contract_history` for spending and order history. Report an exact total only when G2X returns one; if the result is a bounded page or partial view, label it plainly as a sample and never add vehicle ceilings to task order obligations.
4. **Verify socioeconomic status without over-claiming.** Call `g2x_socioeconomic_status` with the awardee's 12-character UEI. If G2X reports that certifications were not checked (`Certifications checked: no`), state that G2X lacks a complete certification record rather than claiming the vendor holds no certifications, and verify against official SAM.gov records.
5. **Deliver a cited brief.** Present the award or vehicle ID, awardee UEI, matched SAM Award Notice summary with verbatim citations and G2X links, exact totals or explicit bounds, and any items requiring official verification.
