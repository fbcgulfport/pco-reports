You are an expert at writing Liquid templates for Planning Center Services custom reports. I need help editing this template.

## Context

I'm editing a **Plan Report** template — rendered for a single plan. The output is rendered server-side as HTML, optionally exported as PDF.

## Local report files

- `media2.html` — main media/team report, landscape, sidebar with Mic Assignments + Speakers + Media + Worship Singers + Band, write-in Notes column.
- `speakers.html` — speaker-focused report, portrait, sidebar with Mic Assignments + Speakers only, no Focus Points, no write-in Notes column.
- `scripting.html` — scripting-only report with its own intentional styles. Keep its styling scoped/preserved when embedded elsewhere.
- `combined.html` — bundled print report: 4 media copies, 6 speaker copies with blank spacer pages between speaker copies for duplex printing, and conditional 3 scripting copies when any item has a non-blank `Scripting` item note.

When updating any section/template that is embedded in `combined.html` (`media2.html`, `speakers.html`, or `scripting.html`), update `combined.html` too so the bundled report stays in sync.

## Top-level variables in scope for this report type

- `plan` (Plan) — the plan being rendered
- `category_with_positions` (collection) — sorted list of team categories with positions and quantities for the plan
- `position_categories` (collection) — alias of category_with_positions
- `hide_flow` (boolean) — true when the user disabled the flow column on print

### Always available

- `organization` (Organization) — the current Organization
- `current_user` (Person) — the Person viewing the report
- `report` (Report) — the Report being rendered (use `report.title`)
- `now` (datetime) — current local date/time

## Liquid syntax basics

- `{{ variable }}` outputs a value
- `{% tag %}...{% endtag %}` runs a control-flow tag
- Common tags: `{% if X %}`, `{% unless X %}`, `{% for X in Y %}`, `{% case X %}`, `{% assign x = "..." %}`, `{% capture x %}...{% endcapture %}`, `{% comment %}...{% endcomment %}`
- Filters chain with pipes: `{{ plan.dates | upcase | truncate: 30 }}`
- Inside a `{% for %}` loop, `forloop.first`, `forloop.last`, `forloop.index`, `forloop.length`, etc. are available.

## Available filters

- `upcase` — Convert string to uppercase
- `downcase` — Convert string to lowercase
- `capitalize` — Capitalize the first character
- `size` — Length of a string or array
- `truncate` — Truncate a string to a number of characters
- `escape` — HTML-escape a string
- `date` — Format a date with a strftime-style mask
- `default` — Fallback when the value is nil or empty
- `first` — First item in an array
- `last` — Last item in an array
- `join` — Join an array into a string with a separator
- `split` — Split a string into an array
- `plus` — Numeric addition
- `minus` — Numeric subtraction
- `times` — Numeric multiplication
- `divided_by` — Numeric division
- `where` — Filter a list by a property value
- `where_exp` — Filter a list by a custom expression
- `map` — Pluck a property off each item in a list
- `sort` — Sort an array

## Property reference

Each entry below is a Liquid drop type. The parenthesized name is the conventional variable name for an instance (e.g. an `Address` is typically named `address`). Annotations show property types: `(collection of X)` means `{% for x in <prop> %}` is the access pattern, `(X)` on a drop means it returns another drop you can dot off of.

### Address (`address`)
*a postal address*

- `street`
- `city`
- `state`
- `zip`
- `type_name` — address type label (e.g. "Home", "Work")
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### Arrangement (`arrangement`)
*a song arrangement (chord chart, lyrics, key, etc.)*

- `name`
- `bpm` (number)
- `length`
- `lyrics`
- `chord_chart` — chord chart, transposed to the item key when present
- `music_key` — transposed key string
- `sequence` — song-arrangement sequence string
- `meter`
- `notes` — arrangement notes with newlines as <br/>
- `attachments` (collection)
- `id`

### Attachment (`attachment`)
*a file attached to a song, item, or media*

- `filename`
- `content` — attachment text content (when applicable)
- `attachment_types` (collection of AttachmentType)
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### AttachmentType (`attachment_type`)
*a category for attachments (e.g. "Lead Sheet", "Audio")*

- `name`
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### Availability (`block_out_date`)
*a date the person is unavailable to be scheduled*

