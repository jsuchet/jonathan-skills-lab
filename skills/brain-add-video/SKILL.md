---
name: brain-add-video
description: "Process a YouTube or video URL into the second brain. Extracts transcript, metadata, and key points. Creates a structured video note with wiki-links."
argument-hint: "<YouTube URL>"
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Write, Edit, Bash, AskUserQuestion, WebFetch
---

# /brain-add-video <YouTube URL>

Process a video URL into a structured brain note. Extracts transcript via `yt-dlp`, summarizes content, and files the note in the appropriate category.

## Video URL Patterns

Recognized as video URLs:
- `youtube.com/watch?v=`
- `youtu.be/`
- `youtube.com/shorts/`
- `youtube.com/live/`
- `vimeo.com/`

## Steps

1. **Read `brain-config.md`** (taxonomy, tags, filing signals) and **`brain-config-rules.md`** (processing rules, video pipeline, MOC rules).

2. **Validate input** — confirm the argument is a video URL (matches one of the patterns above). If not a video URL, suggest using `/brain-add` instead and stop.

3. **Extract metadata** via yt-dlp:
   ```bash
   yt-dlp --skip-download --print title --print channel --print duration_string --print upload_date "<URL>"
   ```
   This returns 4 lines: title, channel, duration (e.g. "12:34"), upload date (YYYYMMDD).

4. **Extract transcript** via yt-dlp:
   ```bash
   yt-dlp --write-auto-sub --sub-lang "en.*" --sub-format vtt --skip-download --no-warnings -o "/tmp/brain-video-transcript" "<URL>"
   ```
   Then read the resulting `.vtt` file from `/tmp/`.

5. **Clean the transcript:**
   - Strip VTT headers and timestamp lines (lines matching `XX:XX:XX.XXX --> XX:XX:XX.XXX` or `WEBVTT` or `Kind:` or position/align metadata)
   - Remove duplicate consecutive lines (VTT often repeats lines across cue boundaries)
   - Join into readable paragraphs
   - If transcript is very long (>5000 words), work with the full text but focus the summary

6. **If transcript is available:**
   - Summarize the video in 2-3 sentences
   - Extract 5-10 key points as bullets
   - Pull out notable quotes (verbatim from transcript)
   - Identify actionable takeaways
   - Create 3-8 inline `[[wiki-links]]` for key concepts

7. **If transcript is NOT available** (yt-dlp finds no subtitles):
   - Use WebFetch on the URL to get the page metadata and video description
   - Create a lighter note from title + description + any available info
   - Set `status: seed` and add a note: "No transcript available — revisit to enrich manually"

8. **Determine category** by matching content against filing signals in brain-config.md. Most video content will likely land in:
   - `professional/ai-marketing` — marketing, content strategy, LinkedIn
   - `professional/tools-tech` — software tutorials, AI tools
   - `personal/learning` — educational content, courses
   - `personal/philosophy` — mindset, leadership, values

   Use the actual content to decide, not assumptions.

9. **Check for duplicates** — search brain for existing notes with the same source URL or very similar title. If found, suggest updating instead of creating.

10. **Create the note file:**
    - Path: `brain/{category}/{subcategory}/{kebab-case-title}.md`
    - Full YAML frontmatter:
      ```yaml
      ---
      title: "Video Title"
      type: video
      tags: [video, tag2, tag3]
      source: "https://youtube.com/watch?v=..."
      channel: "Channel Name"
      duration: "12:34"
      published: "2026-01-15"
      created: YYYY-MM-DD
      updated: YYYY-MM-DD
      status: seed
      category: professional
      related: []
      summary: "One-line summary"
      ---
      ```
    - Body structured per video template (Summary, Key Points, Notable Quotes, Takeaways, Action Items)
    - 3-8 inline `[[wiki-links]]` in the body text

11. **Check for connections:**
    - Grep across brain/ for notes sharing tags or referencing the same [[topics]]
    - If strong matches found, add to `related:` frontmatter (bidirectionally)

12. **Clean up** — remove temporary transcript files from `/tmp/brain-video-transcript*`

13. **Update index.md:**
    - Read `brain/index.md`
    - Add new entry in the appropriate category section: `- [[note-name]](category/subcategory/note-name.md) — One-line summary. Tags: tag1, tag2`
    - Update the note count in the header and the section header count
    - Update "Last updated: YYYY-MM-DD"

14. **Append to log.md (do NOT read the file — append only):**
    - Use Bash to append directly without reading:
      ```bash
      echo '## [YYYY-MM-DD] ingest | {note-title}
      Filed to: {category}/{subcategory}. Source: video ({channel}, {duration}). {X} wiki-links created.
      ' >> brain/meta/log.md
      ```

15. **Update hot cache:**
    - Rewrite `brain/meta/hot.md` with updated recent activity, brain shape, and current themes
    - Keep under ~500 words

16. **Confirm** with:
    ```
    🎬 Added to brain/{category}/{subcategory}/{filename}.md
    Video: {title} by {channel} ({duration})
    Tags: #tag1 #tag2 #tag3
    Links: [[topic1]], [[topic2]]
    Connected to: {count} existing notes
    Transcript: {yes/no}
    ```

## Error Handling

- If `yt-dlp` is not installed, tell the user to run `brew install yt-dlp` and stop.
- If `yt-dlp` fails entirely (network error, video unavailable), try WebFetch as fallback. If that also fails, create a minimal seed note with just the URL.
- If the video is very long (>1 hour), still process it but note the duration and focus the summary on the most substantive sections.
- If category is ambiguous, ask the user rather than guessing.

## Important

- Always read brain-config.md first.
- Do not create duplicate notes — search by source URL first.
- The `video` tag should always be included, plus 2-4 content-specific tags.
- Format the `published:` date as YYYY-MM-DD (convert from yt-dlp's YYYYMMDD format).
- Clean up /tmp/ transcript files after processing.
