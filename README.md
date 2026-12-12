# Gym Member Win-back

**For gyms and studios.** Members rarely cancel the day they stop coming. They stop coming, then cancel a month later. This workflow catches the gap: every morning it finds active members who have not checked in for 14+ days and sends each a short, personal note from their coach with one offer.

## Example (test run, 12 Dec 2026)

Four members in the sheet. One note went out:

| Member | Last visit | Result |
|---|---|---|
| Priya, 6am strength | 22 days ago | **Note sent** |
| Marco | 3 days ago | Skipped, still coming |
| Jen | 72 days ago | Skipped, already got a note 11 days ago |
| Ravi | | Skipped, cancelled |

> Hey Priya, Sam from Northside Strength here. Noticed you haven't been in for the 6am strength class lately. If you want to come in for a free 30-minute session to map out your next 4 weeks, just book here: (your link)
>
> - Sam, Northside Strength

## How it works

```
Every day 10am ─► Gym Settings ─► Read members sheet ─► Pick who stopped coming ─► AI writes the note ─► Send ─► Stamp the sheet
```

- Newest drop-offs first (easiest to win back), capped per day.
- `winback_sent_at` is stamped after each send, so nobody gets two notes inside the cooldown.
- No guilt, no "we miss you", no discounts unless you set one as the offer.

## Members sheet

One tab called `Members` with these columns:

`member_id, first_name, email, plan, last_visit (YYYY-MM-DD), status, usual_class, winback_sent_at`

Export it from your gym software weekly, or point the sheet at your software's export.

## Set up

1. In n8n: **Import from file** → `workflow.json`.
2. Edit **Gym Settings**: gym name, coach name, offer, booking link, days away (14), cooldown (30), daily cap (25).
3. Pick your sheet in both Google Sheets nodes, connect Gmail and an OpenAI key.
4. **Run Now** once, check the notes, then activate.

---

Built by [Vibhor Naryani](https://github.com/vibhornaryani), GTM Engineer. [Book 15 minutes](https://cal.com/vibhornaryani/15min).
