# Quote and Follow-up Desk (demo)

A demo workflow for **AI Ops Workshops**. It is built for a **fictional** veteran-owned shop, *Porchlight Marmot Handyman & Haul*, in the Treasure Valley. Every name, price, and request here is made up.

**What it does:** A job request goes in (email, voicemail, web form, or text). Out comes:
1. A drafted quote with line items, totals, and assumptions
2. A drafted follow-up email to send 2–3 days later
3. One row for the quote tracker

Claude only drafts. The owner reviews and sends everything. It runs in Claude Pro with no API keys and no paid add-ons.

## What's in this folder
| File | What it is |
|---|---|
| README.md | This guide |
| SKILL.md | The instructions Claude follows |
| PROJECT_INSTRUCTIONS.md | Short text to paste into a Claude Project |
| business-profile.md | The fictional shop: services, rates, travel zones, tone, sign-off rule |
| price-sheet.csv | Made-up prices |
| tracker-template.csv | Empty tracker (headers only) |
| tracker-sample-rows.csv | Tracker filled with all 8 sample requests |
| sample-requests/ | 8 made-up job requests (01–08) |
| examples/ | Finished outputs for samples 01, 02, and 04 |
| quote-desk/ | The skill folder (SKILL.md plus the 3 reference files) |

## 10-minute setup in Claude

Pick **one** of these. The Project way is the simplest for a live demo.

### Option A: Claude Project (about 5 minutes)
1. In Claude, open **Projects** and create a new project named **Quote Desk Demo**.
2. Open the project's instructions and paste in everything below the line in PROJECT_INSTRUCTIONS.md.
3. Add these files to the project's knowledge: SKILL.md, business-profile.md, price-sheet.csv, tracker-template.csv.
4. Start a new chat in the project.
5. Paste in a sample request, for example sample-requests/01-email-tv-and-bookshelves.md, and send it.

### Option B: Claude Skill (about 10 minutes)
1. In Claude, go to **Settings > Capabilities** and make sure **Code execution and file creation** is on. (In the newer Settings layout it may be called **Create and edit files**.)
2. Open **Plugins** in the sidebar (or claude.ai/plugins). If you see **Customize** instead, go to **Customize > Skills**.
3. Click **Add** (or **+**), choose **Upload plugin** (or **Upload a skill**), and zip the quote-desk folder and upload that zip.
4. Make sure the skill is turned on.
5. Start a new chat and type: *Use the quote-desk skill on this request:* then paste a sample request.

### Option C: Claude Code
1. Copy the **quote-desk** folder into your project's **.claude/skills/** folder, so you have .claude/skills/quote-desk/SKILL.md.
2. Start Claude Code in that project.
3. Ask: *Use the quote-desk skill on sample-requests/03-webform-fence-repair.md.*

## 3-minute demo script (for screen recording)

**Before you start:** Open the Claude Project (or a chat with the skill on) and a tracker sheet made from tracker-template.csv side by side. Have samples 01 and 04 copied and ready to paste.

| Time | Show | Say |
|---|---|---|
| 0:00–0:20 | The shop profile or a title slide | "This is a made-up veteran-owned handyman and hauling shop. Every week, requests come in by email, voicemail, web form, and text, and quotes and follow-ups eat up the evenings." |
| 0:20–1:10 | Paste sample 01 (Marisol's email) and send | "Here's a normal email. Watch: Claude drafts the quote from the shop's own price sheet, with line items and assumptions." Scroll through the quote, the reply, and the follow-up. "It even writes the follow-up for three days later, so leads don't slip." |
| 1:10–1:40 | Highlight the tracker row, then switch to the tracker sheet | "And it gives one row for the tracker: customer, job, total, status, and follow-up date." |
| 1:40–2:20 | Go back to Claude, paste sample 04 (Casey's vague text) | "Now a vague text: 'a bunch of things.' A good assistant doesn't guess a price. It asks a few friendly questions and marks the lead as 'Needs info.'" |
| 2:20–3:00 | Show the examples folder or the tracker | "Claude drafts, and the owner approves before anything goes out. In a workshop, we build this for your business, with your services, your prices, and your voice, and your team leaves with it working." |

**Tip:** Mention once that all data in the demo is made up. It answers the "is my data safe?" question before anyone asks.

## Try these next
- Sample 07 shows the $150 visit minimum kicking in on a small job.
- Sample 08 asks for an electrical panel upgrade, which the shop doesn't do. Claude declines that part kindly and quotes only the sticking door.
- Change a price in price-sheet.csv and rerun a sample to show how easy it is to keep up to date.

## Safety notes
- Made-up data only. Don't paste real customer details into a demo.
- Nothing here sends email or contacts anyone.

## Tracker
Claude gives you the tracker row as one CSV line. Paste it into the next empty row of a sheet made from tracker-template.csv, or keep it in tracker-sample-rows.csv.
