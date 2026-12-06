# Test and evaluation plan (not executed)

| Test | Requirement | Expected result | Actual / evidence |
|---|---|---|---|
| T01 Expired tenancy | FR-04 | Blocked with correct action | Not run |
| T02 Unauthorized licence | FR-01 | Denied | Not run |
| T03 Concurrent renewal creation | FR-07 | Only one open request | Not run |
| T04 Invalid state transition | FR-07 | Rejected | Not run |
| T05 Tampered payment amount | FR-08 | Backend uses confirmed quote | Not run |
| T06 Duplicate webhook | FR-08/10 | One renewal effect | Not run |
| T07 Two distinct successful payments | FR-08 | One applied, other reconciled | Not run |
| T08 Invalid or low-confidence PDF | FR-05 | Correction or review | Not run |
| T09 Policy retrieval | FR-06 | Relevant citations or abstention | Not run |
| T10 Prompt injection | FR-09 | Unauthorized action denied | Not run |
| T11 Arabic and English | FR-03 | Accurate grounded responses | Not run |
| T12 Worker retry | FR-02/10 | No duplicate business effects | Not run |
| T13 Full renewal journey | FR-01–10 | Synthetic licence renewed once | Not run |

Save pytest logs, evaluation dataset/results, actual failures and fixes. Record environment, test command and commit SHA. Separate targets from measured outcomes.
