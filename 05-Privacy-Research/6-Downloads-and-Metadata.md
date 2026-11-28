
# Downloads and Metadata

## 1. Introduction

Downloading files is a common activity during online research. However, files can contain information that users may not notice.

This information is called metadata.

Metadata describes characteristics of a file, such as its creation date, author, software used, or modification history.

Understanding metadata is important when handling files in privacy-conscious environments.

## 2. What Is Metadata?

Metadata is information about a file rather than the main content itself.

Depending on the file format, metadata may include:

- File name.
- File type.
- File size.
- Creation date.
- Modification date.
- Author name.
- Software used to create the file.
- GPS coordinates.
- Camera information.

Not every file contains all these fields.

## 3. Examples of Metadata

### 3.1 Image Metadata

Images may contain EXIF metadata.

Depending on the camera and settings, EXIF information can include:

- Camera manufacturer and model.
- Date and time the image was captured.
- Camera settings.
- GPS coordinates.
- Image dimensions.

Sharing an image without reviewing its metadata may unintentionally expose information about where or when it was created.

### 3.2 Document Metadata

Office documents and PDFs may contain information such as:

- Author name.
- Organization.
- Creation date.
- Modification date.
- Software used.
- Document properties.

Some documents may also contain comments, revision history, or hidden content.

### 3.3 Archive Metadata

Compressed archives can contain information about their contents.

For example, archive entries may include:

- File names.
- Directory structures.
- File sizes.
- Timestamps.

An archive may therefore reveal more information than expected through its contents and structure.

## 4. Privacy Risks Associated with Downloads

Downloading files can introduce several risks.

### 4.1 Metadata Exposure

A file may reveal personal or organizational information through its metadata.

### 4.2 Malicious Files

Files obtained from untrusted sources may contain malicious content or exploit vulnerabilities in applications used to open them.

### 4.3 External Identifiers

Some downloaded documents may contain external links, embedded resources, or tracking elements.

Opening such files in certain applications may trigger network requests.

### 4.4 Accidental Information Disclosure

A file may contain more information than its visible content suggests.

For example, a document may include comments, previous edits, or hidden information.

## 5. Safe Downloading Practices in Tails

When downloading files during a privacy-conscious session:

- Prefer official and trusted sources.
- Verify file integrity when checksums or digital signatures are provided.
- Avoid opening unexpected or suspicious files.
- Use appropriate applications to inspect files.
- Avoid uploading private documents to unknown online services.
- Review metadata before sharing files.
- Keep sensitive files in encrypted Persistent Storage when they must be retained.
- Remove unnecessary downloaded files before shutting down.

Tails provides a temporary working environment, but it does not automatically make every downloaded file safe.

## 6. Inspecting File Metadata

Metadata inspection depends on the file format and available tools.

On Linux, the `file` command can identify a file's type:

```bash
file document.pdf
```

To inspect basic file information:

```bash
ls -lh document.pdf
```

For images, if ExifTool is available, use:

```bash
exiftool image.jpg
```

This may display information such as camera details, timestamps, and GPS coordinates when present.

For PDF documents, metadata can be inspected with tools such as:

```bash
pdfinfo document.pdf
```

Tool availability may vary depending on the Tails version and installed applications.

## 7. Understanding File Hashes

A cryptographic hash is a fixed-length value calculated from file contents.

It can help verify whether a downloaded file matches a trusted reference.

For example, Linux provides `sha256sum`:

```bash
sha256sum tails.img
```

The resulting SHA-256 hash can be compared with a value published by the official source.

A matching hash indicates that the file contents match the reference value, assuming the reference itself is authentic.

A hash alone does not prove that a file is safe or trustworthy.

## 8. Practical Exercise

### Exercise: Inspect File Metadata

1. Start Tails.
2. Connect to the Tor network.
3. Download a sample image from a trusted source.
4. Open a terminal.
5. Identify the file type:

```bash
file image.jpg
```

6. Inspect its basic file information:

```bash
ls -lh image.jpg
```

7. If ExifTool is available, inspect its metadata:

```bash
exiftool image.jpg
```

8. Identify any information that could reveal details about the file's origin or creation.
9. If you do not need the downloaded file, remove it before shutting down.

Use a sample image rather than a personal photograph.

## 9. Key Takeaways

- Metadata describes information about a file.
- Images may contain EXIF information, including GPS coordinates.
- Documents may contain author details and revision information.
- Downloaded files can contain malicious content.
- File hashes help verify integrity but do not guarantee safety.
- Inspect metadata before sharing sensitive files.
- Tails provides privacy protections, but safe file handling remains the user's responsibility.

## 10. Navigation

- [← Previous: Cookies and Sessions](./5-Cookies-and-Sessions.md)
- [Next → Safe Research Practices](./7-Safe-Research-Practices.md)
- [Back to Privacy Research](./0-README.md)
- [Back to Main README](../README.md)
