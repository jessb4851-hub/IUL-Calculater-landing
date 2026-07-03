# Tax-Free Wealth (IUL) Calculator — Lead-Gen Landing Page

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
