# Common Room Plugin

GTM workflows powered by Common Room: account research, contact research, call prep and follow-up, personalized outreach, prospecting, account and champion watchlists, contact actions, manager reporting, ROI attribution, and weekly briefings.

## Overview

This plugin connects your agent to Common Room's remote MCP server (`https://mcp.commonroom.io/mcp`) and adds ten skills covering the most common rep workflows. Every output is grounded in Common Room signal data: 1st-party product signals, 2nd-party community signals, 3rd-party intent signals, and research from RoomieAI and Spark.

## Contact Data and Opt-Out

Contact data comes from the tools your workspace connects to Common Room (CRM, product, community, website) and from Common Room's enrichment and Prospector data. Common Room processes data from your connected tools on your company's behalf, under its agreement with your company. The basis for enrichment and Prospector data is Common Room's legitimate interests in providing business contact data, whether it comes from licensed vendor datasets or publicly available sources. See the [Privacy Notice](https://www.commonroom.io/privacy-policy/).

Common Room aggregates data from multiple third-party data vendors and publicly available sources. These vendors provide commercially licensed datasets covering professional contact information.

Individuals whose data appears in Common Room's enrichment database have the right to request deletion from Common Room's enrichment database under applicable privacy laws. To remove your data, go to [Common Room's data removal page](https://app.commonroom.io/remove-my-info). Individuals can submit a request to opt out of the sale of their data through this [Zoom Common Room data subject rights request form](https://zoom.us/dsar-form). In California, individuals can use the state's [Delete Request and Opt-Out Platform (DROP)](https://privacy.ca.gov/drop/) to submit a single deletion request that covers all registered companies, including Common Room.
## Prerequisites

- **A Common Room workspace** and a Common Room user account in it. Skills run against that user's data and permissions.
- **Common Room MCP server** (`https://mcp.commonroom.io/mcp`), connected and signed in with OAuth. This is the data source for every skill. No local install is needed.
- **Calendar connector** (optional): lets `common-room-call-prep` and `common-room-weekly-prep-brief` find meetings on their own. Without one, both skills ask for the meeting details.
- **Conversation intelligence connector** (optional): Zoom or Gong transcripts for logging a call in `common-room-call-prep`. Without one, the skill asks for the seller's notes.

## Permissions and Scopes

- **Read tools** (research, prospecting, reporting) use the signed-in user's Common Room access. They change nothing.
- **Write tools** create contacts, organizations, segments, notes and activities in Common Room. Each skill shows what it will write and asks before writing.
- **Allowed actions**: sequence enrollment, call lists and CRM export are off until a workspace admin turns them on under **Settings → OAuth clients → Allowed actions**. The agent asks before each one.

## Workspace Setup

1. A workspace admin connects the CRM and the other sources the team uses in Common Room.
2. For enrollment, call lists or CRM export, a workspace admin turns on the matching **Allowed actions** for the OAuth client.
3. For `common-room-roi-attribution`, Salesforce opportunities must be mapped into Common Room.
4. Each user connects the Common Room MCP server and signs in. Skills scope to the user's **My Segments** and owned accounts by default.

## Skills

Skills are picked up from the conversation. Describe what you want and the agent loads the right skill.

| Skill | Example requests |
|-------|------------------|
| `common-room-account-research` | "Research [company]", "tell me about [domain]", "who's on the buying committee at [company]" |
| `common-room-contact-research` | "Who is [name]", "look up [email]", "is [name] a warm lead" |
| `common-room-call-prep` | "Prep me for my call with [company]", "log my call with [company]" |
| `common-room-compose-outreach` | "Draft outreach to [person]", "write an email to [name]", "enroll [person] in [sequence]" |
| `common-room-prospect` | "Find companies that match [criteria]", "build a prospect list", "qualify this attendee list" |
| `common-room-watchlist` | "What changed on my accounts", "which of our champions changed jobs", "what should I work on today" |
| `common-room-contact-actions` | "Push [segment] to the call list", "export [contacts] to Salesforce", "did that go through" |
| `common-room-manager-report` | "How's my team doing", "prep me for a 1:1 with [rep]", "which plays did my team work" |
| `common-room-roi-attribution` | "How much closed won have we had since [date]", "did the [play] lead to pipeline" |
| `common-room-weekly-prep-brief` | "Weekly prep brief", "prepare my week", "what calls do I have this week" |

## Support

- Documentation: https://www.commonroom.io/docs/using-common-room/mcp-server/
- Privacy Notice: https://www.commonroom.io/privacy-policy/
- Terms of Use: https://www.commonroom.io/terms-of-use/
- Support: support@commonroom.io
