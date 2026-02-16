```markdown
# Installation Guide

## System Requirements

**Software:**
- Python 3.8 or higher
- Windows, Linux, or macOS

**Hardware:**
- Computer with audio interface
- Radio with audio input/output
- (Optional) USB PTT relay module

## Installation Steps

### Step 1: Install Python

**Windows:**
1. Download from https://www.python.org/downloads/
2. Run installer
3. ✓ Check "Add Python to PATH"
4. Click "Install Now"

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install python3 python3-pip
```

**macOS:**
```bash
brew install python3
```

### Step 2: Download Soft Repeater Box

**Option A: Download ZIP**
1. Go to https://github.com/nhscan/soft-repeater-box
2. Click "Code" → "Download ZIP"
3. Extract to folder

**Option B: Git Clone**
```bash
git clone https://github.com/nhscan/soft-repeater-box.git
cd soft-repeater-box
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

**If that fails, try:**
```bash
pip install pyaudio numpy pyserial pyttsx3 requests
```

**Note:** On Linux, you may need:
```bash
sudo apt-get install portaudio19-dev python3-pyaudio
```

### Step 4: Run Software

```bash
python soft_repeater_box.py
```

**First time:** GUI will open and create default config file.

## Building Executable (Optional)

See [Building EXE](Building-EXE) for creating standalone .exe file.

## Next Steps

- [Quick Start Tutorial](Quick-Start)
- [Hardware Setup](Hardware-Setup)
- [First Time Configuration](First-Time-Setup)

---
[⬅️ Back to Home](Home)
```
