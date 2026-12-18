# FlexiWalls Android release checks

Use an isolated backend and a [Google Play license tester](https://developer.android.com/google/play/billing/test). Install the candidate from the internal track with that account. Confirm the purchase sheet shows a test payment method before continuing. Stop if it offers a real charge.

Record the commit, build version, Android version, device model, date and pass or fail for each row. Omit personal details, account identifiers and payment tokens from evidence.

| Check | Expected result |
| --- | --- |
| Launch and browse as a guest | Previews load. Quota survives restart. |
| Cancel Google sign-in, then sign in | Cancel preserves guest mode. Success loads the correct profile. |
| Disable data, reopen, reconnect | A temporary outage preserves the cached session. Refresh recovers when online. |
| Download, retry after interruption, then apply a wallpaper | One saved file and one quota debit. Verify home and lock screens. |
| Double tap a Premium plan and cancel | One purchase sheet opens. No entitlement appears. |
| Use a declined and a slow pending test payment | No entitlement before a confirmed payment. |
| Approve monthly, yearly and lifetime on separate eligible test accounts | Confirm each product and price. Premium appears once after server verification. |
| Interrupt verification, restart and restore | The same purchase recovers without a second charge. |
| Reinstall and sign in again, then switch accounts | Restore the original account's entitlement. The second account has independent access. |
| Exercise renewal, cancellation, expiry and refund in the test environment | Access follows the verified Play state after refresh. |

Keep unexecuted rows pending. For the wider scenario list see [QA_READINESS.md](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/QA_READINESS.md).
