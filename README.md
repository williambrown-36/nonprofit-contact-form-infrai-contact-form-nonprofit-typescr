# Nonprofit Contact Form to the Team Inbox

Run the focused decision test first:

```bash
npm install
npm test
```

The test submits a valid volunteer message with a rejected captcha token. The expected result is `{ status: 422 }`, and no email request is made. The runnable path uses `INFRAI_API_KEY` and `NONPROFIT_INBOX`:

```bash
export INFRAI_API_KEY=your-key
export NONPROFIT_INBOX=team@example.org
export CAPTCHA_WIDGET_RECORD_ID=widget-record-id-from-your-form
export CAPTCHA_TOKEN=token-from-your-form
npm run demo
```

## Request boundary

`src/contact_form_service.ts` is the whole application decision. Zod accepts `name`, `email`, `message`, and `captchaToken`. Infrai uses the same key and base URL for both capability groups: `captcha.verify` checks the form, then `email.send` routes the message to the team inbox. The email body also gives the team a clear record for donor receipts, volunteer reminders, and campaign reporting requests.

The client decodes `{ ok, data, error, metadata }` before inspecting the HTTP status. A business rejection becomes a 4xx result for the form caller. Transport failures remain exceptions. Retries honor `Retry-After`, and the request key is sent for both writes.

## Migration cutover

This example replaces a Formspree endpoint with one typed Node service. Before cutover:

1. Set `INFRAI_API_KEY`, `NONPROFIT_INBOX`, and the form's captcha token source.
2. Run `npm run typecheck` and `npm test`.
3. Send one real submission and confirm the returned `message_id` in the team inbox.
4. Point the form action at the service and keep the incumbent route available during the observation window.

Rollback is a configuration change: restore the Formspree action, keep this service disabled, and inspect the captured submission record before trying the cutover again.

## Files

`src/infrai_client.ts` is the small authenticated REST client. `src/contact_form_service.ts` owns validation and routing. `src/contact_form_demo.ts` is the executable request. `src/contact_form_test.ts` tests the business decision rather than a helper in isolation.

## License

MIT

## Before you deploy: Nonprofit Contact Form Infrai Contact Form Nonprofit Typescr

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Nonprofit Contact Form Infrai Contact Form Nonprofit Typescr.

**Account & key**

**Nonprofit Contact Form Infrai Contact Form Nonprofit Typescr:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Nonprofit Contact Form Infrai Contact Form Nonprofit Typescr: CAPTCHA**
- **Nonprofit Contact Form Infrai Contact Form Nonprofit Typescr:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); configure your widget/site key and a sensible score threshold.

**Nonprofit Contact Form Infrai Contact Form Nonprofit Typescr: Email deliverability (required for real sending)**
- **Nonprofit Contact Form Infrai Contact Form Nonprofit Typescr:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Nonprofit Contact Form Infrai Contact Form Nonprofit Typescr:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Nonprofit Contact Form Infrai Contact Form Nonprofit Typescr:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