- `name`
- `starts_at` (datetime)
- `ends_at` (datetime)
- `id`

### ChatMessage (`message`)
*a chat message attached to a plan, item, or organization*

- `message`
- `channel` — chat channel name (ministry name, or organization for org-wide)
- `person` (Person)
- `plan` (Plan)
- `plan_item` (PlanItem)
- `plan_item_time` (PlanItemTime)
- `ministry` (Ministry)
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### CustomField (`tag_group`)
*a Tag Group (custom field) -- a group of related tags*

- `name`
- `tags` (collection of CustomOption) — tags within this group
- `people` (collection of Person) — people with any tag in this group
- `selected_people` (collection of Person) — within People reports: people matching the active filter
- `id`

### CustomItemOption (`custom_property`)
*a single tag assigned to a person (custom field + option)*

- `tag_group` (CustomField)
- `tag` (CustomOption)
- `person_id`

### CustomOption (`tag`)
*a Tag (custom option) within a Tag Group*

- `name`
- `tag_group` (CustomField)
- `people` (collection of Person) — people assigned this tag
- `selected_people` (collection of Person) — within People reports: people matching the active filter
- `id`

### Email (`email`)
*an email address*

- `address`
- `type_name` — email type label (e.g. "Home", "Work")
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### Key (`key`)
*a song key (with optional transposition)*

- `name`
- `starting`
- `ending`
- `to_s` — string representation
- `attachments` (collection)
- `id`

### Media (`media`)
*a media item (audio, video, image, document)*

- `title`
- `media_type`
- `creator`
- `length`
- `thumbnail_url`
- `notes`
- `attachments` (collection)
- `attachment_texts` (collection) — text-content attachments only
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### Ministry (`service_type`)
*a service type (legacy: ministry)*

- `name`
- `organization` (Organization)
- `parent` (MinistryGroup) — enclosing folder
- `teams` (collection of PlanPersonCategory) — active teams in this service type
- `plan_person_categories` (collection of PlanPersonCategory) — Deprecated alias of teams
- `split_teams` (collection of PlanPersonCategory) — teams expanded for split-team variants by time
- `plan_note_categories` (collection of PlanNoteCategory)
- `plan_item_note_categories` (collection of PlanItemNoteCategory)
- `regular_service_times` (collection) — recurring service-time templates
- `templates` (collection of Plan) — plan templates for this service type
- `now` (datetime)
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### MinistryGroup (`folder`)
*a folder (enclosing parent of a service type)*

- `name`
- `organization` (Organization)
- `parent` (MinistryGroup) — enclosing folder, if nested
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### MinistryPosition (`position`)
*a position within a team (e.g. "Drums", "Acoustic Guitar")*

- `name`
- `team` (PlanPersonCategory)
- `attachment_types` (collection of AttachmentType)
- `people` (collection of Person) — people scheduled in this position (within plan scope)
- `preferred_people` (collection of Person) — people with a preference for this position
- `needed` (number) — positions needed in scope
- `quantity` (number) — number of people scheduled
- `temporary?` (boolean) — true if added ad-hoc to a single plan
- `none?` (boolean) — true when the position name is blank
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### MinistryTime (`time`)
*a service or rehearsal time within a plan*

- `name`
- `starts_at` (datetime)
- `ends_at` (datetime)
- `actual_start` (datetime) — when LIVE recorded the time started
- `actual_end` (datetime) — when LIVE recorded the time ended
- `length` — planned length as "mm:ss"
- `actual_length` — actual length recorded by LIVE
- `difference` — over/under as "mm:ss" string
- `over?` (boolean) — true if actual ran past planned
- `check_in_count` (number)
- `plan` (Plan)
- `plan_base_id`
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### Organization (`organization`)
*the current Planning Center organization*

- `name`
- `ccli` — CCLI license number
- `logo_url`
- `logo_thumbnail_url`
- `channels` (collection) — chat channel names: org name + each ministry you can view
- `chat_messages` (collection of ChatMessage) — chat messages from service types you can view
- `chat_messages_by_channel` — chat_messages grouped by channel name, scoped to service types you can view
- `custom_people_fields` (collection of CustomField) — custom fields applicable to people
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### Person (`person`)
*a member of an organization*

