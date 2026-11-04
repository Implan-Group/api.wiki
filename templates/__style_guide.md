# Impact API wiki style guide

The rules every page in the Impact API wiki follows. The page templates in `templates/` (`__endpoint_page.md`, `__overview_page.md`, and `__options_page.md`) are written to match this guide; start a new page from the one for its type.

---

## 1. What the wiki describes

- **Production only.** `master` describes what production does today. Changes that are only in a lower environment live on a branch until they ship.
- **Never document the Instant or Batch impact APIs.** The region batch builds under `/api/v1/region/build/batch/` are ordinary region endpoints and are documented.
- **No internal names.** No people, environment names other than production, internal hosts, ticket numbers, or internal repository names. The only host is `https://api.implan.com`.
- **The OpenAPI specification is the contract.** Routes, parameter names, types, and casing match `openapi/impact-api-v1.json` exactly. Routes are case-sensitive: a casing mismatch is a 404.

## 2. Page types

Every page is one of three types, each with a fixed skeleton.

**Overview page** (a section hub, such as Regions or Impacts): H1, description, 🔗 Links, page-level callouts, objects, options, then 🌐 Endpoints listing its endpoint pages.

**Endpoint page** (one or a few related endpoints): in this order.

1. `# Page Name`
2. A description: what the endpoint does and when to use it.
3. `#### 🔗 Links` (optional): IMPLAN Support articles and other references.
4. Page-level callouts (optional).
5. `---`
6. `## 🖽 The X Object` sections (optional), each with a property table.
7. `## 📋 X Options` sections (optional), each with an options table.
8. `---`
9. For each endpoint:
   1. `` # `METHOD /api/v1/path/{param}` ``
   2. Its description, including the behaviors a caller needs (status codes beyond 200, polling, limits).
   3. The parameter table.
   4. Endpoint-specific callouts (optional).
   5. `---`
   6. `## 🧾 Example`, then `#### 📤 Request` and `#### 📥 Response`.

**Options page** (a list of allowed values, such as Event Types): H1, description, `---`, `## 📋 X Options` with its table, then a `### Option` section per value where needed.

## 3. Titles and headings

- **The H1 is the page name, exactly as the file is named.** GitHub shows the file name as the page title and in search and the sidebar, so the H1 repeats it rather than renaming the page. Do not rename files: every `[[link]]` uses the file name.
- **Emoji headings use one space between the emoji and the words**, and these exact strings:
  - `#### 🔗 Links`
  - `## 🖽 The X Object` (a nested object is `#### 🖽 The X Object`)
  - `## 📋 X Options`
  - `## 🌐 Endpoints`
  - `## 🧾 Example`, then `#### 📤 Request` and `#### 📥 Response`
  - `#### 🏛️ Original` for the before-state on an update example
- Other section headings take an emoji only when they are one of the above. A new section heading gets no emoji (for example `#### Blank Templates`).
- Separate major sections with `---` on its own line, with a blank line above and below.

## 4. Routes

- Write every route as code: `` `METHOD /api/v1/path/{param}` ``, method in capitals, path exactly as in the OpenAPI spec.
- Placeholders are `{camelCase}`. Query parameters in a heading are shown as `?name={name}`.
- Examples use concrete values: `` `GET /api/v1/impact/status/17280` ``.

## 5. Tables

**Parameter tables:** `| Parameter | Spec | Type | Details |`.

- Spec is one of `route`, `query`, `body`, `header`, or `form`.

**Property tables:** `| Property | Type | Details |`. **Options tables:** `| Code | Name | Details |`.

**Types** come from one vocabulary:

- `int`, `float`, `str`, `bool`, `guid`, `date`, `json`, or `file`.
- `array[T]` names its element type.
- `str or int` for a value that takes either.
- An optional value ends in ❔ with no space, such as `int❔`. Never `int?`.
- A body whose filters are all required is shown as required, not ❔.

**Details:**

- Never empty: say what the value is, its allowed values, and its default.
- A required value with no default says so, and says what happens without it, as `dollarYear` on Groups does.
- Values the API accepts are listed in backticks: `Direct`, `Indirect`, and `Induced`.

## 6. Examples

