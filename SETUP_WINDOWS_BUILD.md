# Setting Up Automatic Windows Build

## Option 1: GitHub Actions (Recommended - Free)

This will automatically build the Windows .exe file every time you push to GitHub.

### Step 1: Create a GitHub Repository

1. Go to https://github.com/new
2. Name it `zcrawler`
3. Make it public or private (both work)
4. Click "Create repository"

### Step 2: Upload Your Files

Upload these files to your new repository:
- `zcrawler.py` (the cleaned source code)
- `requirements.txt`
- `zcrawler_windows.spec`
- `.github/workflows/build-windows.yml` (the workflow file)

You can do this by:
- Drag and drop on the GitHub website, OR
- Using Git commands:
```bash
git clone https://github.com/YOUR_USERNAME/zcrawler.git
cd zcrawler
# Copy the files here
git add .
git commit -m "Initial commit"
git push origin main
```

### Step 3: Get Your Windows Executable

1. Go to your GitHub repository
2. Click the "Actions" tab
3. Wait for the workflow to complete (about 2-3 minutes)
4. Click on the completed workflow run
5. Scroll down to "Artifacts" section
6. Download `zcrawler-windows` - this contains your `zcrawler.exe`

The .exe file will also be attached to a new Release automatically.

---

## Option 2: Use a Free Online Build Service

### Gitpod (Free tier available)

1. Go to https://gitpod.io
2. Sign up with GitHub
3. Create a new workspace
4. Upload your files
5. Run the build commands

### Replit (Free tier available)

1. Go to https://replit.com
2. Create a new Python repl
3. Upload your files
4. Install PyInstaller and build

---

## Option 3: Ask a Teammate with Windows

If any of your teammates has a Windows computer, they can build it in 5 minutes:

1. Install Python from https://python.org
2. Open Command Prompt
3. Run:
```batch
pip install pyinstaller
pip install requests beautifulsoup4 lxml tldextract urllib3
python -m PyInstaller zcrawler_windows.spec --clean
```
4. The `zcrawler.exe` will be in the `dist` folder

---

## Files Included

The `.github/workflows/build-windows.yml` file is already configured to:
- Build on every push to main/master
- Create a release with the .exe attached
- Upload the artifact for download

This is completely free and runs on GitHub's servers.