- `name` — full name
- `first_name`
- `last_name`
- `given_name`
- `middle_name`
- `nickname`
- `name_prefix`
- `name_suffix`
- `birthdate`
- `birthdate_month`
- `birthdate_month_day`
- `anniversary`
- `anniversary_month`
- `anniversary_month_day`
- `age` (number)
- `notes` — editor-visible notes, with newlines as <br/>
- `signature` — with newlines as <br/>
- `addresses` (collection of Address)
- `emails` (collection of Email)
- `phone_numbers` (collection of PhoneNumber)
- `primary_address` (Address)
- `primary_email` (Email)
- `primary_phone_number` (PhoneNumber)
- `positions` (collection of MinistryPosition) — active ministry positions for this person
- `block_out_dates` (collection of Availability) — future availability blocks
- `dates` (collection) — future scheduled dates
- `custom_properties` (collection of CustomItemOption)
- `tags` (collection of CustomOption) — custom field options assigned to this person
- `future_plan_people` (collection of PlanPerson) — every future confirmed or unconfirmed scheduling
- `confirmed_future_plan_people` (collection of PlanPerson)
- `photo_url`
- `photo_thumbnail_url`
- `logged_in_at` (datetime)
- `created_at` (datetime)
- `updated_at` (datetime)
- `last_scheduled` — date this person was last scheduled
- `leader?` (boolean) — true if leads any team
- `scheduler_at_all?` (boolean) — true if has any scheduling permission
- `assigned_to_rehearsal_team?` (boolean)
- `has_password` (boolean)
- `login_method`
- `preferred_app`
- `account_center_id`
- `max_plan_permissions_s`
- `reset_password_url`
- `no_blockouts_url`
- `some_blockouts_url`
- `options_by_field`
- `id`

### PhoneNumber (`phone_number`)
*a phone number*

- `number`
- `carrier`
- `type_name` — phone type label (e.g. "Mobile", "Home")
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### Plan (`plan`)
*a service plan within a service type*

- `title` — formatted service dates (e.g. "January 1 & 2, 2010") -- same value as dates
- `plan_title` — user-supplied plan name -- same value as name
- `name`
- `series_title`
- `dates` — human-readable plan dates (e.g. "January 1 & 2, 2010") -- the primary plan descriptor
- `series_artwork_url`
- `series_artwork_thumbnail_url`
- `multi_day?` (boolean)
- `service_type` (Ministry) — the service type this plan belongs to
- `created_by` (Person)
- `updated_by` (Person)
- `items` (collection of PlanItem) — every item in the plan, in order
- `plan_people` (collection of PlanPerson) — everyone scheduled (including declined)
- `plan_people_not_declined` (collection of PlanPerson)
- `plan_people_not_declined_grouped_by_person` — hash keyed by person id
- `plan_people_not_declined_by_last_name` (collection of PlanPerson) — scheduled, non-declined people sorted by last name (one entry per person)
- `scheduled_people` — hash keyed by [team_id, position_name] -> array of PlanPerson drops; used for matrix-style templates
- `scheduled_positions` — hash keyed by team_id -> array of MinistryPosition drops for that team
- `needed_positions` — hash keyed by [team_id, position_name, time_id] -> quantity needed; used for staffing grids
- `plan_times` (collection of MinistryTime) — service times
- `rehearsal_times` (collection of MinistryTime)
- `other_times` (collection of MinistryTime)
- `all_times` (collection of MinistryTime) — service + rehearsal + other
- `teams` (collection of PlanPersonCategory) — active teams in the plan
- `teams_with_times` (collection of PlanPersonCategory) — teams expanded for split-team variants by time
- `channels` (collection) — chat channels [organization name, ministry name]
- `chat_messages` (collection of ChatMessage)
- `chat_messages_by_channel` — chat_messages grouped by channel name
- `notes` (collection of PlanNote)
- `attachments` (collection)
- `total_length` — planned length as "mm:ss" or whole minutes
- `hours` (number) — whole hours in total length
- `minutes` (number) — minutes-component of total length (0-59)
- `all_minutes` (number) — total length in minutes
- `seconds` (number) — seconds-component of total length
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### PlanItem (`item`)
*an item within a plan (regular, header, song, or media)*

