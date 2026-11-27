# Prospect Desk implementation notes

## Existing data

The standalone app uses browser-local `ss_prospectdesk_crm_v2`. Version 2 JSON backups contain prospects, batches, activity, settings, and active record IDs. Prospects store the 13 workbook fields alongside a stable ID, status, freight fit, time zone, batch IDs, and cached last-touch metadata. Activity uses prospect IDs with timestamp, channel, outcome, notes, and optional batch ID. Batches retain date, industry, stage, and planning target.

The main entry point previously substituted today's date for blank workbook dates and skipped existing companies entirely. The dated-call variant and newer `index (1).html` add import previews, existing record updates, historical call events, and same-day deduplication. The older clean variant retains the earlier import path. The redesign will carry forward date-aware import and preserve existing manual events.

Workbook identity starts with normalized company and location. Known separate locations remain separate even with shared websites, switchboards, or inboxes. Phone, email, and domain can resolve a unique same-name record when a location is missing. Shared details appear in import review so the operator can check the proposed records before applying the workbook.

## Interactions

Companies opens first. Saved views and filters narrow the table. Contact and remarks edit in place. Checked company IDs can be assigned to an existing batch. The right drawer keeps the table mounted and shows editable properties, freight requirements, quote actions, and actual events. J/K move through results, X selects, E opens call logging, R opens a manual response or follow-up, and Ctrl/Cmd+K focuses company search.

The Call Desk keeps its filtered queue, local time, dialing and outcome controls. Logging uses the chosen follow-up and advances the queue. DNC companies stay out of calling. Batch targets and two or three daily industries guide planning. Insights distinguish call events, companies called, unknown imported outcomes, and recorded quotes.

## Planned files

Update `index.html` as the standalone entry point using the newer variant's compatible import and backup paths. Keep reference variants intact. Exercise the real entry point in an isolated browser profile with synthetic freight records and an actual XLSX workbook.

## Compatibility details

The selected Companies view is stored in version 2 settings. Freight requirements and the latest explicit quote stage are optional prospect fields. Notes, follow-up scheduling, and quote updates use the existing activity array. Older backups load with these fields absent. Both workbook export formats retain the original header order and place the latest recorded call date in `Date`. Workbook history is retained in the JSON backup and activity export.

The importer uses U.S. Eastern calendar days for call deduplication and supports the 1900 and 1904 workbook date systems. An existing manual call takes precedence over an imported unknown outcome on the same company and day. Call-to-quote conversion counts companies with a logged quote event at or after a call in the selected reporting period.
