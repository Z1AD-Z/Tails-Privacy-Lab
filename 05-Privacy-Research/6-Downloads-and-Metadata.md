# Downloads and Metadata

Downloading a file is not simply about obtaining its visible content. Files can also contain metadata that describes how, when, or by whom they were created or modified.

---

## What Is Metadata?

> Metadata is information about a file or piece of content rather than the main content itself.

| File Type | Possible Metadata |
|---|---|
| Image | Camera model, date, GPS location |
| PDF | Author, creation date, software |
| Document | Author, revision information |
| Audio | Artist, album, software |
| Video | Recording device, timestamps, encoding information |

> The metadata available depends on the file format and the software that created or modified the file.

---

## Why Metadata Matters

Metadata can sometimes reveal:

- Location
- Dates and times
- Software used
- Device information
- Author information
- Document history
- Relationships between files

```text
File
 ↓
Visible Content
 +
Metadata
 ↓
Additional Information
 ↓
Potential Privacy Exposure
```

---

## Downloads and Privacy

A downloaded file can contain information unrelated to your network connection.

```text
Website
   ↓
Download File
   ↓
File saved in Tails
   ↓
File contains metadata
   ↓
Metadata may reveal information
```

Using Tor does not automatically remove metadata from files downloaded from websites.

---

## Tails and Downloaded Files

Tails can provide a privacy-oriented environment for handling files, but:

- Tails does not automatically make every downloaded file safe.
- Tails does not automatically remove all metadata.
- A file can contain sensitive information.
- Opening a file can involve applications or network connections.

> [!WARNING]
> Do not assume that a file downloaded through Tor is anonymous.
> The file itself may contain information that can identify its origin,
> creator, device, or other details.

---

## Common File Risks

| Risk | Example |
|---|---|
| Metadata | GPS coordinates in an image |
| Personal information | Author name in a document |
| Hidden content | Comments or revision information |
| Malicious content | A harmful or untrusted file |
| External connections | An application loading remote resources |

---

## Safe Download Practices

```text
[ ] Download only files you actually need
[ ] Treat unknown files as untrusted
[ ] Check the source of the file
[ ] Avoid opening suspicious files
[ ] Understand that metadata may exist
[ ] Store sensitive files carefully
[ ] Delete files that are no longer needed
```

File deletion is not the same as guaranteed secure erasure.

---

## Metadata and Research

Metadata can also be useful for legitimate research, such as:

- Understanding when a document was created
- Identifying the software used to create a file
- Checking whether two files share common properties
- Evaluating the provenance of a document

Metadata should be treated as evidence to evaluate, not automatically as proof of authenticity.

---

## Privacy Mental Model

```text
Download
   ↓
File
   ├── Visible Content
   ├── Metadata
   └── Possible Embedded Information
            ↓
      Privacy Considerations
```

---

## Quick Knowledge Check

1. What is metadata?
2. What types of information can image metadata contain?
3. Does Tor automatically remove file metadata?
4. Why should downloaded files be treated as untrusted?
5. Why should metadata not automatically be considered proof of authenticity?

---

## Navigation

[← Cookies & Sessions](./5-Cookies-and-Sessions.md)

[Next → Safe Research Practices](./7-Safe-Research-Practices.md)