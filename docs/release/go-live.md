# Calendium launch checklist — calendium.date

Saved from Claude session `701a3919-b211-4073-85be-204be1f64f97`: the
2026-10-31 go-live instructions, updated with the domain purchased on
2026-11-08. This records the remaining operator work; unchecked items have
not been verified as complete. The earlier session's code-readiness report
does not replace the production checks below.

Use `https://calendium.date` as the public web and API origin with the bundled
Caddy deployment. The API is under `/v1` on that same domain. Detailed
instructions are in the [external checklist](./go-live-external-checklist.md),
[store runbook](./store-readiness.md), and
[Paddle checklist](../paddle-go-live.md). Provider requirements recorded here
come from those runbooks and the session; check the provider consoles when
submitting.

## Start with accounts and approvals

1. [x] **Buy the production domain:** `calendium.date`.
2. [ ] **Google verification:** create or confirm the Cloud project, enable
   Gmail and Calendar APIs, and verify `calendium.date` in Search Console.
   Configure the external consent screen with the homepage, privacy policy,
   terms, support email, and requested scopes from the external checklist.
   Register a web OAuth client with both Google callback URLs below. Submit
   the scope justifications and demo video for verification, and complete
   the required CASA assessment for restricted Gmail access. Testing-mode
   user limits and expiring refresh tokens make this a launch dependency.
3. [ ] **Paddle:** obtain website approval for `calendium.date`, set the live
   default payment link, and create the **Calendium Annual, USD 50/year**
   product and recurring price. Set up a notification destination for all
   eight events: `subscription.created`, `subscription.activated`,
   `subscription.updated`, `subscription.canceled`, `subscription.past_due`,
   `subscription.paused`, `subscription.resumed`, `subscription.trialing`.
   Save the live API key, client token, price ID, and webhook secret in the
   deployment secret configuration. Choose tax treatment and the payment
   recovery end action (cancel or pause).
4. [ ] **Microsoft:** create or confirm the Entra registration for organization
   and personal accounts, register the Microsoft callback below, configure
   delegated mail/calendar permissions, and create a client secret. Complete
   publisher verification for cross-organization consent; schedule secret
   rotation.
5. [ ] **Developer accounts:** confirm the existing Apple Developer Program
   membership is active and create or confirm the Google Play developer
   account.

### Production URLs

| Purpose | Value |
| --- | --- |
| Domain / OAuth authorized domain | `calendium.date` |
| Homepage | `https://calendium.date` |
| Privacy policy | `https://calendium.date/privacy` |
| Terms | `https://calendium.date/terms` |
| Google sign-in callback | `https://calendium.date/api/auth/callback/google` |
| Google mailbox callback | `https://calendium.date/v1/accounts/callback/google` |
| Apple sign-in return URL | `https://calendium.date/api/auth/callback/apple` |
| Microsoft mailbox callback | `https://calendium.date/v1/accounts/callback/microsoft` |
| Paddle default payment link | `https://calendium.date/checkout` |
| Paddle notification destination | `https://calendium.date/v1/webhooks/paddle` |

Keep localhost callbacks on separate development OAuth clients.

## Set up the production server

6. [ ] **Hosting and DNS:** provision the host and point the domain's A record
   (and AAAA if applicable) to it. Make ports 80/443 reachable and use the
   bundled Caddy profile for HTTPS. Follow the
   [reverse-proxy guide](../self-hosting/reverse-proxy-tls.md); keep the API,
   web, database, and internal API routes behind the intended boundaries.
7. [ ] **Production configuration:** create the production `.env` from
   [`.env.example`](../../.env.example). Run `make gen-secrets` and put the
   generated `TOKEN_ENCRYPTION_KEY`, `BETTER_AUTH_SECRET`, and
   `INTERNAL_API_SECRET` into it. Use a strong, distinct database password.
   Keep credentials and Apple's `.p8` key out of Git and chat.

   Set the public origins consistently:

   ```dotenv
   SELF_HOSTED=false
   DOMAIN=calendium.date
   PUBLIC_WEB_URL=https://calendium.date
   PUBLIC_API_URL=https://calendium.date
   BETTER_AUTH_URL=https://calendium.date
   NEXT_PUBLIC_API_URL=https://calendium.date
   TRUST_PROXY=true
   ALLOW_DEV_ORIGINS=
   ```

   Fill in these remaining settings using the example file and
   [configuration reference](../self-hosting/configuration.md):

   - `ACME_EMAIL`, `POSTGRES_PASSWORD`, and `OAUTH_ALLOWED_REDIRECT_URIS`
     for the clients being deployed.
   - `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`.
   - `MS_CLIENT_ID`, `MS_CLIENT_SECRET`.
   - `APPLE_CLIENT_ID=com.calendium.app.service`, `APPLE_CLIENT_SECRET`.
   - `PADDLE_ENV=live`, `PADDLE_API_KEY`, `PADDLE_WEBHOOK_SECRET`,
     `PADDLE_PRICE_ID_ANNUAL`.
   - `NEXT_PUBLIC_PADDLE_CLIENT_TOKEN`, `NEXT_PUBLIC_PADDLE_ENV=production`.
   - `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`,
     `SMTP_SECURE`.
   - `OPENROUTER_API_KEY` and a monitored `NEXT_PUBLIC_SUPPORT_EMAIL`.

   Ensure proxy hops are covered by `TRUSTED_PROXY_CIDRS`; the bundled Caddy
   is covered by the default private ranges. Rebuild the web image after
   changing any `NEXT_PUBLIC_*` setting, since these are build-time values.
   Cloud startup requires the billing, SMTP, and internal-secret settings.
