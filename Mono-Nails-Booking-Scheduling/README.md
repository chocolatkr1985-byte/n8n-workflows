# Mono Nails — n8n Booking & Scheduling Exercises

A set of learning workflows created for a nail salon use case.

## 1. Booking form

The booking workflow collects client details through an n8n Form and stores each submission in an n8n Data Table.

### Flow

`On form submission → Edit Fields → Insert row`

### Form fields

- Client name
- Phone
- Service (dropdown)
- Master (dropdown)
- Appointment date (date)

The **Edit Fields** node calculates `days_left` from the selected appointment date. The **Insert row** node stores the submitted details and calculated value in the `mono_nails_bookings` Data Table.

### Setup after import

The JSON is a sanitized portfolio copy. Before running it in your own n8n instance:

1. Import `Mono_Nails_Booking.json`.
2. Select or create your own Data Table.
3. Replace the `YOUR_N8N_DATA_TABLE_ID` placeholder by selecting the table in the Insert row node.
4. Check the form fields and column mappings.
5. Test the form before publishing.

The workflow is inactive by default. It contains no live client submissions or instance-specific IDs.

## 2. Daily schedule trigger

`Mono_Nails_Daily_Schedule.json` contains a standalone Schedule Trigger configured for 09:00 in the `Europe/Kyiv` timezone.

**Learning example only:** this file currently contains only the trigger node and has no downstream actions. It demonstrates scheduling, not a complete reminder automation.

## Tools

- n8n Forms
- n8n Data Tables
- Edit Fields
- Schedule Trigger

## Security

These files are sanitized portfolio examples. They do not include credentials, client test submissions, live Data Table IDs, workflow IDs, or instance identifiers. Configure your own resources after import.
