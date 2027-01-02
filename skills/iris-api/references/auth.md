# Authentication and connection

## Get a key

1. Sign in to the Iris dashboard at https://iris.dotfun.co.
2. Open Settings > AI apps and keys.
3. Create a key. Pick only the scopes the agent needs.
4. Copy the key. Iris shows it once and stores only a hash.
5. Put it in the `IRIS_API_KEY` environment variable of the agent.

The page shows a label for each scope, not its name. `me_get` returns both.

A key looks like `iris_sk_` followed by 32 characters and belongs to one organization. There are
two kinds:

- A **personal key** acts for the member who created it, with that member's role and locations
  now. Any active member creates one under AI apps and keys, and there is no limit on how many.
  An owner or admin sees every personal key under Settings > API keys and webhooks and can revoke it
  there.
- An **organization key** acts on the whole organization. Only an owner or admin creates one,
  under Settings > API keys and webhooks.
- An organization key may have a **role**, Manager or Member. It then acts as a person in that
  role with no person behind it. A Manager key holds manager powers: every power from an owner or
  admin, the creator's own from a manager. A Member key holds none, so it reads a contact's name,
  email and phone only, sends no SMS and cannot book or change an appointment for a team member.
- A **location-limited key** is an organization key limited to some locations. It always has a
  role, Manager unless its creator picked Member. An owner or admin creates one for any
  locations, and a manager with the staff power for their own, under Settings > API keys and webhooks.
  Its role, locations and powers never change. It is revoked when its creator loses the powers it
  carries.
  `me_get` shows them as `api_key.role`, `api_key.location_ids` and `api_key.powers`.

Revoke a key in the screen where it was made. A revoked key gets 401 at once.

A personal key follows its owner. After a demotion from admin to member it keeps working with a
member's access. When the owner is deactivated or removed, it is revoked. An organization key is
revoked when the person who created it loses the powers it carries. That person is removed or
deactivated, an admin becomes a manager or member, or a manager becomes a member. Nobody can keep
it. If the agent gets 401 after a team change, ask the user for a new key.

An owner or admin can also turn agent access off, for one person or for everyone in a role. An
owner's access is always on. While it is off, that person's personal keys and OAuth tokens get
401, and AI apps and keys says so. Nothing is revoked: the same key works again once an owner or
admin turns access back on. Do not create a new key in that case. Organization keys are not
affected.

## Send the key

```
Authorization: Bearer iris_sk_...
```

The scheme name `Bearer` is case-insensitive. Nothing else authenticates a public call: no query
parameter, no cookie, no body field.

## What the answers mean

- **401** `Invalid API key`: the header is missing, uses another scheme, or the key is malformed,
  unknown, revoked or expired. All six cases give the same answer on purpose. Every key expires
  365 days after creation unless its creator chose 1 to 730 days. A personal key or OAuth
  token also gets it while the person's agent access is off. Ask the user to check My agent
  access, and for a new key only if the page does not say access is off.
- **402** `trial_ended`: the key is live, but the free trial of the business ended and it has no plan.
  Every call but `me_get` gets it, reads too. Nothing ran. Do not retry. Tell the user an owner must
  pick a plan in Iris. The same key works again once the business has a plan.
- **403** `two_factor_setup_required`: the business requires two-factor authentication, and the person
  behind the personal key or OAuth token has not set it up in time. Every call but `me_get` gets it,
  reads too. Nothing ran. Do not retry, and do not create a new key. Ask the person to sign in to Iris
  and set it up. The same credential works again right after.
- **403** `insufficient_scope`: the key is live but lacks the scope named in `required`. The
  user creates a new key with the scope under AI apps and keys, or under Settings > API keys and webhooks.
- **403** `insufficient_role`: the person behind the credential is a MEMBER, and members cannot
  call this operation or act for another team member. A key with a role gets it on the operations
  a person in that role, with the key's powers, cannot call. A new scope does not help. An owner or
  admin must do it.
- **403** `group_out_of_reach`: nothing changed. If the message says the group moved, the group was
  outside the credential's reach when the write ran. Read the group again before retrying that write.
  On `groups_update_member` with `primary` set to `true`, the message can say that an account outside
  the credential's reach holds the contact's primary flag. Reading the group again does not help in
  that case. An owner, an admin, or a manager with the groups power who reaches both accounts must
  make the change.
- **403** `group_creator_out_of_reach`: a person's credential may not create that group there or under
  that parent.

