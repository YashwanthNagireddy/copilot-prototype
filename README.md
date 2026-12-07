Lead Reply Copilot: an approval-first AI assistant for real estate agents

A clickable prototype built for the Simpo.ai AI Native Product Manager (High Ownership Intern) assignment, Option 1: The Agentic Copilot.

Live demo: https://yashwanthnagireddy.github.io/copilot-prototype/ (after you enable GitHub Pages; see "Deploy" below)
Demo video (2 min): add your Loom link
PRD & Prototype Pack (3 pages): PRD-Prototype-Pack.pdf

1. The problem

A real estate agency receives enquiries on WhatsApp and email. Before an agent can reply, they must:

Read the message and pick out what the lead wants (area, BHK, budget, move-in date, questions).
Look up the listing in a sheet or CRM.
Check whether the flat is still available, often by calling a colleague.
Type the reply.

Speed wins leads, but a wrong reply (wrong price, a flat that is already taken, parking promised when the field is blank) costs trust. The hard part is not writing the message. It is knowing which facts are safe to say.

2. The solution

A copilot that drafts the first reply from inventory data, flags what it could not verify, and never sends anything without the agent's approval.

Example from the brief:

Lead (WhatsApp): "Looking for a 2BHK in Bandra under Rs 48,000 a month. Ready to move. Is parking included?"
Inventory: rent Rs 48,000 (verified), availability checked 7 days ago, parking field blank.

The copilot's draft states the price, because it is verified. It does not state availability or parking. It says "I'm confirming this and will get back to you shortly", and the agent sees amber and red flags explaining why.

3. How the flow works
Lead message -> Copilot checks inventory -> Draft + "Needs checking" flags
             -> Agent inspects source, edits, reviews flags -> Agent approves -> Reply sent

The inventory check happens before anything goes to the customer. The agent is always the last step.

Normal path
Select the lead (Riya Mehta).
A loading state shows while the copilot checks inventory.
The draft appears with a Needs checking panel:
Verified (green): price is present and recent.
Stale (amber): availability was last checked 7 days ago.
Missing (red): parking is blank in the listing.
View source opens the raw inventory entry in a side panel.
The agent edits the draft if needed and ticks Reviewed on each amber or red item.
Approve and send becomes enabled only after every flagged item is reviewed.
Failure path (the fallback)

Tick Simulate inventory lookup failure in the demo bar and select the lead again.

Trigger: the inventory lookup times out or errors.
What the user sees: "Couldn't reach inventory." No draft is shown and nothing is sent.
Who acts next: the agent, with three options:
Retry lookup
Write reply myself (opens a manual composer with lead context noted)
Ask a colleague (shows a pre-written message to copy)
4. Handoff rule

The copilot must stop and ask the agent when any of these is true:

#	Condition	What the agent sees
a	A field the reply would state is blank	Red "Missing" chip, field not stated in draft
b	Two sources disagree on a field	Conflict flag, field not stated
c	Availability or price was verified more than 3 days ago (assumption, configurable)	Amber "Stale" chip, field not stated
d	Lookup fails or times out	Failure screen with Retry / Write myself / Ask a colleague
e	The lead asks for something outside inventory (negotiation, legal, viewing slot)	Handoff note, no draft
5. The model prompt (simulated in this prototype)
SYSTEM: You draft first replies to real estate leads for a human agent who
approves everything. Use ONLY the INVENTORY fields below. Never invent or infer facts.

RULES:
1. State a field only if it is present AND verified within the last 3 days.
2. If a field the lead asked about is blank, conflicting, or older than 3 days,
   do NOT state it; write "I'm confirming this and will revert shortly".
3. Never promise a viewing, discount or availability.
4. Output JSON: {draft, fields:[{name, value, status: verified|stale|missing|conflict, source}]}
5. If the message is not an enquiry (complaint, legal, negotiation),
   output {handoff: true, reason}.

LEAD: "Looking for a 2BHK in Bandra under Rs 50,000 a month. Ready to move. Is parking included?"
INVENTORY: rent=48000 (verified); availability=available, last_checked=7 days ago; parking=null

Design choice: the freshness check is a deterministic rule, not left to the model's judgment. The model only phrases the draft. A simpler template reply with blanks was considered, but free-form questions from leads need natural language.

6. Success metric

Time to first approved reply (lead received to reply sent).

	Value	How to measure
Baseline	~25 min (estimate, to be re-measured)	Timestamp 20 recent leads
Target	under 8 min (estimate)	Same timestamps in a 2-week pilot
Guardrail	0 unverified facts sent; edit rate per draft	Audit sent replies against inventory
7. Important: what is real and what is simulated
The AI draft is pre-written text. There is no live model call. The prototype demonstrates the interaction design, the flags and the handoff behavior.
The inventory data is hard-coded in the page.
Only the first lead (Riya Mehta) is wired up; the other two show a note.
Research notes, the metric baseline and test counts are documented in the PDF, with estimates labelled as such.
8. Tech
Single file: index.html (HTML, CSS, vanilla JavaScript). No build step, no dependencies.
Responsive, with light and dark mode via CSS variables.
No data leaves the browser.
9. Run locally
bash
git clone https://github.com/YashwanthNagireddy/copilot-prototype.git
cd copilot-prototype
# just open index.html in a browser
10. Deploy on GitHub Pages
Create a public repo named copilot-prototype.
Upload index.html (rename copilot-prototype.html to index.html), README.md and PRD-Prototype-Pack.pdf.
Go to Settings, then Pages, choose Deploy from a branch, branch main, folder / (root), and save.
After a minute, the site is live at https://yashwanthnagireddy.github.io/copilot-prototype/.
Open the link in an incognito window to confirm it works for others.
11. Repo structure
copilot-prototype/
  index.html               # the clickable prototype
  README.md                # this file
  PRD-Prototype-Pack.pdf   # 3-page PRD, prototype and decision log
12. Possible next steps
Connect a real LLM and a real inventory source (CRM or sheet API).
Make the freshness threshold configurable per agency.
Add the email channel and multi-lead handling.
Log every agent edit to measure how often drafts need correction.
Author

Nagireddy Yashwanth Reddy: Front-End and AI developer, final-year B.Tech CS student. GitHub | LinkedIn | Portfolio
