# DISM WIM Mount Guide

## 1. Check Existing Mounted Images

```powershell
dism /Get-MountedWimInfo
```

Expected result if clean:

```
No mounted images found.
```

---

## 2. Mount install.wim

```powershell
dism /Mount-Wim /WimFile:E:\WinImage\install.wim /Index:6 /MountDir:E:\WinImage\Mount
```

---

## 3. Make Changes to the Image

Example operations:

- Add drivers
- Add packages
- Remove components
- Modify files

---

## 4. Save Changes (Commit)

```powershell
dism /Unmount-Wim /MountDir:E:\WinImage\Mount /Commit
```

---

## 5. Discard Changes (Optional)

Use this instead of commit if you don't want to save edits.

```powershell
dism /Unmount-Wim /MountDir:E:\WinImage\Mount /Discard
```

---

# Troubleshooting

## Error: `0xc1420127`
Image already mounted.

Check mounts:

```powershell
dism /Get-MountedWimInfo
```

Unmount existing mount:

```powershell
dism /Unmount-Wim /MountDir:<MountDir> /Discard
```

---

## Status: `Needs Remount`

Remount image:

```powershell
dism /Remount-Wim /MountDir:<MountDir>
```

Then unmount normally.

---

## Cleanup Stale Mounts

```powershell
dism /Cleanup-Wim
```

---

# Quick Workflow

```powershell
dism /Get-MountedWimInfo
dism /Mount-Wim /WimFile:E:\WinImage\install.wim /Index:6 /MountDir:E:\WinImage\Mount
dism /Unmount-Wim /MountDir:E:\WinImage\Mount /Commit
```
