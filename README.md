# ImgScene

ImgScene is a lightweight tool to arrange, transform, and save scenes made from multiple images.

You can use it to:

- **Move**, **rotate**, **flip**, and **layer** images

- Create masking **paths** using nodes

- **Save** and **reload** your scenes using a **.isc** file

This repository includes prebuilt releases for **macOS**, **Linux**, and **Windows**.

---

## Installing


### macOS

1 - Install dependencies using [Homebrew](https://brew.sh):
```bash
brew install glfw glew little-cms2
```

2 - Download and install ImgScene

```bash
curl -L https://github.com/Siamaster/ImgScene-Public/raw/refs/heads/main/mac/ImgScene.zip -o /tmp/ImgScene.zip && \
unzip -oq /tmp/ImgScene.zip -d /tmp && \
rm -rf /Applications/ImgScene.app /tmp/ImgScene.zip && \
mv /tmp/ImgScene.app /Applications/ && \
xattr -dr com.apple.quarantine /Applications/ImgScene.app
```

### Linux

```bash
sudo bash -c 'curl -L -o /tmp/imgscene.deb "https://raw.githubusercontent.com/Siamaster/ImgScene-Public/master/linux/ImgScene.deb" && apt install -y /tmp/imgscene.deb || apt --fix-broken install -y && rm /tmp/imgscene.deb'
```

### Windows

No dependencies needed. Just run **ImgScene.exe**.

## Manual

> **Note:**  
 On Windows/Linux, replace **⌘** with **Ctrl** for shortcuts.

### Supported file formats
You can open the following file types:

- **Images:** `*.jpg`, `*.jpeg`, `*.png`, `*.bmp`
- **Scene files:** `*.json`, `*.isc`

`.isc` files are json files.

### Open files

- **Drag & drop**
- **⌘ + O** (Open dialog)

### Save files
- **⌘ + S**
- **⌘ + Shift + S**  (Save As)

### Reload scene
- **⌘ + R**

### Copy / Paste
- **⌘ + C** - You can copy files or selected parts of your scene into the clipboard
- **⌘ + V** - Paste directly into your scene

### Fullscreen
- **F2** → Toggle
- **Esc** → Exit

### Browse image folders

- **[←] [→]** - Works only if you haven't transformed the image
- **⌘ + [←] [→]** - Works always, keeps transformations

### Select image and bring it to front

- **🖱L**

### Deselect

- **🖱R**
- **Q**

### Remove

- **Delete**
- **⌘ + ⌫**

### Select multiple images

- **Ctrl + 🖱L**

### Move frames and paths

- **Ctrl + 🖱️L drag**
- **🖱L + 🖱R drag**

### Pan/scroll image / resize frames / move node/smooth node handle

- **🖱️L drag**

### Zoom images

- **🖱Wheel**
- **＋/－** → finer control
- Hold **Ctrl** to affect frame

### Rotate images

- **R + 🖱L drag**
- **Shift + 🖱L drag**

### Flip images

- **F**

### Lock z-indices

- **L** → Toggle

### Reorder z-indices

- **Page up/down**

### Use paths

- **P** → Toggle
- **⌘ + Shift + F** → Reset path to frame bounds

### Fit frame over image (Wrap)

- **⌘ + Shift + W** 

### Insert smooth node

- **2x🖱L**
- **1 + 2x🖱L** → Cusp

### Select nodes

- **Ctrl + 🖱L** → Toggle
- **Shift + 🖱L** → Select all in path
- **Ctrl + A** → Select all in all paths

### Auto smooth (all selected smooth nodes)

- **S**
- **Alt + S** → Auto smooth all smooth nodes in all selected paths

### Convert to cusp/smooth node

- **1** → Cusp
- **2** → Smooth

### Undo / Redo

- **⌘ + Z**
- **⌘ + Shift + Z**