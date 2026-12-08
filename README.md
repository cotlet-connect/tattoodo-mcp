# Tattoodo Books API integration and MCP server: connect Tattoodo Books to ChatGPT, Claude and any AI agent

**Tattoodo Books API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Tattoodo Books account.** Tattoodo Books has no official MCP server for the artist account and no public API we found; Tattoodo's own MCP server is read-only and only helps clients find an artist (checked 28 Nov 2026). Cotlet.dev connects your own signed-in Tattoodo Books account to any AI agent, so you ask in plain words and the AI helps you sort new booking requests, draft replies to requests that miss details, check who owes a deposit, chase release forms and total deposits by month.

## What you can ask

> List the booking requests that came in this week with the idea, placement, size and budget, and tell me which ones lack info.

> Draft a reply for each request missing size, placement or reference photos. Send nothing yet.

> List booked clients with the deposit status and amount, and who still owes one before the appointment.

> For every cancelled appointment this month show the deposit paid and draft a note about the new deposit for rebooking.

> List clients with a session in the next 3 days who have not signed the release form and draft a reminder.

## What tattoo artists and studio owners who run booking requests, deposits and forms in Tattoodo Books ask their AI to do in Tattoodo Books

From tattoo artists and studio owners who run booking requests, deposits and forms in Tattoodo Books' posts on Reddit, forums, review sites and the Tattoodo Books help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Sort new booking requests from Instagram DMs | "List the booking requests that came in this week with the idea, placement, size and budget, and tell me which ones lack info." | Daily |
| Reply to requests that miss details | "Draft a reply for each request missing size, placement or reference photos. Send nothing yet." | Daily |
| Deposits: who paid and who did not | "List booked clients with the deposit status and amount, and who still owes one before the appointment." | When you ask |
| Last-minute cancellation and a new deposit | "For every cancelled appointment this month show the deposit paid and draft a note about the new deposit for rebooking." | Weekly |
| Consent and release forms before the session | "List clients with a session in the next 3 days who have not signed the release form and draft a reminder." | Daily |
| Appointment reminders | "Show which appointments in the next week have no reminder sent and draft one with the address and aftercare note." | Daily |
| Send the design before the appointment | "List clients with a session this week and a design not yet sent, and draft a message that attaches it." | When you ask |
| Income per month for taxes | "Give me deposits and paid sessions by month for the year, in a table I can hand to my accountant." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Tattoodo Books API

We found no public API or developer documentation for Tattoodo Books; the Books page mentions Instagram messages, forms, deposits and the calendar (checked 28 Nov 2026). With Cotlet.dev you build your own Tattoodo Books API: show your AI agent a job once in your signed-in Tattoodo Books account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/tattoodo

Endpoints you can build in a few minutes (none of them exists until you build it):

- `booking-requests`: New requests with idea, placement, size and budget
- `deposit-status`: Booked clients with the deposit paid or owed
- `monthly-income`: Deposits and paid sessions by month, ready for a sheet
- `release-forms`: Clients with a session soon who have not signed the release form
- `request-replies`: Send a reply to a client with a request missing details after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/booking-requests`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Tattoodo Books tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"tattoodo":{"command":"uvx","args":["tattoodo-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t tattoodo-mcp .
docker run -i --rm -e COTLET_API_KEY tattoodo-mcp
```