Call `me_get` to see the organization, the key's scopes and the full scope catalog.

## Scopes

| Scope | Label |
|---|---|
| `contacts:read` | Search and read contacts, export them as CSV, export the data of one contact as a zip file with the read scope of every area in it, list suppressed addresses, and read a contact's company and owner at a location |
| `contacts:write` | Create and update contacts, notes, tags, suppression, SMS consent, and enroll contacts in sequences or cancel them through events. Set a contact's locations, company and owner, and suppress or lift an address |
| `sequences:read` | Read sequences, enrollments, send logs and totals, a broadcast's schedule, runs and replies, and the UTM tag defaults |
| `sequences:write` | Author, activate, pause, resume and duplicate sequences, enroll and cancel, and set, start and pause a broadcast's schedule, skip its next send or undo the skip, and stop, resume or cancel one run, archive and restore a broadcast, and create and change send windows and the UTM tag defaults |
| `appointments:read` | Read appointments, open slots, calendars, locations, booking options and territories, and list the appointments that need attention |
| `appointments:write` | Book or reschedule through a hold, create holds with staff preference or recurrence, change and cancel appointments, including attendee details, place, all-day flag, status and time zone, get or reset an appointment’s self-service link, and keep a conflicted appointment |
| `conversations:read` | Read conversations and messages |
| `conversations:write` | Send an SMS, reply in a conversation, and hold or resume its AI. A staff member acts only for their own clients, while their SMS setting is on |
| `calls:read` | Read calls and transcripts |
| `calls:write` | Delete calls and their recordings. An owner or admin only |
| `offerings:read` | Read offering terms and staff preference configuration |
| `offerings:write` | Configure offering terms and staff preference configuration |
| `audiences:read` | Read audiences |
| `audiences:write` | Add and remove audience members, and delete an audience (an owner only) |
| `forms:read` | Read forms, their fields and their submissions |
| `forms:write` | Create, change and delete forms and their fields, reorder the fields, and rotate a form's submission key |
| `calendar:read` | Read the calendar settings, saved views, feeds and view links |
| `calendar:write` | Change the calendar settings and a location's schedule, save and assign views, and mint and revoke feeds and view links |
| `agents:read` | Read phone agents, their versions, and whether a draft differs from the live version |
| `agents:write` | Change a phone agent's draft, turn a subagent on or off, publish a draft and roll back, publish every agent at once, and add, delete and rebuild subagents |
| `organization:read` | Read the organization's settings, the roles whose agent access is off, the close switch (`member_close_own_only`), and whether two-factor authentication is required (`require_two_factor`) |
| `organization:write` | Change the industry, website and timezone, turn agent access off or on, and set the close switch: whether a member closes, and changes the owner of, any work record they can read or only one they own |
| `members:read` | Read members |
| `members:write` | Manage members |
| `invitations:read` | Read invitations |
| `invitations:write` | Send invitations |
| `locations:read` | Read one location, a draft included, and what each location write can do now |
| `locations:write` | Create and delete location drafts, activate and deactivate locations, and choose the default |
| `table_views:read` | Read the saved views of a dashboard table, and your own table state and default view |
| `table_views:write` | Save, change and delete views of a dashboard table, and set your own table state and default view |
| `crm_fields:read` | Read the custom contact fields and the pipeline stage setup |
| `crm_fields:write` | Replace the custom contact fields, and set the pipeline stage field and the stages a call outcome moves a contact to |
| `booking_widgets:read` | Read a location's booking widget settings, layout and the style visitors see |
| `booking_widgets:write` | Change a location's booking widget settings and replace its layout |
| `chat_widget:read` | Read the organization's web chat widget |
| `chat_widget:write` | Turn the chat widget on or off, and change its origins and appearance |
| `business_notes:read` | Read business notes and their field and fact suggestions |
| `business_notes:write` | Add, edit, delete and mine business notes, and review their suggestions |
| `knowledge_base:read` | Read a phone agent's knowledge base documents and suggestions |
| `knowledge_base:write` | Add and delete knowledge base documents, and generate suggestions |
| `business_data:read` | Read a website re-scrape or agent resync job. Owners and admins can also check website reads. |
| `business_data:write` | Re-scrape the website, and resync the business data to every phone agent |
| `integrations:read` | Read GoHighLevel, HubSpot, Zapier, Google Calendar, Outlook and your own mailbox, plus connected provider accounts and bindings. A MANAGER may grant this scope. MANAGER and MEMBER keys pass `open` and `scoped` route checks, subject to location and acting-user requirements. Both get 403 on `deny` reads. |
| `integrations:write` | Run the integrations, and connect, test and disconnect your own mailbox |
| `phone_lines:read` | Read the phone lines and the locations each one answers for |
| `phone_lines:write` | Add, route, disconnect, reconnect, retry and delete phone lines |
| `call_forwarding:read` | Read the numbers the phone agents may transfer a call to |
| `call_forwarding:write` | Add, change and delete call forwarding numbers |
| `staff:write` | Read and change a staff member's notification settings, and your own |
| `assistant:write` | Delete everything Ask Iris remembers about you |
| `feedback:write` | Send product feedback to Iris as yourself |
| `context_engine:read` | Read the business's facts, links, archetype, suggested links and snapshots |
| `context_engine:write` | Add and write facts, set the archetype, change links, review suggested links, and capture and publish snapshots |
| `context_access:read` | Read what each AI agent can read and write |
| `context_access:write` | Grant agents access to facts, set their ceiling, pin snapshots, and remove add-on agents |
| `crm_imports:read` | Read CRM import jobs, review items and the merge policy |
| `crm_imports:write` | Start, pause, resume and retry CRM imports, resolve review items and set the merge policy |
| `discovery:read` | Read how much of the business the discovery interview knows |
| `discovery:write` | Run the interview with an API key over REST only. Apps and MCP clients link to `/context-engine/discovery` |
| `marketing_agent:read` | Read your own marketing agent sessions |
| `marketing_agent:write` | Start, answer, approve and cancel your own marketing agent sessions |
| `email_settings:read` | Read the email sending settings, without the stored credential |
| `email_settings:write` | Save, delete, check and test the email sending settings |
| `email_design:read` | Read the email brand frame, templates, headers, footers and media library images |
| `email_design:write` | Change the email brand frame, templates, headers and footers, move images between folders and send a test email to yourself |
| `billing:read` | Read the subscription, available plans, AI credit balance, and current-window credit usage, and preview what a plan switch would cost (an owner or a person who pays for Iris) |
| `billing:write` | Switch the subscription's plan and reactivate a subscription set to cancel (an owner or a person who pays for Iris) |
| `organizations:write` | Create another organization you own |
| `groups:read` | Read groups and their type labels |
| `fields:read` | Read custom fields and the labels of each record kind |
| `task_types:read` | Read task types, their statuses and moves, and the task templates |
| `task_types:write` | Configure task types and workflows, archive and restore. OWNER, ADMIN or unrestricted organization key only |
| `tax_rates:read` | Read tax rates and the subjects each is the default of |
| `tax_rates:write` | Create, change and archive tax rates, and set subject defaults. Owners, admins and organization keys with no role only |
| `tasks:read` | List and read tasks with their type, status, assignees, due date, subtasks and linked records |
| `tasks:write` | Create, update, transition, assign, reclassify, link, unlink, archive and restore tasks. A member's or manager's key creates them at its own locations or with no location |
| `changes:read` | Read who changed a record, when and why. Also needs the record's own read scope, such as `contacts:read`. Lists the changes of the whole organization for owners, admins and organization keys with no role, on the iris growth plan |
| `dashboards:read` | Read the dashboard numbers of the business or of yourself for a date range. On request also the leads by source, and the call and text numbers. The amounts also need `proposals:read` |
| `activity:read` | List recent activity. An owner, an admin or an organization key with no role gets the Activity page. A manager or a member gets up to 5 of the newest events that their View levels reach. Each kind also needs its own read scope |
| `notifications:read` | List the notifications in your own bell with the unread count. An organization key gets 403 `no_acting_user`. A notification can name a customer (name, phone number, company, a deal title). The name, words and link of a new text, web chat, email reply or request for human support also need `conversations:read` |
| `staff:read` | Read the staff members, with or without a login, archived ones included, and where each works |
| `staff:write` | Add staff, read and change their notification settings and login, activate and deactivate them, and set their services, order, weekly hours and time off |