- Everything under `📤 Request` and `📥 Response` sits in a blockquote.
- The request line comes first: ``> `POST /api/v1/impact/project` ``. A body follows in its own fenced block inside the quote.
- Fence JSON as ```` ```json ````, CSV as ```` ```csv ````, and plain text (status bodies, tokens, confirmations) as ```` ``` ```` with no language. A response with no body is ``> `200 OK` ``.
- JSON is valid, as written: no trailing commas, no comments. Shorten long arrays to two or three entries rather than writing `...`.
- JSON is indented with four spaces.
- Example values are fictional but realistic, and the same ids recur across a section's pages, such as Project `03be9dc4-bad7-4d9c-92f9-184c4388ad56`. Never paste a real token, account, or person's name; the sample token is the existing fake one.

## 7. Links

- **Link other wiki pages with `[[Page Name]]`**, or `[[Link text|Page Name]]` with the link text first and the page name second. No relative Markdown links such as `[Project](projects)`. No absolute wiki URLs.
- **Link a section with `[[Link text|Page Name#heading-id]]`**, where the id is the one GitHub gives the heading: lowercase, punctuation and emoji removed, and each space a hyphen. The space after a heading emoji stays, so `## 🖽 The Region Object` is `#-the-region-object` and `### HashId` is `#hashid`. Always give link text, because a bare `[[Page#heading-id]]` shows the raw anchor.
- **Inside a table cell, escape the pipe:** `[[Link text\|Page Name]]`. GitHub reads a bare `|` as the end of the cell, so the link breaks and the rest of the cell is lost.
- External links are full `https://` URLs. IMPLAN Support articles go under `#### 🔗 Links` and may also appear inline.
- Code and files in the Impact API repository link to the `main` branch, such as `https://github.com/Implan-Group/api/blob/main/openapi/impact-api-v1.json`.

**References.** Wiki pages are Markdown with GitHub's wiki links added, so both of GitHub's guides apply:

- [GitHub Flavored Markdown Spec](https://github.github.com/gfm/), and GitHub's [Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax), including its "Section links" rules for heading ids
- [Organizing information with tables](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables), which gives the `\|` escape
- [Editing wiki content](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content). It gives the link as `[[Nameofwikipage|Link Text]]`, page first. This wiki renders the opposite order, so follow the rule above: link text first, page name second.

## 8. Callouts

Use GitHub's alert types only, each for one purpose:

| Alert | Use for |
| --- | --- |
| `[!NOTE]` | Useful context the reader can skip. |
| `[!TIP]` | A better way to do something. |
| `[!IMPORTANT]` | Something the reader must do for the call to work. |
| `[!WARNING]` | Something that fails or misleads if ignored, such as a missing `dollarYear`. |
| `[!CAUTION]` | Something with lasting consequences, such as deleting a Project. |

Any other alert name is not a GitHub alert and renders as plain text.

## 9. Terminology

- **IMPLAN** in capitals, and **IMPLAN Cloud** for the web application. Product names inside URLs stay as the URL has them.
- **API names:** Impact API, and the OpenAPI specification.
- **IMPLAN concepts are capitalized as nouns:**
  - Aggregation Scheme, Industry Set, Household Set
  - Dataset, written as one word, never "Data Set" or "DataSet"
  - Data Year, Dollar Year
  - Region, Project, Event, Group, Impact Run, Event Template
- **Identifiers:** HashId, Urid, and UserModelId as prose names; the JSON field names (`hashId`, `urid`) in backticks.
- **Field names, values, and statuses** go in backticks exactly as the API sends them: `modelBuildStatus`, `Complete`, `UserCancelled`.
- **HTTP statuses:** code and reason on first mention (`404 Not Found`), the code alone after that.

## 10. Prose

- **Second person and present tense.** "Poll this endpoint every 15 seconds", not "the user should poll".
- **Short sentences, with the behavior first.** "An unknown HashId answers with an empty body, not `404 Not Found`."
- **Oxford comma, and ISO 8601 dates** (`2026-10-27`).
- **Every claim about API behavior is backed by** the OpenAPI spec, a live call, or the API's source.

## 11. File hygiene

- UTF-8, with one newline at the end of the file and no trailing spaces.
- File names are the page names, with spaces. A new page's name is unique across the whole wiki, because the wiki ignores folders.
