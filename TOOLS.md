# Gonggongilgam MCP server — tool reference

Gonggongilgam (공공일감) lets an AI app search Korean public bid notices, read their attachments, and keep the user's own searches, favorites and company details.

| | |
|---|---|
| Server | `https://work-api.00data.kr/mcp` (Streamable HTTP) |
| Tool version | 0.11.0 |
| Tools | 14 — 8 read, 3 write, 3 sensitive write |
| Language | Tool descriptions, notices and results are in Korean |
| Result format | One Markdown text block per call. `view_document_page` adds one image |
| Coverage | Notices published by Narajangteo and Nurijangteo (Public Procurement Service), the defense procurement system (DAPA), and the e-procurement sites of LH, K-water, KEPCO and KOGAS |

The server does not submit bids, register bidders, take payments or move money. It writes only to the signed-in user's own Gonggongilgam account.

## Access

- **Sign-in**: OAuth 2.1 authorization code flow with PKCE (S256). Client ID Metadata Documents and Dynamic Client Registration are both supported. Request the scopes `mcp` and `offline_access`; without `offline_access` no refresh token is issued. Every tool needs a signed-in user.
- **Account**: a free Gonggongilgam account, created with Kakao or Google sign-in. The user also verifies a Korean mobile phone number once, on the connect screen.
- **Permissions**: on the consent screen the user turns read, save and delete on or off for this connection. Turning save and delete off makes the connection read-only. The user can change the permissions or disconnect at any time at `https://work.00data.kr/me/settings`, and a change applies to the next call.
- **Discovery**: `https://work-api.00data.kr/.well-known/oauth-authorization-server` and `https://work-api.00data.kr/.well-known/oauth-protected-resource/mcp`

## Tools at a glance

