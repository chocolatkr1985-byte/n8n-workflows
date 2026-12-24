# Mono Nails — Booking & Scheduling (n8n)

A learning portfolio project based on a nail salon booking workflow.

## Booking workflow

`On form submission → Edit Fields → Edit Fields1 → Insert row`

- **On form submission** — collects client name, phone, service, master, and appointment date.
- **Edit Fields** — calculates `days_left` from the selected appointment date.
- **Edit Fields1** — prepares a general reminder and a personalized reminder text.
- **Insert row** — saves the booking fields and `days_left` to the `mono_nails_bookings` Data Table.

The current workflow prepares reminder text fields; it does not send messages because no messaging node is included in this workflow.

## Data table

The table stores:
- `client_name`
- `phone`
- `service`
- `master`
- `appointment_date`
- `days_left`

## Daily schedule example

`Mono_Nails_Daily_Schedule.json` is a separate learning example containing a Schedule Trigger configured for 09:00 in `Europe/Kyiv`. It currently has no downstream action nodes.

## Import notes

The JSON files are sanitized portfolio copies. The Booking workflow is inactive by default. After importing it into your own n8n instance:
1. Select or create your own Data Table in the **Insert row** node.
2. Check the field mappings.
3. Test the form before publishing.

## Privacy

Execution samples, test submissions, instance-specific IDs, and the live Data Table identifier have been removed or replaced. No credentials are included.
