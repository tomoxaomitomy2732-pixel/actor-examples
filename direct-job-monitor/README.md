# Compare daily job board changes with n8n

[Download the workflow](job-board-comparison.json) and import it from a file. This version calls three public job feeds directly. It uses no Apify or Google credentials. Your n8n hosting and mail provider may have costs.

## Preview a two-day comparison

1. Keep demo enabled in **Choose boards**. Run **Test manually**.
2. Inspect the four outputs of **Compare by board and job ID**. The previous snapshot goes to input A and the current feed goes to input B.

| Output | Sample result | Next step |
| --- | --- | --- |
| In A only | UX writer missing | Check the original link before marking it closed. |
| Same | Two unchanged listings | Skip the notification. |
| Different | Data analyst moved from London to Remote | Review the values in the details column. |
| In B only | Designer in Rome | Open the new listing. |

3. Open **Role changes**, select **Binary** and download the three-row CSV.
4. Set **titleContains** to `analyst` and run again. Only the location change remains. Clear the filter for all titles.

## Connect the feeds

Enter one organization slug per provider in **Choose boards**. Use the employer name from the public board URL. The examples are `greenhouse`, `includedhealth` and `ashby`. Set demo to false, run manually and inspect **Current roles**. Use only boards you have permission to access.

Each board must supply at least one role. The US Lever feed must have fewer than 100 listings and the combined snapshot is limited to 500 roles. Network failures retry once. A failed request, detected partial Greenhouse response, empty board or duplicate job key stops comparison. Check the failed node and the board URL.

## Start a daily watch

Verify the local timezone and the 09:00 schedule. Configure the optional SMTP node with your own credentials and both addresses before enabling email. Leave the node disabled for CSV only. Check that demo is off before publishing.

The workflow uses n8n workflow static data for small snapshots. Manual previews do not save a baseline. The first successful production schedule stores the baseline silently. Later successful runs compare title, location and URL. A change of board slugs starts a fresh baseline. Avoid overlapping executions.

A missing listing may reflect a temporary feed change. Verify it before acting. The CSV contains all matching changes and the optional digest shows up to 30. Quiet runs generate neither. A failed delivery may cause the next run to repeat changes.