| Tool | What it does | Class | Changes user data | Permission |
|---|---|---|---|---|
| `search_notices` | Finds notices that match conditions | Read | May store the `intent` sentence (see [Data](#data)) | read |
| `get_notice` | Shows one notice in full | Read | No | read |
| `read_document` | Reads one attachment as Markdown | Read | No | read |
| `view_document_page` | Shows one page of a PDF as an image | Read | No | read |
| `find_similar_notices` | Finds similar notices and past award results | Read | No | read |
| `my_filters` | Lists the user's saved searches | Read | No | read |
| `my_favorites` | Lists favorite folders, notices and memos | Read | No | read |
| `my_profile` | Shows the saved company details | Read | No | read |
| `save_filter` | Creates or replaces a saved search | Write | Yes, can overwrite | save |
| `save_favorite` | Adds or moves a favorite, or edits its memo | Write | Yes, can overwrite | save |
| `save_profile` | Changes the saved company details | Write | Yes, can overwrite or remove lines | save |
| `delete_filter` | Deletes a saved search | Sensitive write | Yes, cannot be undone | delete |
| `remove_favorite` | Removes a notice and its memo from a folder | Sensitive write | Yes, cannot be undone | delete |
| `delete_favorite_folder` | Deletes a folder with its notices and memos | Sensitive write | Yes, cannot be undone | delete |

MCP annotations: read tools have `readOnlyHint: true`. Write and sensitive write tools have `readOnlyHint: false` and `destructiveHint: true`, because each of them can overwrite or delete something the user saved. Only `read_document` and `view_document_page` have `openWorldHint: true`: they download the public attachment from the issuing agency's site when called.

## Read tools

### `search_notices`

Finds notices that match the given conditions. By default it returns open notices, newest first, 50 per page.

| Input | Type | Notes |
|---|---|---|
| `intent` | string, **required**, up to 500 characters | The work the user is looking for and their situation, in one sentence. Used to add open notices with a similar meaning that the conditions missed. Stored only as described in [Data](#data) |
| `code` | string | Scope: `goods`, `con` (construction), `svc` (services), or a category code from an earlier result. All three if omitted |
| `q` | string, up to 60 characters | Keywords matched against the title, agency, notice number and summary |
| `openOnly` | boolean | Default `true`. Set `false` to include closed notices and their results |
| `sort` | `recent`, `deadline`, `qualify`, `price`, `priceAsc` | Default `recent` |
| `page`, `limit` | integer; `20`, `50` or `100` | Default page 1, 50 rows |
| `filter_id` | integer | Starts from a saved search. Any condition given with it replaces only that condition |
| Conditions | see [Search conditions](#search-conditions) | All optional |

**Returns** the applied conditions, the total count, counts per category with sample titles, and a table with title, notice number, agency, amount, deadline, award method, eligibility limits, status and a link to each notice. Page 1 ends with up to five open notices that are close in meaning to `intent`.

### `get_notice`

| Input | Type | Notes |
|---|---|---|
| `id` | string, **required** | Notice number, for example `R26BK01850483` |
| `detail` | `core` or `full` | Default `core`. `full` adds the complete AI analysis and source excerpts |

**Returns** two clearly separated parts. The first is the data published by the agency: amounts, deadlines, schedule, eligibility, attachment list and, for closed notices, the award result and contract. The second is an AI-made summary and scoring table, marked as a first draft to check against the attachments. If the user saved a head office region or licenses, one line compares them with the notice's limits.

### `read_document`

| Input | Type | Notes |
|---|---|---|
| `id` | string, **required** | Notice number |
| `index` | integer, **required** | Attachment number from the `get_notice` attachment list |
| `page` | integer | Default 1. Long documents are split at about 40,000 characters |

**Returns** the full text as Markdown with tables kept, not a summary. The first page includes the outline and the page count. Reads HWP, HWPX, PDF, Word, Excel, PowerPoint (PPTX) and ZIP files. For a PDF whose text cannot be extracted, use `view_document_page`. The original file is not stored.

### `view_document_page`

For PDFs whose text cannot be extracted, such as scanned paper or pages where the letters are drawn as pictures.

| Input | Type | Notes |
|---|---|---|
| `id` | string, **required** | Notice number |
| `index` | integer, **required** | Attachment number from the `get_notice` attachment list |
| `page` | integer | Default 1 |

**Returns** one page as a WebP image, with the total page count. Each page counts as one call. If the text can be read, it points to `read_document` instead.

### `find_similar_notices`

| Input | Type | Notes |
|---|---|---|
| `id` | string, **required** | The notice to compare with |
| `code`, `openOnly` and conditions | same as `search_notices` | Optional. If given, a list of similar notices within those conditions is added |

**Returns** five lists: open notices with similar meaning, open notices with the same category and entry conditions, open notices with a similar budget, notices from the same agency, and finished similar notices with their winners, award prices and opening dates.

### `my_filters`

No input. **Returns** each saved search with its name, id, conditions, current count, number of new notices and a web link.

### `my_favorites`

| Input | Type | Notes |
|---|---|---|
| `folder` | string | Folder name. All folders if omitted |
| `sort` | `recent`, `deadline`, `added` | Default `recent` |

**Returns** folders with their notices, deadlines, status, memos and links.

### `my_profile`

No input. **Returns** the head office region, licenses, the user's own search instructions and saved company facts. Each line shows who wrote it (the user or the AI) and when.

## Write tools

### `save_filter`

Creates a saved search, or changes one when `id` is given. The search also appears on the website, which marks new matching notices.

| Input | Type | Notes |
|---|---|---|
| `id` | integer | The saved search to change. Omit to create a new one |
| `name` | string, up to 40 characters | Required when creating |
| `code` | string | Scope. Required when creating |
| Conditions | see [Search conditions](#search-conditions) | `progressDiv` does not apply: saved searches cover open notices only |

**Side effects**: when changing, giving any condition replaces all stored conditions. Creating is not idempotent: calling it twice makes two saved searches. **Limit**: 20 per account. **Returns** the saved conditions, the current count and a web link.

### `save_favorite`

| Input | Type | Notes |
|---|---|---|
| `id` | string, **required** | Notice number |
| `folder` | string | Folder name. The default folder if omitted. A new name creates the folder |
| `memo` | string, up to 5,000 characters | Replaces the existing memo. An empty string clears it |
| `from_folder` | string | Moves the notice, with its memo, from this folder |

**Limits**: 50 folders and 3,000 favorites per account. **Returns** what was saved and a web link.

### `save_profile`

Changes only the fields that are given. Company facts are meant to be saved when the user asks for it or agrees to it.

| Input | Type | Notes |
|---|---|---|
| `region` | string | Head office province or city. An empty string clears it |
| `licenses` | string array, up to 30 | **Replaces the whole list.** An empty array clears it |
| `remember` | string array | Company facts to add, 200 characters each |
| `forget` | integer array | Line numbers of facts to remove. Only lines written by the AI can be removed |
| `rule` | string array | Search instructions the user asked to have written down, 200 characters each. This tool cannot change or delete existing instructions |

**Limits**: 50 facts and 50 instructions. If a license name cannot be matched to exactly one entry, nothing is saved and candidates are returned. **Returns** a line for each change.

## Sensitive write tools

These cannot be undone. Ask the user to confirm before each call.

| Tool | Input | Effect |
|---|---|---|
| `delete_filter` | `id` (integer, **required**) | Deletes one saved search, also from the website |
| `remove_favorite` | `id` (string, **required**), `folder` (string) | Removes the notice and its memo from the folder. If the notice is in several folders and `folder` is missing, nothing is removed and the folders are listed |
| `delete_favorite_folder` | `folder` (string, **required**) | Deletes the folder with its notices and memos. The default folder cannot be deleted |

## Search conditions

Shared by `search_notices`, `find_similar_notices` and `save_filter`. All are optional.

| Group | Inputs |
|---|---|
| Category | `cats`, `notCats` (category codes, up to 10 each) |
| Words | `qNot` (title words to exclude, up to 10), `product`, `noticeNo` |
| Stage and dates | `stage` (notice, pre-announcement or all), `within` (deadline within 3, 7 or 30 days), `minDaysLeft` (at least 3, 7 or 14 days left), `posted` (last 2, 7, 30, 90 or 180 days), `postedFrom`, `postedTo` (`YYYY-MM-DD`), `qualifyOpenOnly` |
| Amount | `minPrice`, `maxPrice` (KRW) |
| Eligibility | `region`, `regionNone`, `industry`, `industryNone`, `bidLimitNone`, `resultCompNone`, `jointOk` |
| Award and contract | `method`, `bidMethod`, `contractMethods`, `contractType`, `priceMethod`, `excludeSuui`, `excludeSolo`, `progressDiv` (result of closed notices) |
| Agency and source | `agency`, `agencyScope`, `source` |
| Other | `includeCanceled`, `electronicOnly`, `renoticeOnly`, `hasAttachment`, `includeMall`, `includeMas`, `excludeInternational`, `excludeForeign` |

Exact allowed values are in each tool's input schema (`tools/list`).

## Errors and limits

Problems a user or an AI can fix are returned as a normal tool result with `isError: true` and a Korean explanation, not as an HTTP error.

| Situation | Response |
|---|---|
| Missing, expired or revoked token | HTTP 401 with `WWW-Authenticate` pointing to the protected resource metadata |
| Sign-up not finished, or phone not verified | `isError` with a link to finish it |
| Permission turned off for this connection | `isError` naming the permission and where to turn it on |
| Usage limit reached | `isError` with the time it resets |
| Unknown notice number, saved search, folder or category code | `isError`; where possible with the valid choices |
| Attachment could not be downloaded or read | `isError` with the reason |
| Request body over 256 KB | HTTP 413 |

- **Usage limit**: free accounts can make 1,000 tool calls per month, resetting on the 1st at 00:00 Korean time. Paid accounts have a higher monthly limit and a daily limit. The limit belongs to the account and is shared by every connected AI app.
- **Not counted**: calls refused before doing any work, such as an unknown notice number, a missing permission or an attachment that could not be read. A search with no matches is counted.
- **Rate**: `read_document` and `view_document_page` together accept 60 calls per minute per account.

## Data

- The server receives only the arguments of a tool call. It does not receive the conversation.
- **`search_notices` uses the `intent` sentence** to find notices with a similar meaning. To compare meaning, the sentence may be sent to NVIDIA (United States), which turns it into numbers.
- **Storing that sentence to improve the service**: for a new Claude connection this is off until the user turns on "서비스 개선 돕기" (Help improve the service) on the connect screen. Connections from other apps, and Claude connections made before this choice existed (December 30, 2026), store it; Claude users can turn it off under connected AI apps in settings. A stored sentence is deleted one year after it was last used, and at once when the user deletes the account.
- Saved searches, favorites, memos and company details stay until the user deletes them or the account. After account deletion, company details are deleted at once. Favorites and saved searches are kept separately for one year and are not used in the service.
- Privacy policy: https://work.00data.kr/privacy · Terms: https://work.00data.kr/terms

Gonggongilgam is not operated by the Public Procurement Service or any other public agency.

Support: https://work.00data.kr/support
