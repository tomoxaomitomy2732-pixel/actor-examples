# SEO report samples and n8n workflows

Inspect real report excerpts or try an n8n workflow with sample data before connecting an Apify account. I maintain the linked Actors and may earn from paid runs. Reading these samples and using demo mode makes no Apify requests.

## Preview a spreadsheet or copy a small input

The CSV links open on GitHub without running an Actor. To try a live check, open a JSON example, copy its contents into the linked Actor’s JSON input and review the current price before starting. Amounts below assume successful events at the listed rates, as of December 23, 2026.

| Task | Example input | CSV preview or first step | Example event cost |
| --- | --- | --- | --- |
| [Find missing topics](https://apify.com/shui000/seo-geo-content-gap-analyzer) | [One page and two rivals](quick-start/headings.json) | [Headings with source links](quick-start/headings.csv) | $0.035 |
| [Compare page templates](https://apify.com/shui000/seo-pseo-architecture-template-mapper) | [Two domains and four samples](quick-start/templates.json) | [URL patterns](quick-start/templates.csv) | $0.06 |
| [Review possible overlap](https://apify.com/shui000/seo-cannibalization-content-decay-auditor) | [Eight pages](quick-start/overlap.json) | [Pairs and page actions](quick-start/overlap.csv) | $0.062 |
| [Monitor hiring](https://apify.com/shui000/ats-hiring-monitor) | [One board](quick-start/hiring.json) | Save the first baseline, then check the same watchlist for edits. | $0.03 per check |
| [Track Shopify stock](https://apify.com/shui000/shopify-price-monitor) | [Three products](quick-start/products.json) | Compare variant IDs on repeat runs. The feed order can change. | $0.012 for three products |
| [Qualify a website](https://apify.com/shui000/website-lead-qualifier) | [One site and two terms](quick-start/company.json) | Verify the source of a contact and review matched terms. | $0.008 per site |

CSV excerpts come from local runs of the same analysis code. The template preview omits long H2 text. Live results can change. Repeat checks for jobs and products also incur event charges when nothing changes. An analyzed site counts even if no contact is found.

## Choose an SEO report

| Question | Example from a saved run | Files |
| --- | --- | --- |
| [Which topics are missing from my page?](https://apify.com/shui000/seo-geo-content-gap-analyzer) | Two of three competitors used headings about on-page SEO. Inspect the linked sources to check context. | [Input](content_gap-input.json) · [Result](content_gap-result.json) |
| [Which pages might compete for the same searches?](https://apify.com/shui000/seo-cannibalization-content-decay-auditor) | Three possible overlaps across 15 pages. None triggered a merge recommendation. | [Input](content_audit-input.json) · [Result](content_audit-result.json) |
| [Which templates repeat across competitor sites?](https://apify.com/shui000/seo-pseo-architecture-template-mapper) | 3,000 URLs, 21 groups and 12 page samples. One how-to pattern covered 78 URLs. | [Input](pseo_architecture-input.json) · [Result](pseo_architecture-result.json) |

Open an input file, copy the JSON into the corresponding Actor and check the Pricing tab before starting. Results are excerpts from earlier runs. Live websites change. The scores are editorial signals and cannot establish actual ranking or traffic changes.

## Compare public job feeds without an API key

[Open the direct job monitor and walkthrough](direct-job-monitor/). Try a two-day comparison with the native Compare Datasets node. It labels new listings, edited roles and missing jobs. You can export a CSV without setting up email.

For live data it reads one small Greenhouse board, one US Lever board and one Ashby board. Test connectivity from your n8n host before publishing. The demo and recorded-response tests passed locally. Direct access depends on your network and the public endpoints.

## Three n8n demos with optional Apify inputs

Download the workflow JSON using the raw file button on GitHub. In n8n choose **Import from File** and run **Preview manually** with demo enabled. Open the Binary tab on each CSV node to see the results. You can leave the workflow inactive.

| Download | Try changing one setting | Live data source |
| --- | --- | --- |
| [Job shortlist](job-shortlist.json) | Remove Boston from the locations. The edited role drops out of the shortlist. Check the coverage table to see which board supplied no rows. | [Greenhouse, Lever and Ashby](https://apify.com/shui000/ats-hiring-monitor) |
| [Variant alerts](shopify-alerts.json) | Turn off restock alerts. Only the qualifying price drop remains. | [Shopify](https://apify.com/shui000/shopify-price-monitor) |
| [Company research](company-queues.json) | Turn off the direct contact requirement. A company with a documented contact page moves to the shortlist. | [Company websites](https://apify.com/shui000/website-lead-qualifier) |

These are independent community examples. The workflow files use fictional demo data. Do not upload personal credentials to a repository.

## Job shortlist
Six sample postings produce three updates and a coverage report for three boards. One board has no rows on purpose. Try removing Boston from the location filter. A job that moves from Denver to Boston will no longer qualify. With live data, compare coverage before interpreting a quiet day. Keep the same watchlist for repeat checks. If you change search preferences and want a fresh baseline, use a new watchlist.

## Shopify alerts
Six sample variants produce a snapshot and two alerts. Turn off alertRestocks to keep only the price drop. For live data, keep changesOnly false and use a separate watchlist per monitor. The snapshot is per execution. Save the CSV if you need an archive.

## Company queues
Five sample records yield four domains. One goes to the shortlist and three need research. Turn off requireDirect to admit the verified contact link. Match percentage measures keyword coverage. Review the evidence manually before using it. The workflow sends no messages.

## Live mode
Edit the input fields described on the canvas. In the HTTP Request node create a Header Auth credential. Use Authorization as the name and Bearer followed by a space and your token as the value. Never paste secrets into workflow JSON. Turn demo off and run manually. Live Apify checks can use credits even with no alerts. The event caps are $0.09 for jobs, $0.04 for Shopify and $0.05 for company research. Check the run summary for missing inputs and partial results. I maintain these Actors and may earn from paid use.

Email nodes are disabled. Set SMTP and your own addresses before enabling them. Job and Shopify digests show up to 30 entries. Check your timezone and balance before publishing daily workflows. Company research runs manually.
