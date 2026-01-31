# zcrawler - Web Crawler Application

A standalone web crawler with GUI that searches for specified keywords in URLs, content, and redirects on websites.

## Features

- **Web Scraping**: Uses BeautifulSoup for HTML parsing
- **Multi-threaded Crawling**: Configurable crawl modes (Quick, Standard, Complete)
- **Tkinter GUI**: Easy-to-use graphical interface
- **CSV Export**: Save results to CSV files
- **Cross-platform**: Works on both Windows and Linux

## Download

### Pre-built Executables

| Platform | File | Size |
|----------|------|------|
| Linux | `zcrawler` | ~35 MB |
| Windows | `zcrawler.exe` | Build yourself (see below) |

## Usage

### Linux

1. Download the `zcrawler` file
2. Make it executable:
   ```bash
   chmod +x zcrawler
   ```
3. Run it:
   ```bash
   ./zcrawler
   ```

### Windows

1. Download the `zcrawler.exe` file
2. Double-click to run

### From Source (Any Platform)

If you prefer to run from Python source:

1. Install Python 3.8 or higher
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the application:
   ```bash
   python zcrawler.py
   ```

## Building from Source

### Build on Windows

1. Install Python 3.8+ from https://python.org
2. Open Command Prompt in the project folder
3. Run:
   ```batch
   build_windows.bat
   ```
4. The executable will be in the `dist` folder

### Build on Linux

```bash
pip install -r requirements.txt
pip install pyinstaller
python -m PyInstaller zcrawler.spec --clean
```

The executable will be in the `dist` folder.

## How to Use

1. **Enter Website URL**: Type or paste the website URL you want to crawl
2. **Select Keyword**: Choose from predefined keywords or enter a custom one
3. **Select Crawl Mode**:
   - **Quick**: Crawls up to 5 pages (fast testing)
   - **Standard**: Crawls up to 150 pages (recommended)
   - **Complete**: Crawls up to 5000 pages (thorough)
4. **Click "Run"**: Start the crawling process
5. **View Results**: Matches will be displayed in the results area
6. **Save Results**: Click "Save Results" to export to CSV

## Crawl Modes

| Mode | Pages | Best For |
|------|-------|----------|
| Quick | 5 | Testing, small sites |
| Standard | 150 | Most websites |
| Complete | 5000 | Large sites, thorough analysis |

## Output Format

The CSV export includes:
- `source_url`: The page where the match was found
- `matched_url`: The URL containing the keyword
- `keyword`: The matched keyword
- `location_type`: Where the keyword was found (URL, content, redirect)
- `element`: HTML element type
- `attribute`: HTML attribute
- `content_sample`: Preview of the content
- `timestamp`: When the match was found

## System Requirements

### Linux
- Any modern Linux distribution (Ubuntu 18.04+, CentOS 7+, etc.)
- 64-bit processor
- ~50 MB disk space
- Internet connection

### Windows
- Windows 7 or higher
- 64-bit processor
- ~50 MB disk space
- Internet connection

## Troubleshooting

### Linux: "Permission denied" error
Run: `chmod +x zcrawler`

### Linux: "No such file or directory" error
Make sure you're in the correct directory or use the full path.

### Windows: "Windows protected your PC"
Click "More info" then "Run anyway". This is a standard warning for unsigned executables.

### Application won't start
- Check your internet connection
- Ensure you have sufficient disk space
- Try running from terminal/command prompt to see error messages

## License

This is free software for unlimited usage by your team.

## Dependencies

- Python 3.8+
- requests
- beautifulsoup4
- lxml
- tldextract
- urllib3
