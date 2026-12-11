# Wes Norwood Insurance Agency Reporting Site

Static client reporting site for Wes Norwood Insurance Agency LLC (GOAL account #777), deployed on Vercel.

- `index.html`: story-first hub. Headline result, spend-to-policies strip, three findings and next steps, then the Campaign Reports and Website & Research report links
- `Wes-Norwood-*-Since-Launch-11-16-26.html`: Campaign Overview, Auto and Home reports, Feb 10 through Nov 16, 2026
- `Wes-Norwood-Monthly-Sales-by-Source-11-16-26.html`: leads, spend, quotes and sales by month, source and ad channel
- `Wes-Norwood-Source-ZIP-Sales-11-16-26.html` and `Wes-Norwood-ZIP-Sales-11-16-26.csv`: quotes and sales by source, ad channel, county and ZIP
- `Wes-Norwood-Inbound-Call-Review-11-16-26.html`: inbound calls, Feb 10 to Nov 16, 2026
- `Wes-Norwood-SEO-Audit-10-19-26.html`, `Wes-Norwood-TX-*`: website audit and Texas research (Oct 19, 2026)
- `vercel.json`: clean URLs, security headers, noindex, and redirects from the 11-02-26 and 11-03-26 report URLs to the current ones

No build step. Push to `main` and Vercel redeploys.
