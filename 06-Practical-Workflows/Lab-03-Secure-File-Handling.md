# Secure File Handling

> A practical workflow for downloading, reviewing, storing, and removing files safely in Tails.

"Secure" here means careful and privacy-conscious handling, not a guarantee that every file is safe.

---

## Objective

This workflow teaches how to:

- Decide whether a file is actually needed
- Download files carefully
- Verify the source
- Treat downloaded files as untrusted
- Understand metadata
- Store only necessary information
- Remove unnecessary files

---

## Before Downloading

```text
Do I need this file?
       ↓
      Yes
       ↓
Is the source trustworthy?
       ↓
      Yes
       ↓
Do I understand the file type?
       ↓
      Yes
       ↓
Download
```

> If the answer to any question is uncertain, stop and investigate before downloading.

---

## Download Workflow

```text
Find File
   ↓
Verify Source
   ↓
Check File Type
   ↓
Download
   ↓
Treat as Untrusted
```

- Prefer official or trustworthy sources.
- Be cautious with unexpected downloads.
- Do not open files simply because they were downloaded successfully.
- Avoid downloading unnecessary files.

---

## File Types

| File Type | Example | Privacy/Safety Consideration |
|---|---|---|
| PDF | Report | May contain metadata |
| Image | JPG/PNG | May contain metadata |
| Document | DOCX/ODT | May contain author or revision information |
| Archive | ZIP | May contain multiple files |
| Executable | EXE/AppImage/etc. | Treat as potentially untrusted |

---

## Metadata

> A file can contain information beyond its visible content.

```text
File
 ├── Visible Content
 ├── Metadata
 └── Embedded Information
```

Possible metadata includes author, creation date, modification date, software, device information, and location information.

[Downloads and Metadata](../05-Privacy-Research/Downloads-and-Metadata.md)

---

## Handling Sensitive Files

> If a file contains sensitive information, consider whether it needs to be stored at all and whether Persistent Storage is appropriate.

```text
Sensitive File
     ↓
Is it necessary?
   ↙       ↘
 Yes        No
 ↓           ↓
Store       Delete
Carefully
```

---

## Persistent Storage

```text
Temporary Session
       ↓
Data normally does not persist after shutdown

Persistent Storage
       ↓
Selected data can remain between sessions
```

> Only store information in Persistent Storage when there is a clear reason to retain it.

[Persistent Storage](../04-Persistent-Storage/README.md)

---

## File Review

Before keeping a file, ask:

```text
Is the source trustworthy?
Is the file actually needed?
Does it contain sensitive information?
Does it contain metadata?
Does it need to remain stored?
```

These questions help reduce unnecessary information retention.

---

## Cleanup

```text
Research Complete
       ↓
Review Files
       ↓
Keep Necessary Files
       ↓
Remove Unnecessary Files
       ↓
Review Persistent Storage
       ↓
Shutdown Tails
```

> File deletion should not be interpreted as a guarantee of forensic erasure.

---

## Complete Checklist

```text
### Before Download
[ ] File is necessary
[ ] Source is understood
[ ] File type is known

### During Handling
[ ] File treated as untrusted
[ ] Metadata considered
[ ] Sensitive information identified

### Before Shutdown
[ ] Unnecessary files removed
[ ] Required files stored appropriately
[ ] Persistent Storage reviewed
[ ] Tails shutdown safely
```

---

## Important Reminder

> [!WARNING]
> Tails can provide a privacy-oriented environment, but it does not make
> every downloaded file safe or automatically remove metadata. Always consider
> the source, content, metadata, storage location, and purpose of a file.

---

## Quick Knowledge Check

1. Why should a file be considered untrusted after downloading?
2. What types of information can metadata contain?
3. Why should unnecessary files be removed?
4. When might Persistent Storage be appropriate?
5. Does deleting a file guarantee complete erasure?

---

## Navigation

[← Privacy Research Session](./Lab-02-Privacy-Research-Session.md)

[Next → Temporary Work Session](./Lab-04-Temporary-Work-Session.md)