# PRD: Bid Matching Tool for Small Government Contractors (Hackathon)
## Context
Our client runs a small business that helps small contractors and vendors find, apply for and win government contracts. His archetype customer is "two guys with a truck" who fill potholes and need agencies to hire them. This tool is a free, open-web product for vendors that also works as lead generation for his paid services.
Problem Statement
As a small vendor, I don't know how to find and prioritize government bids I could be competitive for. Opportunities are scattered across federal, state and especially small local agency sites, and the most relevant ones are often the hardest to find.
## Goals
• Deliver real, free value to an anonymous vendor: relevant, open bids they wouldn't have found on their own.
• Create a natural, high-intent handoff to the client for help winning the bids.
Explicitly Out of Bounds
• Lead scoring: the client has a proprietary scoring algorithm. We show matches with plain-language reasons, not scores.
• Pricing: the client has a proprietary pricing methodology. We never suggest bid prices.
## Target User
A small vendor using the tool directly, with no account. Example persona: a two-person, women-owned pothole repair business in Washington.
## Success Metrics
### Primary: vendor value
• Time to first relevant bid: a new vendor sees at least one relevant, still-open bid within about 5 minutes.
• Match precision: at least ~70% of displayed bids are judged relevant by the vendor.
• Discovery: results include bids the vendor didn't already know about (the "aha" moment).
### Secondary: commercial
• Engagement: share of users who save, export or click through to a bid.
• Lead conversion: share of users who click "Get help winning this" and leave an email, plus whether the client judges those leads qualified.
Hackathon bar: the "two guys with a truck" persona gets a believable, relevant, map-based list of open bids, including long-tail local ones.
## User Experience
1. Guided intake (no blank page). Optional prompts answered in plain language:
     ◦ What kind of work do you do? (tappable example chips: paving, landscaping, janitorial, snow removal, etc.)
     ◦ Where do you work, and how far will you travel?
1. 1.     ◦ Who have you done work for? (last job or typical customer, public or private)
1. 1.     ◦ Anything that makes you stand out? (e.g., women-owned, minority-owned, veteran-owned, licensed and bonded)
1. 1.     ◦ Escape hatch: "Skip, just paste your website."
1. 1. 2. Enrichment. A live progress view while the agent researches the business, infers services and NAICS codes, checks certifications and sets the service area.
1. 1. 3. Confirm profile. A card with services, NAICS codes, certifications and a service-area radius on a map. Every field can be edited, and one "Looks right" button confirms.
1. 1. 4. Results. A split view with a map and a list. Each bid shows the agency, title, deadline and a one-line "why this matched" (e.g., "matches your NAICS code, 12 miles away, closes in 9 days"). Filters for distance and deadline.
1. 1. 5. Bid detail. Summary, requirements, the contact named in the bid, a source link, and a "Get help winning this" button.
1. 1. 6. Handoff. No account. Phone number required (many vendors communicate by text only); email optional. Sends the client the vendor profile plus the selected bid as a warm, pre-qualified lead, delivered directly by email or text (the client uses no CRM).
Scope and Approach
Geography: Washington, Oregon and Idaho (the client's market).
Sources:
• Federal: SAM.gov.
• State: each state's main procurement portal.
• Local long tail (city, county, special districts): in scope and core to the value. This is where discovery happens.
Architecture (MVP):
• Source registry, built in advance: one deep agentic discovery pass finds and catalogs agency procurement pages across WA/OR/ID, including obscure local sites.
• Live search at runtime: the agent searches the known registry while a parallel agent searches the open web (compute spend is not a constraint) for currently open bids, extracts structured data from messy HTML and PDFs, and matches against the confirmed profile.
• We are curating sources, not running an Indeed-style listings aggregator.
Quality validation: coverage spans all three states, but accuracy is measured against Western Washington test counties (King, Snohomish, Pierce), with the client sanity-checking the known set of open bids.
Out of Scope for Hackathon
• Lead scoring and pricing (client-owned)
• LinkedIn or other people enrichment beyond the contact named in the bid
• Drafting outreach to decision-makers
• User accounts and saved searches
• Real-time alerts
Expansions / Development Areas
• Pre-built bid database: a scheduled (e.g., daily) async crawl fills an internal bid database. Queries hit the database for near-instant results, with a "last checked" date per bid. The database becomes a growing moat.
• Decision-maker identification: use public records, agency staff directories and LinkedIn to identify the procurement lead and their contact details.
• Outreach drafting: a first-touch message to the identified decision-maker.
• Alerts: notify vendors when new matching bids appear.
• Accounts and saved profiles.
• Geographic expansion beyond the Pacific Northwest.
Resolved Questions
• Lead handoff: phone required, email optional, profile plus selected bid sent straight to the client (no CRM).
• Test counties: King, Snohomish and Pierce in Western Washington.
• Runtime search: registry plus a parallel open-web agent.