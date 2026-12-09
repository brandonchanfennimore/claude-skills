---
name: legal-risk-audit
description: Audit a web app for 6 common legal risks (age gate, third-party fonts, session replay, marketing emails, auto-renewal terms, DMCA agent) and fix them after approval.
---

# Legal Risk Audit

Audit this app for the 6 legal risks below. Work in this order:

1. AUDIT FIRST. For each risk, search the codebase and report:
   - Does it apply to this app? (e.g. no marketing emails = item 4 doesn't apply)
   - What you found, with file paths and line numbers
   - Status: OK / At risk / Not applicable
   Show the audit as a table and wait for approval before changing any code.

2. FIX, after approval. Make one commit per item, explain each change in plain language, and don't break existing features.

## The 6 risks

1. Age gate on signup (COPPA)
   - Add a date-of-birth or age check to signup, and block users under 13.
   - Don't store the full birthdate if a yes/no age flag is enough.
   - The check must also run on the server, not just in the form.

2. Self-hosted fonts (GDPR)
   - Find every font loaded from Google Fonts or another third-party CDN (<link> tags, @import, next/font/google, etc.).
   - Download the font files into the project and serve them locally with @font-face.
   - Confirm that no requests go to fonts.googleapis.com or fonts.gstatic.com.

3. Session replay (wiretap/privacy laws like CIPA)
   - Look for Hotjar, FullStory, LogRocket, Microsoft Clarity, PostHog or Sentry session replay, etc.
   - Default: turn it off.
   - If the user says to keep it: only load it after the user clicks "accept" on a consent banner, and mask every input field (passwords, emails, payment info, free-text fields).

4. Marketing emails (CAN-SPAM)
   - Find every marketing email template.
   - Each one needs a working unsubscribe link and a physical postal address in the footer.
   - Unsubscribe has to actually work: update the user's record, take effect right away, and need no login.
   - Use placeholders like {{POSTAL_ADDRESS}} for anything only the user can provide.
   - Leave transactional emails (password reset, receipts) alone unless they contain marketing.

5. Auto-renewal terms (FTC ROSCA, California auto-renewal law)
   - Directly next to every subscribe/checkout button, show the price, billing frequency, that it renews automatically until canceled, and how to cancel.
   - The text has to be readable, not hidden in tiny gray type or behind a link.
   - Check that canceling is at least as easy as signing up.

6. DMCA agent (only applies if users can upload or post content)
   - Don't change code for this one. Walk the user through registering a DMCA designated agent with the U.S. Copyright Office step by step: what info is needed, where to go, the current fee, and when it has to be renewed. Check the official copyright.gov site for current details rather than going from memory.
   - Then add a DMCA/copyright page to the site with the agent's contact info as placeholders.

## Rules
- If unsure whether something applies, ask instead of guessing.
- List anything that needs real-world info from the user (address, business name, agent contact).
- End with a short summary: what was fixed, what still needs the user, and anything a lawyer should check.
- This is not legal advice; say so in the summary.
