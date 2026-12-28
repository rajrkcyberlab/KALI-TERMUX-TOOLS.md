
# 📸 EXIFTOOL – Metadata Analysis Tool

**Tool Number:** 49  
**Category:** Digital Forensics & OSINT  
**Platform:** Windows / Linux / macOS  
**Developer:** Phil Harvey

## 📌 About ExifTool

ExifTool is a powerful metadata reading and editing tool.

It helps users examine metadata inside images,
documents, audio files and other supported formats.

## ⭐ Features

- Image metadata extraction
- GPS metadata inspection
- Camera information
- Date and time information
- File metadata analysis
- Metadata editing
- Digital forensic investigation

## 🔗 Official Resources

- Website: https://exiftool.org/
- GitHub: https://github.com/exiftool/exiftool

## 💻 Installation – Kali Linux

Update packages:

```bash
sudo apt update
```

Install ExifTool:

```bash
sudo apt install libimage-exiftool-perl -y
```

Check version:

```bash
exiftool -ver
```

## 🔍 Basic Usage

Read image metadata:

```bash
exiftool photo.jpg
```

Show GPS metadata:

```bash
exiftool -GPS:all photo.jpg
```

Read metadata from a folder:

```bash
exiftool ./photos/
```

## 🪟 Windows

Download the Windows version from the official
ExifTool website and follow its installation guide.

## 📱 Termux

Check package availability:

```bash
pkg search exiftool
```

Availability can vary by Termux environment.

## 🧪 Learning Practice

1. Use your own photograph.
2. Examine its metadata.
3. Check camera and date information.
4. Review whether location information is present.
5. Remove private metadata before sharing photos when appropriate.

## ⚠️ Disclaimer

Only examine files you own or have permission to analyze.
Be careful when sharing photos containing location metadata.

**Project:** RK CYBER LAB
