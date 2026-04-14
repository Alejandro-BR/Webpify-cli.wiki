# Usage Guide

Learn how to use Webpify CLI to convert your images to WebP format. This guide covers all available commands and options.

## 📋 Table of Contents
- [Interactive Mode](#interactive-mode)
- [Command-Line Options](#command-line-options)
- [Usage Examples](#usage-examples)
- [Advanced Usage](#advanced-usage)
- [Tips & Best Practices](#tips--best-practices)



## 🖥️ Interactive Mode

Run Webpify without any flags to enter interactive mode:

```bash
webpify
```

Interactive mode provides a user-friendly menu where you can:
- Browse and select source folders
- Choose output destination
- Configure conversion options
- Monitor conversion progress

> **Note:** Interactive mode is not available in Docker. Use `--auto` or `--input` instead.



## ⚙️ Command-Line Options

### Input & Output

#### `--input "<path>"`
Automatically converts all images in the specified folder.

**Description:**
- Processes all supported image formats in the directory
- Maintains folder structure in output
- Can be combined with `--output` flag

**Examples:**
```bash
webpify --input "path/to/images"
webpify --input "./src/assets"
webpify --input "C:\Users\YourName\Pictures"
```



#### `--output "<path>"`
Sets a custom folder to save the converted WebP images.

**Description:**
- Creates output directory if it doesn't exist
- Can be combined with:
  - `--input`
  - `--auto`
  - **Interactive mode**

**Examples:**
```bash
webpify --input "./images" --output "./dist/webp"
webpify --auto --output "./optimized"
webpify --output "./webp-exports"
```



### Automation

#### `--auto`
Automatically converts all images in the current working directory without displaying the menu.

**Description:**
- Processes all images in the current directory recursively
- No user interaction required
- Perfect for CI/CD pipelines and batch processing

**Examples:**
```bash
webpify --auto
webpify --auto --output "./output"
```



### Localization

#### `--es`
Switches the interface language to Spanish.

**Description:**
- Changes all menu text and messages to Spanish
- Can be combined with any other flag
- Affects both interactive and command-line output

**Examples:**
```bash
webpify --es
webpify --input "./images" --es
webpify --auto --es
```



### Information

#### `--about`
Displays information about the author and Webpify project.

```bash
webpify --about
```

Shows:
- Author information
- Project repository link
- License information
- Version details



#### `--version` or `-V`
Shows the current installed version of Webpify.

```bash
webpify --version
webpify -V
```


#### `--help` or `-h`
Displays help information and all available commands.

```bash
webpify --help
webpify -h
```


## 💡 Usage Examples

### Basic Examples

**Convert images in a folder:**
```bash
webpify --input "./photos"
```

**Convert all images in current directory:**
```bash
webpify --auto
```

**Convert images interactively:**
```bash
webpify
```

### Intermediate Examples

**Convert images with custom output:**
```bash
webpify --input "./assets/images" --output "./build/webp"
```

**Batch processing with auto mode:**
```bash
webpify --auto --output "./dist/optimized"
```

**Interactive mode in Spanish:**
```bash
webpify --es
```

### Advanced Examples

**Process multiple directories:**
```bash
# Process first batch
webpify --input "./photos/2024" --output "./dist/photos/2024"

# Process second batch
webpify --input "./photos/2023" --output "./dist/photos/2023"
```

**Automated CI/CD pipeline:**
```bash
# In scripts/convert-images.sh
webpify --auto --output "./public/images/webp"
```

**Directory structure:**
```bash
# Before conversion
├── images/
│   ├── photo1.jpg
│   ├── photo2.png
│   └── subfolder/
│       └── photo3.jpg

# Run conversion
webpify --input "./images" --output "./web-images"

# After conversion
web-images/
├── photo1.webp
├── photo2.webp
└── subfolder/
    └── photo3.webp
```



## 🚀 Advanced Usage

### Combining Flags

You can combine multiple flags in a single command:

```bash
# Auto conversion with custom output in Spanish
webpify --auto --output "./dist" --es

# Input with output and Spanish
webpify --input "./images" --output "./webp" --es
```

### Using in Scripts

**Bash script:**
```bash
#!/bin/bash
echo "Converting images..."
webpify --auto --output "./dist/images"
echo "✅ Conversion complete!"
```



## 💎 Tips & Best Practices

### Path Handling

✅ **Do:**
```bash
# Use quotes for paths with spaces
webpify --input "path/with spaces/images"

# Use relative paths for portability
webpify --input "./src/assets"
```

❌ **Avoid:**
```bash
webpify --input path/with spaces/images  # ❌ Will fail
webpify --input C:\absolute\windows\path  # Platform-specific
```

### Performance Optimization

- **Use `--auto` for batch processing** - Faster than interactive mode
- **Organize folders efficiently** - Group images by type/size
- **Use dedicated output folders** - Prevents accidental overwrites
- **Monitor disk space** - WebP files are smaller but need temporary space during conversion

### Quality Preservation

- Webpify automatically optimizes quality/compression
- Original images are never modified
- All conversions are non-destructive
- Check output quality before deleting originals

### Automation Best Practices

```bash
# Good: Clear intent, easy to debug
webpify --input "./source/images" --output "./dist/images" --auto

# With error handling
webpify --auto --output "./dist/images" && echo "✅ Success" || echo "❌ Failed"
```


## ⚠️ Important Notes

- **Paths with spaces:** Always wrap paths in double quotes (`" "`)
- **File permissions:** Ensure you have read/write permissions for source and output folders
- **Docker limitation:** Interactive mode requires a terminal; use `--auto` or `--input` instead
- **Batch operations:** Use `--auto` for faster processing in scripts
- **Output preservation:** Existing files are overwritten; use separate output directories for safety


## 🆘 Need Help?

```bash
# Display all available options
webpify --help

# Check your installed version
webpify --version

# Learn about the project
webpify --about
```