Tools: `tattoodo_guide`, `tattoodo_status`, `tattoodo_open`, `tattoodo_read`, `tattoodo_click`, `tattoodo_type`, `tattoodo_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install tattoodo-mcp        # or run it once: uvx tattoodo-mcp connect
tattoodo-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 tattoodo_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 tattoodo_agent.py status    # is Tattoodo Books ready in your Cotlet.dev account
python3 tattoodo_agent.py guide     # Tattoodo Books screens and sign-in link
python3 tattoodo_agent.py read      # open Tattoodo Books, read the page, close the browser
python3 tattoodo_agent.py tools     # list Cotlet.dev tools
python3 tattoodo_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Tattoodo Books

These are real jobs Tattoodo Books users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Tattoodo Books account.

### Booking requests

#### Can ChatGPT or Claude sort my new booking requests from Instagram DMs in Tattoodo Books?

Yes. Tattoodo Books collects requests from Instagram DMs and the booking form in one inbox. With Cotlet, ChatGPT or Claude reads the new ones in your signed-in account and lists each with the idea, placement, size and budget, and which ones lack info.

Ask your agent: "List the Tattoodo Books booking requests that came in this week with idea, placement, size and budget, and tell me which ones lack info."

As an API endpoint: Yes. Save the request list as an endpoint in Cotlet and call it every morning from n8n, Make, Zapier or a script.

#### Can ChatGPT or Claude reply to booking requests in Tattoodo Books that miss details like size, placement or reference photos?

Yes. With Cotlet, ChatGPT or Claude opens your Tattoodo Books inbox, finds requests with no size, placement or reference photos and drafts a short reply to each in your tone. Nothing is sent until you say yes.

Ask your agent: "Draft a reply for each Tattoodo Books request missing size, placement or reference photos. Send nothing yet."

As an API endpoint: Yes. Save the missing-details check as an endpoint in Cotlet and call it daily from n8n, Make or Zapier to get the drafts.

#### Can ChatGPT or Claude send the design to my client in Tattoodo Books before the appointment?

Yes. With Cotlet, your agent lists clients with a session this week and no design sent yet, then drafts a message in each client's Tattoodo Books thread with the design attached. Nothing is sent until you say yes.

Ask your agent: "List Tattoodo Books clients with a session this week and a design not yet sent, and draft a message that attaches it."

### Deposits and cancellations

#### Can ChatGPT or Claude show me who paid a deposit and who did not in Tattoodo Books?

Yes. With Cotlet, ChatGPT or Claude reads your booked clients in Tattoodo Books and lists each with the deposit status and amount, and who still owes one before the appointment. It only reads.

Ask your agent: "List my booked Tattoodo Books clients with deposit status and amount, and who still owes one before the appointment."

As an API endpoint: Yes. Save the deposit list as an endpoint in Cotlet and call it every Monday from n8n, Make, Zapier or a script.

#### Can ChatGPT or Claude handle a last-minute cancellation and a new deposit in Tattoodo Books?

Partly. Cotlet does not take payments, so the new deposit itself is not charged by it. With Cotlet, your agent lists this month's cancelled appointments in Tattoodo Books with the deposit paid and sends each client a note about the new deposit for rebooking. Nothing is sent until you say yes.

Ask your agent: "For every cancelled Tattoodo Books appointment this month show the deposit paid and draft a note about the new deposit for rebooking."

As an API endpoint: Yes. Save the cancellation list as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier.

#### Can ChatGPT or Claude work out my income per month from Tattoodo Books for taxes?

Partly. With Cotlet, your agent reads deposits and paid sessions in your signed-in Tattoodo Books account and builds a table by month for you to hand to your accountant. It is a summary of what the screens show, not tax advice.

Ask your agent: "Give me Tattoodo Books deposits and paid sessions by month for the year, in a table I can hand to my accountant."

As an API endpoint: Yes. Save the monthly table as an endpoint in Cotlet that returns JSON, and send it to Google Sheets from n8n or Make.

### Forms and reminders

#### Can ChatGPT or Claude check consent and release forms before the session in Tattoodo Books?

Yes. With Cotlet, your agent lists clients with a session in the next 3 days who have not signed the release form in Tattoodo Books and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "List Tattoodo Books clients with a session in the next 3 days who have not signed the release form and draft a reminder."

As an API endpoint: Yes. Save the unsigned-forms list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier.

#### Can ChatGPT or Claude handle appointment reminders in Tattoodo Books?

Yes. With Cotlet, your agent checks next week's appointments in Tattoodo Books, lists those with no reminder sent and drafts one for each with the address and your aftercare note. Nothing is sent until you say yes.

Ask your agent: "Show which Tattoodo Books appointments in the next week have no reminder sent and draft one with the address and aftercare note."

As an API endpoint: Yes. Save the reminder check as an endpoint in Cotlet and call it daily from n8n, Make or Zapier.

## Questions from Tattoodo Books users

**Does Tattoodo Books have an API?**

We found no public API or developer documentation for Tattoodo Books; the Books page mentions Instagram messages, forms, deposits and the calendar (checked 28 Nov 2026). With Cotlet.dev you build your own Tattoodo Books API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/tattoodo

**How do I connect Tattoodo Books to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Tattoodo Books once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Tattoodo Books API key.

**Is there a way to use Claude with Tattoodo Books?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Tattoodo Books account.

**Is there a Tattoodo Books MCP server?**

Tattoodo Books has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Tattoodo Books account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Tattoodo Books have an API or MCP server I can use for my studio?**

Not for the artist account. Tattoodo's own MCP server is read-only and helps clients find an artist, and we found no public API for Books (checked 28 Nov 2026). Cotlet.dev works in your signed-in Tattoodo Books account in a browser, with no key.

**Can ChatGPT or Claude reply to my Tattoodo booking requests?**

It drafts the replies from your inbox and shows them to you. A message to a client waits for your approval, and payments stay blocked.

## Find it on

- [Tattoodo Books on Cotlet.dev](https://cotlet.dev/integrations/mcp/tattoodo?utm_source=github&utm_medium=readme&utm_campaign=tattoodo&utm_content=find)
- [PyPI package tattoodo-mcp](https://pypi.org/project/tattoodo-mcp/)
- [Odel](https://odel.app/modules/cotlet/tattoodo)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/tattoodo/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Zenfolio MCP](https://github.com/cotlet-connect/zenfolio-mcp)
- [Lightfolio MCP](https://github.com/cotlet-connect/lightfolio-mcp)
- [GotPhoto MCP](https://github.com/cotlet-connect/gotphoto-mcp)
- [Client Diary MCP](https://github.com/cotlet-connect/clientdiary-mcp)
- [ShootQ MCP](https://github.com/cotlet-connect/shootq-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Yocale MCP](https://github.com/cotlet-connect/yocale-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Aisle Planner MCP](https://github.com/cotlet-connect/aisleplanner-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [DJ Intelligence MCP](https://github.com/cotlet-connect/djintelligence-mcp)
- [TimeTap MCP](https://github.com/cotlet-connect/timetap-mcp)
- [Ovatu MCP](https://github.com/cotlet-connect/ovatu-mcp)
- [SalonUltimate MCP](https://github.com/cotlet-connect/salonultimate-mcp)
- [SalonIQ MCP](https://github.com/cotlet-connect/saloniq-mcp)
- [Noterro MCP](https://github.com/cotlet-connect/noterro-mcp)
- [SimpleSpa MCP](https://github.com/cotlet-connect/simplespa-mcp)
- [Reservio MCP](https://github.com/cotlet-connect/reservio-mcp)
- [Appointedd MCP](https://github.com/cotlet-connect/appointedd-mcp)
- [Shortcuts Software MCP](https://github.com/cotlet-connect/shortcuts-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/tattoodo?utm_source=github&utm_medium=readme&utm_campaign=tattoodo

Start free: https://cotlet.dev/signup?app=tattoodo&utm_source=github&utm_medium=readme&utm_campaign=tattoodo