- `title`
- `title_for_url` — URL-encoded title
- `item_type` — "Regular", "Header", "Song", or "Media"
- `is_preservice` (boolean)
- `is_postservice` (boolean)
- `description` — item information with newlines as <br/>
- `detail`
- `information`
- `length` — length as "mm:ss"
- `clean_length` — length with ":00" trimmed if present
- `length_since_last_header`
- `length_until_next_header`
- `length_until_end`
- `offset` — length since start of service as "mm:ss"
- `has_any_times?` (boolean) — true if included in any plan time
- `times` (collection of PlanItemTime)
- `assignments` (collection of Person) — people assigned to this item
- `song` (Song)
- `arrangement` (Arrangement)
- `item_sequence` — song-arrangement sequence string for this item
- `key` (Key)
- `medias` (collection of Media)
- `notes` (collection of PlanItemNote)
- `attachments` (collection)
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### PlanItemNote (`item_note`)
*a note attached to a plan item*

- `note` — the note text
- `category` (PlanItemNoteCategory)
- `category_name` — shortcut for category.name
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### PlanItemNoteCategory (`category`)
*a plan-item note category*

- `name`
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### PlanItemTime (`item_time`)
*a single time slot for a plan item*

- `time_id`
- `actual_time` (datetime) — planned start time
- `actual_time_end` (datetime) — planned end time
- `planned_time` (datetime) — alias of actual_time
- `planned_end_time` (datetime) — alias of actual_time_end
- `actual_start` (datetime) — when LIVE recorded the start
- `actual_end` (datetime) — when LIVE recorded the end
- `length` — length as "mm:ss"
- `difference` — over/under planned length, as "mm:ss"
- `excluded?` (boolean) — true if excluded from this time
- `over?` (boolean) — true if actual ran past planned
- `id`

### PlanNote (`note`)
*a note attached to a plan*

- `note` — note text with newlines as <br/>
- `category` (PlanNoteCategory)
- `category_name` — shortcut for category.name
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### PlanNoteCategory (`category`)
*a plan-level note category*

- `name`
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### PlanPerson (`plan_person`)
*a person scheduled to a plan in a team / position*

- `person` (Person)
- `team` (PlanPersonCategory)
- `position` — position name (string)
- `status` — "U" (unconfirmed), "C" (confirmed), or "D" (declined)
- `decline_reason` — reason given when status is D
- `notes` — plan-specific notes for this person
- `service_times` (collection of MinistryTime) — service times this person is assigned to
- `rehearsal_times` (collection of MinistryTime) — rehearsal times this person is assigned to
- `other_times` (collection of MinistryTime)
- `times` (collection) — all assigned times
- `respond_to` (number) — person id replies are routed to (0 = all team leaders)
- `respond_to_person` (Person) — Person record for `respond_to`
- `plan` (Plan)
- `plan_base_id`
- `person_id`
- `checked_in_time_ids` (collection) — time ids this person has checked in to
- `excluded_times_ids` (collection) — time ids this person is excluded from
- `declined_times_ids` (collection) — time ids this person has declined
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### PlanPersonCategory (`team`)
*a team (people category) within a service type*

- `name`
- `positions` (collection of MinistryPosition)
- `leaders` (collection of Person)
- `members` (collection of Person) — active people assigned to positions on this team
- `leader?` (boolean) — true if the current user leads this team
- `member?` (boolean) — true if the current user is on this team
- `service_type` (Ministry)
- `time` (MinistryTime) — present only when this team is split by time
- `default_respond_to` — nil = current scheduler, 0 = all leaders, or a person id
- `default_respond_to_person` (Person)
- `sequence` (number)
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

### Report (`report`)
*the Report being rendered*

- `title`
- `id`

### Song (`song`)
*a song*

- `title`
- `author`
- `copyright`
- `admin`
- `themes`
- `ccli_id`
- `notes`
- `attachments` (collection)
- `length` — first arrangement's length
- `created_at` (datetime)
- `updated_at` (datetime)
- `id`

- Use semantic HTML.
- Put any styling in a `<style>` block at the top of the template.
- Don't include JavaScript — these reports run server-side and may render to PDF.
- Prefer readable formatting over clever one-liners.

