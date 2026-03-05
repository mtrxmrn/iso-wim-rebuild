# Windows Image Servicing Guide (DISM)

This guide explains how to integrate update packages into a Windows `.wim` image using **DISM**.

## Prerequisites

- Run **PowerShell or Command Prompt as Administrator**
- Ensure **DISM** is available (included in Windows)
- Have sufficient disk space (10–20 GB recommended)

## Working Directory

All files will be stored in the following directory:

```
E:\WinImage
```

Recommended structure:

```
E:\WinImage
├── install.wim
├── Mount
└── Updates
```

- `install.wim` — Windows image file
- `Mount` — temporary mount location
- `Updates` — folder containing `.cab` or `.msu` update packages

---

# Step 1 — Create Mount Directory

Create the mount folder if it does not exist.

```powershell
New-Item -ItemType Directory -Path E:\WinImage\Mount -Force
```

---

# Step 2 — Check Available Image Indexes

A WIM may contain multiple Windows editions. Identify the index you want to modify.

```powershell
dism /Get-WimInfo /WimFile:E:\WinImage\install.wim
```

Example output:

```
Index : 1
Name  : Windows 11 Pro
Version : 10.0.22631
```

Take note of the **Index number**.

---

# Step 3 — Mount the Windows Image

Mount the selected image index to the mount directory.

```powershell
dism /Mount-Wim /WimFile:E:\WinImage\install.wim /Index:1 /MountDir:E:\WinImage\Mount
```

The image contents will now be accessible through:

```
E:\WinImage\Mount
```

---

# Step 4 — Add Update Packages

Integrate all packages located in the `Updates` folder.

```powershell
dism /Image:E:\WinImage\Mount /Add-Package /PackagePath:E:\WinImage\Updates
```

DISM will process all `.cab` and `.msu` files in the directory.

---

# Step 5 — Commit Changes and Unmount

Save the changes and unmount the image.

```powershell
dism /Unmount-Wim /MountDir:E:\WinImage\Mount /Commit
```

---

# Result

The updates are now integrated into:

```
E:\WinImage\install.wim
```

This updated WIM can now be used to create or rebuild a Windows installation ISO.

---

# Notes

- The `Mount` directory **must be empty before mounting**.
- If you want to cancel changes:

```powershell
dism /Unmount-Wim /MountDir:E:\WinImage\Mount /Discard
```

- Always ensure the image is **unmounted properly** before modifying it again.

---