
# Lab 03 — Secure File Handling

## 1. Lab Overview

This lab focuses on handling downloaded files safely in Tails.

You will explore file identification, metadata inspection, integrity verification, and appropriate storage practices.

The objective is to understand how files can expose information and how to reduce risks when downloading, inspecting, and storing them.

### Objectives

By completing this lab, you should be able to:

- Identify different file types.
- Inspect basic file properties.
- Understand file metadata.
- Calculate SHA-256 hashes.
- Understand the importance of file integrity verification.
- Apply safe file storage practices.

### Requirements

- A USB drive containing Tails.
- A computer capable of booting from USB.
- An Internet connection.
- Tor Browser.
- A sample file from a trusted source.

## 2. Start Tails

1. Insert the Tails USB drive.
2. Restart the computer.
3. Boot from the USB drive.
4. Complete the Welcome Screen.
5. Connect to the Tor network.

For detailed instructions:

- [Boot from USB](../02-Installation/5-Boot-from-USB.md)
- [Welcome Screen](../03-First-Steps/1-Welcome-Screen.md)
- [Connect to Tor](../03-First-Steps/2-Connect-to-Tor.md)

## 3. Download a Sample File

1. Open Tor Browser.
2. Visit a trusted website.
3. Download a sample file.
4. Save it in the appropriate temporary location.
5. Do not open the file yet.

Prefer harmless sample files from official documentation or trusted educational sources.

Avoid downloading executable files or unexpected attachments for this exercise.

## 4. Identify the File Type

Open a terminal and navigate to the directory containing the downloaded file.

Use the `file` command:

```bash
file sample.pdf
```

Example output:

```text
sample.pdf: PDF document
```

The command identifies the file type based on its contents and characteristics.

Do not rely exclusively on a file extension because it can be misleading.

## 5. Inspect Basic File Information

Use the following command:

```bash
ls -lh sample.pdf
```

This displays information such as:

- File permissions.
- File size.
- Modification time.
- File name.

This information provides a basic overview of the downloaded file.

## 6. Inspect File Metadata

Metadata can reveal information that is not immediately visible in the file's main content.

For example, images may contain EXIF information, while documents may contain author details and creation dates.

If ExifTool is available, inspect an image:

```bash
exiftool sample.jpg
```

For PDF documents, if `pdfinfo` is available:

```bash
pdfinfo sample.pdf
```

Review the output and identify any potentially sensitive information.

Tool availability may vary depending on the Tails version.

For additional information:

- [Downloads and Metadata](../05-Privacy-Research/6-Downloads-and-Metadata.md)

## 7. Calculate a SHA-256 Hash

A cryptographic hash can help verify whether a file matches a trusted reference.

Use:

```bash
sha256sum sample.pdf
```

Example output:

```text
e3b0c44298fc1c149afbf4c8996fb924... sample.pdf
```

The displayed hash is calculated from the file contents.

If the original publisher provides an authentic SHA-256 checksum, compare the two values.

A matching hash confirms that the file contents match the reference value. It does not independently prove that the file is safe.

## 8. Understand Safe File Storage

Tails provides a temporary working environment.

Files saved outside Persistent Storage are generally lost when Tails shuts down.

If files need to be retained:

1. Open Persistent Storage if it has already been configured.
2. Store the necessary files in an appropriate Persistent Storage location.
3. Keep the encryption passphrase private.
4. Avoid retaining unnecessary sensitive information.

Persistent Storage protects saved data through encryption, but files are accessible while the storage is unlocked.

For additional information:

- [Persistent Storage](../04-Persistent-Storage/0-README.md)
- [Encrypted Data](../04-Persistent-Storage/3-Encrypted-Data.md)

## 9. Remove Unnecessary Files

If the downloaded file is no longer needed:

1. Close applications using the file.
2. Open the file manager.
3. Locate the downloaded file.
4. Delete it.
5. Empty the trash if necessary.

Remember that deleting a file does not guarantee forensic erasure from every type of storage device.

Do not treat deletion as a substitute for encryption or appropriate storage practices.

## 10. Practical Checklist

### Before Downloading

- [ ] Verify that the website is trustworthy.
- [ ] Confirm that the file is required.
- [ ] Avoid unexpected attachments.
- [ ] Prefer official download sources.

### During Inspection

- [ ] Identify the file type.
- [ ] Review basic file properties.
- [ ] Inspect metadata when appropriate.
- [ ] Calculate a SHA-256 hash.
- [ ] Compare the hash with an authentic reference when available.

### After Inspection

- [ ] Decide whether the file needs to be retained.
- [ ] Store required files appropriately.
- [ ] Remove unnecessary temporary files.
- [ ] Shut down Tails properly.

## 11. Lab Observations

Record your results:

| Test | Result |
|---|---|
| File name | |
| File type | |
| File size | |
| Metadata inspected | |
| SHA-256 calculated | |
| Trusted reference available | |
| File retained or deleted | |

Answer the following questions:

1. Why should you verify a file's type instead of trusting its extension?
2. What kind of information can image metadata expose?
3. What is the purpose of a SHA-256 hash?
4. Does a matching hash guarantee that a file is safe?
5. What happens to files stored outside Persistent Storage when Tails shuts down?
6. Why is encryption important when retaining sensitive files?

## 12. Lab Conclusion

In this lab, you practiced identifying downloaded files, inspecting metadata, calculating SHA-256 hashes, and understanding secure storage.

You learned that safe file handling involves more than downloading files through Tor.

File sources, integrity, metadata, storage, and retention must all be considered when working in a privacy-focused environment.

## 13. References

- [Tails Official Website](https://tails.net/)
- [Tails Documentation](https://tails.net/doc/)
- [GNU Coreutils Documentation](https://www.gnu.org/software/coreutils/manual/)
- [ExifTool Documentation](https://exiftool.org/)

## 14. Navigation

- [← Previous: Lab 02 — Privacy Research Session](./Lab-02-Privacy-Research-Session.md)
- [Back to Practical Workflows](./0-README.md)
- [Next → Lab 04: Temporary Work Session](./Lab-04-Temporary-Work-Session.md)
- [Back to Main README](../README.md)