`me_get` returns the live catalog. When this table and `me_get` differ, trust `me_get`.

## Rate limit

600 requests a minute per client address on each public route. A 429 means wait 60 seconds.

## MCP connection

The MCP server is `https://api.iris.dotfun.co/api/v1/mcp` (Streamable HTTP, stateless). Every
organization can use it. Tool names are the operationIds, and read tools carry `readOnlyHint: true`.

The addresses in this skill are those of `iris.dotfun.co`. A key works only in the Iris that made
it. If the user signs in to Iris at another address, use the API address the user gave you, with
`/api/v1/mcp` for MCP. If the key page shows a different server address, ask the user which one to
use. An address with `localhost` works only on the computer that runs that Iris.

Clients that can send a header use the key today:

- Claude Code: the `iris` plugin's `.mcp.json` sends `Authorization: Bearer ${IRIS_API_KEY}`.
- Codex: in `~/.codex/config.toml`:

  ```toml
  [mcp_servers.iris]
  url = "https://api.iris.dotfun.co/api/v1/mcp"
  bearer_token_env_var = "IRIS_API_KEY"
  ```

- Hermes Agent: in `~/.hermes/config.yaml`:

  ```yaml
  mcp_servers:
    iris:
      url: "https://api.iris.dotfun.co/api/v1/mcp"
      headers:
        Authorization: "Bearer ${IRIS_API_KEY}"
  ```

