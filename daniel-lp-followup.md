Daniel — all your notes are implemented and live on staging:
https://inframe-risk-contractor-insurance.onrender.com

Two of them turned out to be real bugs rather than styling preferences. The drawing next to "Three steps" was rendering at 416x624 against a true 900x615, so it was stretched to roughly double height at every screen size. And the four boxes bottom-aligned their body copy, so with a mix of one- and two-line headings the text started at four different heights. Both fixed at the root.

On the quote box: I cut the connection setup time, but most of that wait happens inside Fillout's iframe and nothing on our pages can reach it. I'm slimming the form itself now, which is where the remaining gains are.

*Two things surfaced while I was in there that block go-live.* Both cost more than load time does:

*1. Four live URLs disappear when we promote this.* `/contractor-insurance`, `/counterparty-compliance`, `/broker` and `/trade` are live today and gone on the new build, and subcontractor has moved to `/subcontractor-insurance`. If the Ads final URLs still point at the old paths, those ads 404 the moment we merge. Can you confirm which campaigns point where, and whether counterparty-compliance is retired as a campaign or only as a page? We'll either redirect or update the final URLs.

*2. No Google Ads conversion tag on any page.* The thank-you pages load GTM and nothing else, and nobody has confirmed how Fillout signals a completed submission back to the page. Has a test lead ever landed as a conversion in Ads? If not, Smart Bidding has been optimising blind and that's the bigger spend problem.

Separately, every page still carries `noindex`. It went on because the copy was unapproved. Confirm the copy is signed off and it comes off.

Four quick calls I made that need your eye:

• *Headline* — went with "Clients often see changes in the first few weeks, not at the end of the first year." Your shorter "We get to work immediately, not just at renewal" is punchier if you'd rather have force than specificity.
• *Main LP lead* — now reads "We analyze your subcontractors' certificates and the policies behind them, and compare both to your owner contracts and subcontracts." Confirm that's the meaning you intended.
• *Builder's Risk* — "And not just any policy" now reads "It cannot be just any policy." You were right that it referred to nothing; it sits in a separate column from the headline it was continuing.
• *Builder's Risk box 01* — shortened, but I kept the mortgagee/loss payee distinction rather than collapsing it, since that's the actual failure mode. Worth a second pair of eyes on the accuracy.

One heads up on the trades strip: the red chip wasn't decorative, it marked the trade the ad clicked through on. It's gone per your note, and the H1 and page title still swap per trade, so the personalisation is intact, just no longer visible.

Can you come back on the URL map by [day]? That's the one holding up the merge.