8. [ ] **Email deliverability:** choose the SMTP provider and add SPF, DKIM,
   and DMARC records for the sending domain. Set up the support mailbox used
   above; purchasing the domain alone does not create it.
9. [ ] **Sign in with Apple:** configure the existing Services ID
   `com.calendium.app.service` with domain `calendium.date` and the return URL
   above. Run `ruby apps/mobile/docs/apple/secret-gem.rb` with the gitignored
   key present, then configure the generated client secret. Schedule a
   rotation reminder at 170 days (maximum validity: 180 days). Test on the
   real HTTPS domain.
10. [ ] **Backups:** schedule database and attachment backups and verify a
    restore using the [backup guide](../self-hosting/backups.md).
11. [ ] **Push notifications (optional at launch):** configure APNs
    (`APNS_KEY_ID`, `APNS_TEAM_ID`, `APNS_KEY_P8`,
    `APNS_TOPIC=app.calendium.mobile`), FCM (`FCM_SERVICE_ACCOUNT_JSON`), and
    VAPID keys. See the [mobile push guide](../../apps/mobile/docs/push.md).

## Verify the deployment and prepare releases

12. [ ] **Paddle sandbox checkout:** use sandbox credentials in a separate
    test configuration, including `PADDLE_ENV=sandbox` and
    `NEXT_PUBLIC_PADDLE_ENV=sandbox`. Complete a purchase, confirm webhook
    delivery and entitlement activation, then test portal cancellation.
    After a checkout without CSP violations, set `CSP_REPORT_ONLY=false`
    and verify checkout with enforcement enabled. Use the live credentials
    and environment values from step 7 for production.
13. [ ] **Production smoke test:** verify HTTPS and `/v1/instance` (cloud
    mode, billing enabled, correct web URL). Sign up with a real inbox and
    follow the verification link. Test password reset, Google and Apple
    sign-in, Gmail and Outlook connection, mail/calendar flows, subscription,
    and the billing portal. Test data export and account deletion on a
    throwaway account. Confirm released clients connect to `calendium.date`;
    check their configured origins before building.
14. [ ] **First live checkout:** confirm entitlement activation and watch
    web logs/browser CSP reports. The previous runbook notes that Paddle's
    live checkout loads an additional ProfitWell script that sandbox does
    not exercise.
15. [ ] **Desktop signing and release rehearsal:** configure GitHub secrets
    `MACOS_CERT_P12`, `MACOS_CERT_PASSWORD`, `APPLE_ID`, `APPLE_TEAM_ID`, and
    `APPLE_APP_PASSWORD`. The previous session recorded a notarization 401;
    rerun the Release workflow manually with `allow_unsigned=false` and
    confirm the DMG is notarized and stapled. Windows currently ships
    unsigned and may show SmartScreen warnings. Exercise sign-in and mailbox
    deep links with each packaged app both closed and already running.
16. [ ] **Mobile builds:** create or confirm the EAS project. Export
    `EAS_PROJECT_ID` in the shell running EAS and set it in the EAS project
    environment. Add the Firebase `GOOGLE_SERVICES_JSON` file secret and run
    `eas credentials` for iOS and Android. Produce fresh native builds for
    the native modules added during the readiness work. Follow the
    [EAS section](./store-readiness.md#4-eas) for credentials and config.
17. [ ] **Store listings and review access:** create the App Store Connect
    and Play app records for `app.calendium.mobile`. Fill App Privacy and
    Play Data safety using the store runbook and the actual build's data
    handling. The recorded Apple categories are Email Address, Name, Emails
    or Text Messages, Other User Content, and Device ID: linked to the user,
    no tracking, App Functionality. Play lists Calendar events separately.
    Supply the privacy/support URLs, screenshots, and App Review notes from
    the runbook. Provide a reviewer account with an active, renewing annual
    subscription, and check entitlement before each submission. Keep Apple
    sign-in available whenever Google sign-in is enabled. Preserve the
    existing mobile design with no price or purchase links.
18. [ ] **Ship the first release:** follow the
    [release procedure](./store-readiness.md#6-release-procedure-every-version).
    Confirm both version files match `1.0.0` (use `bun run version:set 1.0.0`
    and commit any changes), then create and push `v1.0.0` when ready. Verify
    the desktop workflow publishes installers for every platform. From the
    release checkout, with `EAS_PROJECT_ID` exported, run:

    ```bash
    cd apps/mobile
    eas build -p all --profile production --auto-submit
    ```

    Complete the first interactive iOS submission if needed and record
    `ascAppId` as described in the runbook. Promote the Play build from the
    internal track to production after review.

## Outstanding checks carried over from the session

- The local Docker stack was last reported stopped after Docker Desktop
  shut down. Check its current state before local testing.
- Live Paddle checkout, Apple sign-in, a real tagged release, and packaged
  desktop deep links had not been exercised. Steps 12–18 remain open until
  those checks have evidence.
- This file records the domain choice and launch tasks; changing deployment
  configuration, client defaults, DNS, and provider consoles is still part
  of carrying out the checklist.
