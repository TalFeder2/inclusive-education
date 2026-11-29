# Info portal — Where we are now

Information portal for the International M.Ed. in Inclusive Education for At-Risk
Children and Youth, Oranim Academic College.

The page shows, for each course: the unit it has reached, what to do now, the next
thing due, and when the next update is expected. Below that is a media section for
articles and videos, with one piece featured each week.

Live at **https://talfeder2.github.io/inclusive-education/**

## How to update it

Everything on the page comes from **`status.json`**. Nothing else needs touching.

Any field you leave empty (`""`) disappears from the card — the page shows nothing
rather than a placeholder.

1. Open `status.json` on GitHub.
2. Click the pencil icon (Edit this file).
3. Change the text between the quotation marks.
4. Click **Commit changes**.

The live page updates within about a minute.

### The notice

`notice`, at the very top of the file, is the blue box above the courses — use it for
something that applies to the whole programme, such as which day material goes up.
Set it to `""` and the box disappears.

### Course fields

| Field | What goes in it |
|:--|:--|
| `en` | The course name. |
| `who` | The lecturer, and the teaching assistant if there is one. |
| `unit` | The unit the course is on, e.g. `Unit 5`. Short values are set large. |
| `now` | One or two sentences on what students should be doing. |
| `due` | The next thing due, e.g. `Assignment 2, 30 November`. |
| `next` | When the next update is expected. Either a date as `YYYY-MM-DD`, which shows with a countdown, or plain words, which show exactly as you write them. |
| `updated` | The date you confirmed this card, as `YYYY-MM-DD`. **Change this every time you change anything else**, or the card will keep saying it was updated days ago. |

### Media fields

Each entry in `media` is one article or video. The first one in the list is the
featured piece and is marked "This week", so to change the feature, put the new
entry first.

| Field | What goes in it |
|:--|:--|
| `title` | The headline, as the outlet wrote it. |
| `source` | The outlet, e.g. `Chalkbeat New York`. |
| `byline` | The author. Leave empty if there is none. |
| `date` | The publication date, written however you like, e.g. `12 November 2026`. |
| `url` | The link. It must start with `http://` or `https://`, or it will not appear as a link. |
| `note` | One or two sentences on what the piece reports. |

Strip tracking text from a link before pasting it — anything after a `?`, such as
`?utm_source=...`, can be deleted.

## If the page stops loading

The usual cause is a missing comma or quotation mark in `status.json`. Dates in
`next` and `updated` must be written year first (`2026-12-03`); any other format
shows as not set.

### Zoom meetings

Add a `zoom` block to a course and it appears in the **Live sessions** section
under the four cards, with a Join button:

```json
"zoom": {
  "when": "Sunday 29 November, 20:00 (Jerusalem time)",
  "url": "https://oranim-ac-il.zoom.us/j/..."
}
```

Delete the whole `zoom` block when the meeting is over. With no meetings set on
any course, the Live sessions section disappears by itself.

A link posted here is public — anyone who finds the page can use it. Ask the
lecturer to switch on the Zoom waiting room before you publish one.

### Who to write to

Add a `contacts` list to a course and it appears as the last row on the card,
each name with a clickable address:

```json
"contacts": [
  { "name": "Dr. Danny Glick", "email": "danny.glick@oranim.ac.il" },
  { "name": "Or Malca", "role": "practice (TA)", "email": "or.malca@oranim.ac.il" }
]
```

`role` is optional. Use institutional addresses only — this page is public, so a
personal address published here is exposed to the whole web.
