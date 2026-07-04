# Tax-Free Wealth (IUL) Calculator — Lead-Gen Landing Page + Agent OS

This repo now contains two tools:

1. **`index.html`** — the public lead-gen landing page with the IUL calculator (details below).
2. **`agent-os.html`** — **Agent OS**, your personal sales system (a free, self-hosted
   alternative to platforms like LifeButton): lead pipeline, automated follow-up
   cadences, call scripts & objection rebuttals, text/email templates, post-sale
   client care, and an AI assistant powered by Claude.

## Agent OS — quick start

- Once GitHub Pages is on (steps below), open
  `https://jessb4851-hub.github.io/IUL-Calculater-landing/agent-os.html`
  — or just double-click `agent-os.html` on your computer. No server, no monthly fee.
- Go to **Settings** inside the app and enter your name, phone, and booking/calculator
  link — every script and template fills in automatically.
- **Your data lives only in that browser** (nothing is uploaded anywhere). Use
  **Settings → Export backup** regularly, and use the same browser/device to keep your data.
- **AI Assistant (optional):** create an API key at
  [platform.claude.com](https://platform.claude.com/), paste it in the app, and it
  will draft personalized follow-up texts/emails, revive cold leads, and coach you
  through objections using each lead's notes. You pay Anthropic per use — typically
  well under a cent per draft.

### What it automates

- Adding a lead (or moving them to a new pipeline stage) auto-schedules a proven
  follow-up cadence — e.g. new leads get day 0/1/3/7/14/30 touches; new clients get
  a delivery call, 30-day referral ask, 90-day check-in, and anniversary review.
- The **Follow-ups** view is your daily call list: tap **Call** or **Text** and it
  opens your phone/messages app with the template pre-filled and logged to the lead.

### What it doesn't do (and how the paid platforms do it)

Auto-sending texts/voicemail drops requires a paid SMS provider (Twilio + A2P
registration) and carries TCPA compliance obligations. Agent OS keeps you in
control: it queues the work and pre-fills the message, and you hit send.

A single-file landing page (`index.html`) with a live IUL-style growth calculator.
Full results are gated behind a name / email / phone form. Each submission is
emailed to **jessb4851@gmail.com** via [FormSubmit](https://formsubmit.co) —
no backend or account needed.

## Go live (free, ~2 minutes)

1. In this GitHub repo, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select this branch and the **/ (root)** folder, then **Save**.
4. Your page will be live at `https://jessb4851-hub.github.io/IUL-Calculater-landing/` within a minute or two.

## Activate lead emails (one time)

The **first** form submission triggers a confirmation email from FormSubmit to
jessb4851@gmail.com. Open it and click **Activate** — after that, every lead
(name, email, phone, plus their calculator inputs) lands in your inbox.

Tip: submit the form yourself once right after going live to trigger activation.

## Customize

- **Booking link:** search `index.html` for `mailto:jessb4851@gmail.com` and
  replace both links with your Calendly/booking URL when you have one.
- **Rate assumptions:** in the `<script>` block, `RATE = 0.065` (illustrative
  growth) and `TAX = 0.24` (tax drag on the comparison account).
- **Colors:** edit the CSS variables at the top of the `<style>` block.
