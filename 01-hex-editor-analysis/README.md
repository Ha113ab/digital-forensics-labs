# Hexadecimal Analysis of a Text File Using a Hex Editor

**Tools:** Notepad++ · Hex Editor plugin
**Focus:** Byte-level file analysis — offsets, hex-to-ASCII mapping, line endings, file signatures

## What I did

I examined a plain text file at the byte level using the Hex Editor plugin in Notepad++ to build a hands-on understanding of how file content is actually stored. Instead of trusting what a text editor displays, I read the raw bytes: the offset column, the hexadecimal byte values, and the ASCII interpretation side by side.

## Method

1. **File creation** — Created a simple text file (`Sample.txt`) containing two lines: "Cyber Forensics" and "Digital Investigation."
2. **Hex view** — Opened the file in the Hex Editor plugin and studied its three-pane layout: offsets, hex byte values, and ASCII characters.
3. **Hex-to-ASCII mapping** — Verified that each hex pair maps to one character — for example, "Cyber" appears as `43 79 62 65 72`, where `43` is "C."
4. **Line-ending analysis** — Identified the `0D 0A` (CR/LF) byte pair between the two lines, the Windows newline signature.
5. **Modification experiment** — Changed a single byte (`43` → `44`) and reopened the file: "Cyber" became "Dyber," demonstrating exactly how a one-byte change alters content.

## Key findings

- Offsets (e.g., `00000010` = byte 16) pinpoint the exact location of data inside a file — essential for documenting evidence and extracting artifacts.
- Plain text files have no magic-number header, unlike JPEG or PDF files, which can be identified by their hex signatures regardless of extension.
- CRLF line endings are a small but real forensic clue about the operating system a file was created on.

## Takeaway

A single altered byte changes the evidence. That is why forensic work relies on write-blockers and forensic imaging — and why hex analysis is the foundation for verifying file authenticity, detecting tampering, and finding data that surface-level tools never show.

📄 Full write-up: [document.md](document.md)


**Full document as PDF:** [document.pdf](document.pdf)