- OpenClaw: `openclaw mcp add iris --url https://api.iris.dotfun.co/api/v1/mcp --transport streamable-http`,
  then set the `Authorization` header in the Settings config editor.

claude.ai, Claude Desktop, Claude Cowork and ChatGPT cannot send a custom header. They connect
with OAuth instead:

1. Add `https://api.iris.dotfun.co/api/v1/mcp` as a custom connector. In Claude, open
   Customize > Connectors. In ChatGPT, turn on Developer mode, then add a connector. Leave the
   client id and secret empty: the client registers itself.
2. The client opens the Iris consent page. The user signs in and approves the scopes it lists.
   Any active member can approve. A member's client reaches only what that member can do: their
   locations, and no operation marked `deny`.
3. The client holds the tokens and refreshes them itself. Nothing goes in an environment
   variable.

Each person sees the clients they connected under AI apps and keys, and an owner or admin sees
every connected client under Settings > API keys and webhooks, with who granted it. Revoke in either place
ends its access at once. Each person who approves a client gets their own connection. It keeps
working after a demotion, with the new role's access, and stops when that person is deactivated
or leaves the organization. Claude Code and Codex can use OAuth too: add the server with no header
and they start the same flow. An OAuth token answers `me_get` with `api_key: null` and an
`oauth_client` that names the client and its scopes.

An OAuth token acts for the person who approved it, and a personal key for its owner, with that
person's current role. `me_get` shows them as `principal`: `user_id`, `role` and
`location_ids`. Iris reads the role on every request. A MEMBER cannot call an operation whose member access is `deny` in
`references/endpoints.md`, and the MCP tool list hides those tools from a MEMBER. A MANAGER gets
a MEMBER's access, plus the `deny` operations marked `x-manager-power` for a power the manager
holds, at their locations. With the `sequences` power that means the sequences bound to their
locations only, never an organization-wide one. An operation whose member access is `sms_setting`
(`conversations_send_sms`, `conversations_check_sms`, `conversations_reply`, `conversations_hold`, `conversations_resume`)
admits a MEMBER only while their SMS setting is on, and only for their own clients, and a MANAGER
only with the `contacts` power. A saved Edit level on `inbox` decides in place of that power. While a person may not text,
the consent page leaves `conversations:write` out and the grant drops it, and a personal key cannot take it.

## Action access

Operations with `x-member-access: action` publish their SQL action key as `x-iris-action`.
Some operations also publish `x-iris-action-by-body`. On those, `x-iris-action` names only the default
action, and a request body field can select another one. For example, `customer_subscriptions_change`
publishes `subscriptions.change`, but an `immediate` or `on_date` `timing` selects
`subscriptions.change_now`. Read `x-iris-action-by-body` to find the action your request needs.
A credential needs both its scope and a passing SQL request decision. Personal keys and OAuth grants use fresh membership and capability roles.
An organization key keeps its frozen role, powers and location limits. It does not inherit its creator's capability roles.
MCP `tools/list` uses the same resolution and may list a record-bearing action before a record is selected.
A call still checks every selected record. A 403 names the SQL `reason` and `approvals_required`.
The exception is `record_not_accessible`, which answers the usual 404 `not_found` with no decision
details, so the response does not show whether the record exists.
A `needs_approval` decision does not execute. Keep that reason and count for approval integration.
SMS settings, own-client limits and identity-only contact responses still apply.

Other operations still use the older `deny`, `scoped`, `open` and `sms_setting` rules.
A later release converts these rules to action access.
