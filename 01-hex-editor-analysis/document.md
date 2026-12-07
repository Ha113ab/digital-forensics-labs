# Hexadecimal Analysis of a Text File Using a Hex Editor

Author: Haileab T. Bekele

## Introduction

Hexadecimal representation is important in cybersecurity and digital forensics because it helps investigators view and analyze the raw data of digital files. Unlike standard text editors that show only readable characters, hexadecimal editors reveal the byte-level structure of files. This capability is vital in forensic investigations where file extensions, metadata, or visible content may mislead or be intentionally changed.

The purpose of this assignment is to familiarize myself with hexadecimal notation by examining a file using a hex editor. I selected a plain text file and analyzed it using the Hex Editor plugin in Notepad++. This paper documents my observations during the examination, explains how hexadecimal values correspond to ASCII characters, and discusses the importance of hexadecimal analysis in digital forensics and cybersecurity investigations.

## Tools and Methodology

The main tool used for this analysis was Notepad++, an open-source text editor, along with its Hex Editor plugin. The hex editor allows files to be viewed in three main sections: offset values, hexadecimal byte values, and ASCII character representation.

I created a simple text file named Sample.txt using Notepad++. The file contained the following content:

> Cyber Forensics
>
> Digital Investigation

After saving the file, I opened it in hexadecimal view using the Hex Editor plugin. This allowed me to directly observe the file's binary structure and character encoding.

## Observations and Findings

### File Structure and Offset Values

When viewed in hexadecimal format, the file was divided into rows labeled with offset values like 00000000 and 00000010. These offsets represent the byte position in the file, measured in hexadecimal. For example, 00000000 indicates the start of the file, while 00000010 represents byte 16 in decimal.

Offset values are particularly important in digital forensics because they help investigators find the specific location of data within a file. This accuracy is necessary when documenting evidence, extracting files, or identifying hidden or manipulated data.

### Hexadecimal and ASCII Representation

The central column of the hex editor showed hexadecimal byte values, with each pair of hexadecimal digits representing one byte of data. For example, the word "Cyber" appeared as:

43 79 62 65 72

Each hexadecimal value directly corresponds to an ASCII character. The hex value 43 represents the letter "C," 79 represents "y," and so on. This relationship confirms that the text file uses standard ASCII encoding.

On the right side of the hex editor, the ASCII interpretation of the file content was visible. Readable characters appeared normally, while non-printable characters showed as dots. This side-by-side view helps investigators quickly identify readable content while analyzing the raw data.

### Line Break Analysis

Between the two lines of text, the hexadecimal values 0D 0A were noted. These values represent a carriage return (CR) and line feed (LF), respectively. This combination is commonly used by Windows systems to indicate a new line in text files.

The presence of CRLF line endings suggests that the file was created or edited on a Windows system. In forensic investigations, such details can help establish the origin of a file or the operating system used by a suspect or system under investigation.

### File Header Characteristics

Unlike binary file formats like JPEG or PDF files, the text file did not have a distinct file header or "magic number." This is expected behavior for plain text files, as they rely on character encoding instead of structured headers. This observation highlights the difference between plain text files and more complex binary formats, which can often be identified by their hexadecimal signatures regardless of file extension.

### Integrity and Modification Experiment

To better understand the relationship between hexadecimal values and file content, I modified a single hexadecimal byte. The hex value 43, which represents the letter "C" in "Cyber," was changed to 44, corresponding to the letter "D." After saving the file and reopening it in standard text view, the word appeared as "Dyber."

This experiment showed how even a single-byte change can alter the file content. In a forensic context, such changes can undermine the integrity of evidence. This highlights the importance of write-blocking tools and forensic imaging when handling digital evidence.

## Importance of Hexadecimal Analysis in Digital Forensics

Hexadecimal analysis is a fundamental skill in digital forensics and cybersecurity. It allows investigators to verify file authenticity, find hidden data, detect tampering, and analyze files beyond their surface appearance. Attackers may disguise harmful files by changing their extensions, but hexadecimal headers and byte patterns often reveal the file's true nature.

Understanding hexadecimal representation also aids in tasks like malware analysis, data recovery, and memory forensics. The ability to interpret raw data enables cybersecurity professionals to investigate incidents with greater accuracy and confidence.

## Conclusion

This exercise offered hands-on experience with hexadecimal analysis by examining a simple text file using a hex editor. The analysis demonstrated how file content is stored at the byte level, how hexadecimal values map directly to ASCII characters, and how system-specific features like line endings can be identified through hex inspection.

Through this process, I realized that hexadecimal analysis is a vital skill for digital forensic investigators. Even basic files can provide valuable information when examined at the binary level. This foundational knowledge serves as a stepping stone toward more advanced forensic techniques and cybersecurity investigations.
