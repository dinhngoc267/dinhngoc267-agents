---
name: domain-setup
description: This skill should be used when the operator says 'set up a new domain', 'add a new client domain', 'onboard a new operator account', 'create operator email', or 'connect domain to Google Workspace'. Guides the full Google Workspace secondary domain + DNS + Vercel + service account setup for a new operator.
---

## Steps

1. **Add secondary domain in Google Workspace admin**
   Admin Console → Account → Domains → Manage domains → Add a domain → enter the new domain as a **secondary domain** (not a domain alias). Google issues a TXT verification record.

2. **Add the TXT record in Vercel DNS**
   Vercel dashboard → the domain → DNS → add the Google-issued TXT record at the apex (`@`). Save.

3. **@qa DNS verification before proceeding**
   Call @qa to verify propagation before continuing:
   ```bash
   dig TXT {domain} +short
   dig MX {domain} +short
   ```
   @qa must confirm the Google TXT record is visible before step 4. Do not proceed on assumption.

4. **Set MX records via the Vercel option**
   Back in Google Workspace domain verification, choose the option to set up Gmail MX records; add Google's MX records in the same Vercel DNS panel. Verify the domain in the Admin Console once records resolve.

5. **Create the operator email in Admin Console**
   Admin Console → Directory → Users → Add new user → assign the new secondary domain in the email address (e.g. `operator@{domain}`). Record the credential securely — never in the repo.

6. **Set up service accounts under the operator email**
   Using the new operator email, create the service accounts: GitHub, Vercel, Supabase. Each account uses the operator email as its login identity.

7. **Update docs/project-status.html**
   Add or update the Infrastructure table with: domain, verification status, MX status, operator email, and each service account (GitHub / Vercel / Supabase) with its status.

## Edge Cases

- **Domain already in Workspace**: skip step 1 and continue from step 2 (or from the first incomplete step).
- **DNS not propagated within 10 minutes**: mark the domain ⏳ Pending in project-status.html and continue with the remaining steps that don't depend on it; re-check later.
- **Existing SPF record**: add `include:amazonses.com` to the existing SPF record — never replace the record; a domain must have exactly one SPF record.
- **@qa unavailable**: run the `dig TXT` / `dig MX` checks manually and paste the output into docs/project-status.html as the verification evidence.
