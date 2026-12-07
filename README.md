# Best Form Builder With Conditional Logic: What the Free Plans Actually Allow, What You Pay Once You Outgrow Them, and When Tally Is Enough

Conditional logic is on nearly every free plan now, so "does it have conditional logic" tells you almost nothing in 2026. The two numbers that decide whether a free plan survives real traffic are the monthly submission cap and the condition limit. Tally is the outlier on both: a November 2026 comparison of seven builders lists its free plan at unlimited submissions on a fair-use basis, with no cap on conditions, and its cheapest paid tier, Pro, at $29 a month.

Where it stops being the right answer is equally specific: approval chains, HIPAA-scoped data, or logic that has to live inside a WordPress install.

> **Quick pick:** Build your first branching form on Tally's free plan. It's the only tool in that comparison that meters neither submissions nor conditions, which means you can put it in front of real traffic before deciding whether to pay anything. 👉 [Start on Tally's free plan and check the current Pro price](https://tally.cello.so/WVJISjtLWDg)

## Tally's plans, and what actually changes between them

Two tiers are what the verified data covers: a free plan that already includes the full logic set, and Pro at $29 a month.

The free plan does jump to a page, show and hide, calculate, require, and redirect. That list is what several competitors reserve for paid tiers, and Tally ships it at $0 with no cap on how many conditions you stack.

| Plan | What you get | Price | Billing | Get started |
| --- | --- | --- | --- | --- |
| Free | Conditional logic with no cap on conditions: jump to page, show/hide, calculate, require, redirect. Unlimited submissions on a fair-use basis. | $0 | — | [Open a free Tally account](https://tally.cello.so/WVJISjtLWDg) |
| Pro | Cheapest paid tier. Takes over when the fair-use ceiling or free-tier limits become the constraint. | $29/month | Monthly | [Check Pro pricing before you upgrade](https://tally.cello.so/WVJISjtLWDg) |

Three things to confirm before you budget on those numbers:

- **"Fair use" has no published threshold.** No figure is attached to it anywhere I could verify. If you're planning a launch that could clear several thousand responses in a week, ask support what the actual ceiling is rather than assuming unlimited means unlimited.
- **Pro's feature list isn't documented in the comparison.** The $29 figure is verified; what sits behind the paywall beyond higher limits is not. Don't buy it for a specific feature without checking.
- **Annual pricing and refund terms are unverified.** The figures above are month-to-month from a November 2026 third-party comparison. Confirm currency, annual discount, and cancellation terms at checkout.

Tally's own pricing page is also the place to check whether any tier sits above Pro, since the comparison only covers the cheapest paid plan.

## The five things worth testing before you commit

Every builder claims conditional logic. These five capabilities are where the claims diverge, and each one maps to a decision you'll actually make.

**Jumps.** Sending someone from question 3 straight to question 7, or to a different ending page. This is what most people mean by branching, and it's the baseline.

**Show and hide.** A two-star rating triggers a "What went wrong?" field; a five-star rating doesn't. This is conditional logic with no branching involved, and it's the single biggest driver of form length.

**Calculations.** Score a lead, total an order, decide which ending to show. A design studio could add 10 points for a "Business" answer and 5 for a deadline inside three months, then send anyone at 15 points or above to a "Book a call" page instead of a generic thank-you. Tools that can't calculate can't do that.

**Hidden fields and URL parameters.** Pulling `utm_source` or an email address out of the URL and using it in a rule or a notification. If you're routing leads by ad campaign, this is the difference between knowing the source and guessing it. Tally's documented logic set covers jumps, show/hide, calculations, required fields, and redirects; URL-parameter capture isn't in that list, so test it explicitly if you need it.

**Plan and question limits.** A tool with excellent logic and a 10-response monthly cap is a demo, not a form. This is the item the feature tables bury.

## What the free tiers really allow

Free conditional logic is close to universal. Free capacity is not, and the spread is enormous.

| Tool | Logic on the free plan | Free ceiling | Cheapest paid tier |
| --- | --- | --- | --- |
| Onlyform | Jumps, show/hide, required, scores, prices, endings, hidden fields | 10 responses/month, 15 questions per form | Basic, $24.99/month, 750 responses |
| Typeform | Branching, scores, calculations | 10 responses/month | Basic, $39/month, 100 responses |
| Jotform | Show/hide, calculate, skip pages, change thank-you page and recipient | 5 forms, 100 submissions/month | Bronze, $39/month, 1,000 submissions |
| Tally | Jump, show/hide, calculate, require, redirect; no condition cap | Unlimited submissions (fair use) | Pro, $29/month |
| Fillout | Show/hide, page logic, custom endings, calculations | 1,000 responses/month | Starter, $15/month billed yearly, 2,000 responses |
| Google Forms | Go to a section based on an answer | Free | No paid form plan |
| Zoho Forms | Field, page and form rules; advanced rules need a paid plan | 3 forms, 500 submissions/month | Basic, $12/month, 10,000 submissions |

Read the third column as your real constraint. Ten responses a month covers a prototype and nothing else: a moderately busy enquiry form clears that before lunch on a Monday. Onlyform's 15-question cap also bites on anything longer than a short intake form, so its otherwise strong logic set has a length problem attached. Fillout's 1,000 responses is the most generous metered allowance in the group, and 1,000 is a genuinely usable number for a small business.

The scenario that makes this concrete is the one every studio runs into: one nine-question enquiry form sent to a freelancer with a $1,500 budget and to a 200-person company planning a redesign. Without logic, the freelancer gets asked about procurement process and the big company gets asked for a personal budget. Neither completes the form. With logic, each path sees five or six questions and the data arrives clean.

If free capacity is the thing you're optimising for, that decision is basically made: Tally's uncapped submissions and uncapped conditions are the widest free allowance in the comparison. 👉 [Build a form on Tally's free plan and see how the logic editor handles it](https://tally.cello.so/WVJISjtLWDg)

## Where Tally isn't the right call

Three situations pull you elsewhere, and none of them are about logic quality.

**You need approval workflows, document generation, or regulated-industry handling.** Formstack is built for that: multi-level approvals, document and e-signature tooling, and HIPAA-compliant packages. Its pricing is also the least stable in the comparisons, quoting $50 a month in one and $83 a month in another, so budget from the vendor's own page.

**Your site runs on WordPress and the form should live inside it.** WPForms includes Smart Conditional Logic on every paid tier at $49.50/year, and the logic reaches fields, sections, pages, payment fields, email notifications, and confirmation messages, with AND/OR rule matching. Gravity Forms at $59/year is developer-oriented with no free version at all. Formidable Forms at $39.50/year is the pick when the form is mostly a calculator, and it takes Stripe payments even on the free tier.

**You're mapping genuinely complicated branches.** Typeform's logic is shallower than the rest, but its visual mapping of complex branching is the best of the group. If three people edit the same form and the paths keep breaking, that visual matters more than the action list.

## Two things the comparison tables leave out

**Conditional logic doesn't slow forms down.** Rules are evaluated in the browser with JavaScript, no server round-trip per answer. The only time you'd notice lag is a form with hundreds of fields and dozens of overlapping rules, which almost nobody builds. Don't pick a tool to solve a performance problem you don't have.

**Google Forms is more limited than "it has conditional logic" suggests.** It does exactly one thing: "go to section based on answer," available on multiple-choice and dropdown questions. That's fine for skipping questions 3 through 5 when someone answers "Business." It cannot hide individual questions inside a section, calculate a score, or route payments. For a two-section skip it's free and adequate; for a nine-question enquiry form with scoring, it isn't close.

## Why the prices in these roundups don't match

If you cross-check three comparisons, you'll find Jotform at both $34 and $39 a month, Typeform at $29 and $39, Formstack at $50 and $83, and Zoho Forms at $10 and $12. The gap comes from a mix of monthly versus annual billing, plans being renamed, and articles that were accurate two years ago and never updated.

This article uses the most recent set, from November 2026, which is why Jotform shows $39 and Typeform $39 rather than the lower figures circulating elsewhere. Where an older article and a newer one disagreed and neither could be confirmed, the number is left out.

For Tally specifically, $29 a month for Pro is the only paid figure available, and it comes from a competing vendor's comparison, so treat it as a starting point: 👉 [confirm the current Pro price on Tally's pricing page](https://tally.cello.so/WVJISjtLWDg) before you set a budget.

## Which one to pick

- **You only need to skip a section or two.** Google Forms, free, done. Don't pay for logic you won't use.
- **The free plan has to handle real traffic and several rules.** Tally's free tier, because submissions and conditions are both uncapped.
- **You need calculations, payments, and different ending pages in one flow.** Tally Pro, or Paperform if you also want conditional automated emails and real-time pricing that applies discounts and fees as the total changes.
- **The form lives inside WordPress.** WPForms for the widest logic coverage at $49.50/year, Formidable for calculation-heavy forms at $39.50/year, Gravity Forms if you're a developer who wants hooks.
- **Approvals, documents, or HIPAA.** Formstack.
- **Complex branching that several people have to maintain visually.** Typeform.

Two things to check before you enter a card number: whether the free ceiling covers your busiest month rather than your average one, and whether going over the cap bills per extra response or forces an outright upgrade. The second one is where a $15 plan turns into a $90 invoice.

If you'd rather test the logic first and decide about money later, the free tier is the cheapest possible experiment. 👉 [Open Tally and build a conditional form without a card](https://tally.cello.so/WVJISjtLWDg)
