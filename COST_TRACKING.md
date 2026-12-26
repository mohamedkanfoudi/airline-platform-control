# Cost Tracking

## Budget
Planning estimate supplied by user: USD 180 Azure credits. Reconfirm balance and expiration before
any cloud provisioning. This is a hard constraint, not a spending target.

## Guardrails
- Local Docker first.
- No always-on cloud services unless explicitly approved.
- Estimate monthly and one-time costs before provisioning.
- Record SKU, region, uptime assumptions, storage, ingress/egress and expected usage.
- Set budget alerts where supported, but do not treat alerts as a hard spending cap.
- Stop/delete resources after experiments; verify deletion and billing impact.
- Keep Fabric capacity separate from Azure subscription credit assumptions.

## Cost evidence template
Date | Resource | SKU/region | Runtime | Usage | Estimated cost | Actual cost | Notes
