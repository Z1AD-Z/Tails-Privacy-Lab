
# Verify Tails

## 1. Introduction

After downloading Tails, the next step is to verify the downloaded image.

Verification helps ensure that the file you downloaded matches the official Tails release and has not been corrupted or modified.

This is an important security step because a modified operating system image could contain malicious code.

Never skip verification before installing Tails on a USB stick.

## 2. Why Is Verification Important?

When downloading an operating system, several risks must be considered:

- The download may be incomplete.
- The file may become corrupted.
- An unofficial source may provide a modified image.
- A malicious actor may attempt to distribute a manipulated version.

Verification helps detect problems before the image is used.

It is an important part of maintaining the integrity and authenticity of the installation media.

## 3. Official Verification Method

Tails provides a verification mechanism through its official installation website.

Official page:

https://tails.net/install/

The browser-based verification method uses JavaScript to check the downloaded image against the expected official Tails release.

### 3.1. Verification Procedure

Follow these steps:

1. Open the official Tails installation page.
2. Navigate to the verification step.
3. Locate the button labeled **Select your download to verify**.
4. Select the USB image you downloaded.
5. Allow the browser to perform the verification.
6. Wait for the verification result.

The verification mechanism checks whether the selected download matches the expected official image.

### 3.2. Understanding the Result

<badge color="success">Successful verification</badge>

If verification succeeds, the downloaded image matches the expected official Tails image.

You can proceed to the installation process.

<badge color="danger">Verification failed</badge>

If verification fails:

- Confirm that you selected the correct USB image.
- Make sure you downloaded the latest Tails release.
- Check that the download completed successfully.
- Download the image again from the official website.
- Repeat the verification process.

Do not install an image that fails verification.

## 4. Advanced Verification: OpenPGP

For users familiar with cryptographic verification, Tails also provides an advanced installation procedure using OpenPGP signatures.

OpenPGP is a cryptographic standard used to verify the authenticity and integrity of files.

Tails signs its USB image using its official signing key.

The verification process involves:

1. Obtaining the official Tails signing key.
2. Verifying the authenticity of that key.
3. Obtaining the signature associated with the downloaded USB image.
4. Using GnuPG to verify the image against its signature.

This method requires additional knowledge of public-key cryptography and key verification.

Do not assume that downloading a public key from the same website is sufficient to establish its authenticity. The signing key must be verified through an appropriate trust process.

For detailed instructions, consult the official advanced installation guide:

https://tails.net/install/expert/

## 5. Verification vs. Checksum

A checksum is a value calculated from the contents of a file.

It can help detect whether a file differs from an expected version.

For example, SHA-256 produces a 256-bit hash value.

However, a checksum alone does not establish authenticity if the expected checksum comes from an untrusted source.

| Method | Purpose |
|---|---|
| Checksum comparison | Detects differences between file contents |
| Digital signature verification | Verifies that the file was signed by the holder of a trusted signing key |
| Tails browser verification | Checks the downloaded image against the expected official release |

The source and trustworthiness of the verification information matter.

## 6. Important Security Considerations

Keep the following points in mind:

- Always download Tails from its official website.
- Verify the downloaded image before installation.
- Make sure you select the correct image type.
- Do not ignore verification failures.
- Avoid using installation images from unofficial sources.
- Keep the original downloaded file until verification is complete.

Verification reduces the risk of using a corrupted or manipulated image, but it does not protect against every possible compromise of your computer or browser.

## 7. Verification Checklist

Before installing Tails, confirm the following:

- [ ] I downloaded Tails from the official website.
- [ ] I selected the USB image.
- [ ] I opened the official verification page.
- [ ] I selected the correct downloaded file.
- [ ] The verification process completed successfully.
- [ ] I did not ignore any verification warnings.

## 8. Summary

Verifying Tails is an essential step before installation.

It helps confirm that the downloaded image corresponds to the official release and has not been corrupted or modified.

The main points are:

- Download from the official Tails website.
- Use the official browser-based verification method.
- Understand the difference between checksums and digital signatures.
- Use OpenPGP verification if you need the advanced procedure.
- Never install an image that fails verification.

Once verification is successful, you can proceed with installing Tails on your USB stick.

## 9. Official Resources

- [Tails - Installation and Verification](https://tails.net/install/)
- [Tails - Advanced Installation](https://tails.net/install/expert/)
- [Tails - Security Warnings](https://tails.net/doc/about/warnings/index.en.html)
- [GnuPG Documentation](https://gnupg.org/documentation/)

## Navigation

[Previous: Download Tails](./2-Download-Tails.md)

[Back to Installation](./0-README.md)

[Next: Install Tails on a USB Stick](./4-Install-on-USB.md)
