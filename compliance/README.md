# Compliance records

Internal UK GDPR records for the RTMP Web Player (stream.rossmackenzie.co.uk).
They're kept here, not in the public `rtmpwebplayer` repo, because they're for
the operator and the ICO on request, not for the public.

Open each file in a browser.

| File | What it is | Status |
|---|---|---|
| `uk-gdpr-check.html` | The UK GDPR check: findings and what's been ticked off | Working list |
| `legitimate-interests-assessment.html` | Full legitimate interests assessment (Art. 6(1)(f)) for viewer statistics, Signed Tokens access checks and watermarks | Signed 10 December 2026; each club agrees to it when it joins; review December 2027 |
| `record-of-processing.html` | Record of processing activities (Art. 30) | Final; add the ICO number when it arrives |
| `data-processing-agreement-template.html` | Full data processing agreement (Art. 28), for organisations with members-only streams (clubs) | Agreed; sign with each organisation and keep signed copies in `signed/` |
| `legitimate-interests-assessment-shorter.html` | Shorter assessment: viewer statistics only, for organisations without members-only streams (such as Smithton Church) | Prepared 10 December 2026; for each such organisation to sign |
| `data-processing-agreement-shorter.html` | Shorter agreement for organisations without members-only streams (such as Smithton Church) | For each such organisation to sign |

The public policies (privacy policy, deleting your data) live in the main repo
under `backend/src/public/`.

## Word and PDF copies

`word/` and `pdf/` hold a copy of every document, including the two public
policies (as they'll read once dev goes live). The HTML files are the
originals: when one changes, the Word and PDF copies need making again.
