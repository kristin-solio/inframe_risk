Daniel — all your notes are implemented and live on staging:
https://inframe-risk-contractor-insurance.onrender.com

Running through them in your order.

*Main LP*

• Hero lead now reads: "We analyze your subcontractors' certificates and the policies behind them, and compare both to your owner contracts and subcontracts, so gaps surface before a claim or a held payment does." Close to your version, reordered so it parses cleanly.
• "What changes in the first weeks, not the first year." → "Clients often see changes in the first few weeks, not at the end of the first year." Went with your third option because that section is the case studies. Your shorter "We get to work immediately, not just at renewal" is punchier if you'd rather have force than specificity. Easy swap.
• "Send us your contracts, your subcontracts from one project…" → "Send us contracts and subcontracts from one project, and your current policies."
• "We read both" → "We analyze both, against each other." I took "analyze" through the meta descriptions too, so the search snippets match the page.
• "a national licensed" → "a nationally licensed."

*Subcontractor LP*

• Hero lead now reads: "We analyze your contracts with general contractors against the actual policies behind your certificates, so a gap never becomes the reason a job waits or a payment stalls."
• Trades strip: all chips are one colour now. Worth knowing what it was — the red marked the trade the ad clicked through on, so an electrical ad highlighted Electrical. Your read on self-selection is right and it's gone, and the H1 and page title still swap per trade, so the personalisation is intact, just no longer visible.
• Same headline, step and licensing changes as above.

*Builder's Risk*

• "And not just any policy." → "It cannot be just any policy." You were right that it referred to nothing. It sits in a separate column from the headline it was continuing, so the connection broke on screen.
• Box 01 is cut to: "Hard-cost limits where the loan is underwritten to completed value. Additional insured where mortgagee and loss payee are required. No soft costs, where interest carry and lost rent are the exposure." I kept the mortgagee/loss payee distinction rather than collapsing it, since that's the actual failure mode. Worth a second pair of eyes on the accuracy.
• Box 04 trimmed to match, so all four boxes now sit within a line of each other.
• "We read the loan documents" and "We read your project documents" both move to "analyze."

*The two layout ones were real bugs, not styling*

The drawing next to "Three steps" was rendering at 416x624 against a true 900x615, so it was stretched to roughly double height at every screen size. And the four boxes bottom-aligned their body copy, so with a mix of one- and two-line headings the text started at four different heights. Both fixed at the root rather than nudged.

*The quote box*

I cut the connection setup time, but most of that wait happens inside Fillout's iframe and nothing on our pages reaches it. I'm slimming the form itself now, which is where the rest of the gain is.

Take a look at staging and flag anything that didn't land the way you meant it. The headline and the Builder's Risk box 01 wording are the two I'd most want your call on.
