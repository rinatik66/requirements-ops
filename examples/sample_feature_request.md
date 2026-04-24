# Raw input

We need a service that checks users before bonus issuance.

Current process is manual. CRM sends files, antifraud reviews them, and the turnaround time is too slow for large campaigns.

Needs:
- batch checks for campaign uploads
- real-time checks for trigger-based bonuses
- response should say approve / reject and why
- logging required for audit
- should handle up to 10,000 users per request
