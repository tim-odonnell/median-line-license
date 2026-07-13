# The Median Line License

**A software license that is free until you're doing better than half of
your neighbors — and can never, by design, pull you back below that line.**

> Use this software freely while you are getting started. Once it has
> genuinely helped you rise above the median income of the place you live,
> contribute a small share of what it helped you earn — and never so much
> that paying would pull you back below that line.

📄 **[Read the full license → MEDIAN-LINE-LICENSE.md](MEDIAN-LINE-LICENSE.md)**

**Status: Draft v0.3 — open for public comment.** Not yet attorney-reviewed.
This repository exists to collect criticism before legal review, not after.

---

## How it works, in sixty seconds

Every year, two numbers decide everything:

1. **The Threshold Test.** Compare the adjusted gross income on your tax
   return against the **median household income of the ZIP code you live
   in** (U.S. Census ACS data — a two-minute lookup). At or below the
   median: **you owe nothing**, no matter how much revenue the software
   generated for you. Full stop.

2. **The Contribution.** Above the median, you owe the **lesser** of:
   - **2% of the revenue the software helped you earn**, and
   - **10% of the amount your income exceeds your local median.**

That "lesser of" is the invention. The second term caps the first, which
means the obligation phases in smoothly from zero — there is no cliff at
the threshold, and **paying can never push you below your local median**.
It is mathematically impossible for this license to take from someone what
it promised to protect.

*Example: your ZIP's median is $68,400 and you earned $79,000, with $85,000
in software-attributable revenue. 2% of revenue would be $1,700, but 10% of
your $10,600 excess is $1,060 — so you owe $1,060, and you remain above
your local median after paying.*

## Why the median?

Because it is **local** and it is **alive**. A flat threshold (Unreal's
$1M, PolyForm's revenue caps) means the same thing in rural Mississippi and
Manhattan, which is to say it means something different everywhere. The
local median self-adjusts: in a recession the line falls and more people
qualify for free use; in a boom it rises with everyone's fortunes. The
license scales itself, in good times and in bad.

## What makes it different

- **Locally-indexed threshold** — measured against your actual neighbors,
  not a global number.
- **The never-below-the-line guarantee** — a hard mathematical cap, not a
  promise.
- **Total privacy** — no reporting, no audits, no proof of income, ever.
  You self-assess and pay a number. Trust is the enforcement mechanism,
  deliberately.
- **Rule of Lenity** — every ambiguity resolves in the licensee's favor.
- **A ghost clause** — if the licensor dies or disappears, you donate to a
  charity of your choice or the obligation is waived. Software must not
  become a debt to a ghost.
- **A stacking cap** — using ten MLL-licensed tools can never cost more
  than the cap applied once. The ecosystem keeps the promise collectively.

## Prior art, credited honestly

Every component has a proven relative; the combination appears to be new:

- **Unreal Engine's threshold royalty** (5% above $1M) — the ancestor of
  "free until you succeed."
- **The shareware / careware honor tradition** — trust-based payment with
  charity fallbacks.
- **Income share agreements** — percentage-of-income above a floor, capped.
- **Business Source License** — the fill-in-the-parameters template model
  that lets a license spread as a standard.
- **Bruce Perens' Post-Open proposal** — free for individuals, flat-rate
  revenue share for large companies, centrally administered.

None of these index the threshold to the licensee's local median, none
guarantee the payment can't push you below the threshold, and none pair an
income trigger with zero disclosure.

## How to comment

Open a **GitHub Issue** on this repository. All perspectives are wanted,
and three especially:

- **Attorneys** — [Appendix A of the license](MEDIAN-LINE-LICENSE.md#appendix-a--open-questions-for-legal-review)
  is a standing brief of the eight open legal questions. Answers, corrections,
  and "this clause fails because..." are the most valuable thing you can give.
- **Developers** — would you adopt this for your project? What stops you?
- **Economists / data folks** — is ACS B19013 at ZCTA level the right
  index? What breaks at the edges?

Pull requests against the license text are welcome. Argue in the diff.

## Adopting it today

You may — Section 13 dedicates the license text to the public domain
(CC0), and Section 12 explains how: copy the license, fill in the
Parameters block with your project, contact, and chosen rates. But know
what you're adopting: **an honest draft**, unreviewed by counsel, running
on good faith. It already ships with a real production tool, whose author
wrote it because he'd rather go bankrupt than make money off people who
cannot afford to pay — and would rather collect less than ever collect
unjustly.

## License

The license text and everything in this repository is dedicated to the
public domain under [CC0 1.0 Universal](LICENSE). Take it. Improve it.
Publish your version openly so others can benefit.
