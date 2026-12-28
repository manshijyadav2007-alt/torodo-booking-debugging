
# Bug Log

## Bug 1: Missing 11 PM Slot

- **Customer symptom:** Customers could not book the 11 PM slot at Vijay Nagar on Fridays and Saturdays.
- **Cause:** The slot-generation function used the venue's normal closing time and ignored its late-closing schedule.
- **Change:** Updated `openHours()` in `src/slots.js` to use the late closing time on the configured days.

## Bug 2: Incorrect 5 PM Pricing

- **Customer symptom:** Customers booking box cricket at 5 PM were charged the off-peak price instead of the peak price.
- **Cause:** The pricing condition used `hour > 17`, excluding 5 PM.
- **Change:** Changed the condition to `hour >= 17` in `src/pricing.js`.

## Bug 3: Indian Phone Numbers Rejected

- **Customer symptom:** Customers entering valid Indian mobile numbers with +91, spaces, hyphens, or a leading zero were rejected.
- **Cause:** The phone normalisation function accepted only plain 10-digit numbers.
- **Change:** Updated `normalisePhone()` in `src/phone.js` to remove formatting and supported country-code prefixes before validation.
