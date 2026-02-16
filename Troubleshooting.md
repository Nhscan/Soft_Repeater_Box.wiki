```markdown
# Troubleshooting

## Common Issues

### Software Won't Start

**Error: "Python not found"**
```
Solution:
1. Install Python from python.org
2. Make sure "Add to PATH" was checked
3. Restart computer
4. Try again
```

**Error: "No module named 'pyaudio'"**
```
Solution:
pip install pyaudio numpy pyserial pyttsx3 requests
```

### Audio Issues

**No Audio Input**
```
Check:
✓ Correct input device selected?
✓ Radio connected to computer?
✓ Audio cables plugged in?
✓ Windows recording device enabled?

Try:
→ Audio Devices tab → try different devices
→ Windows Sound Settings → check recording devices
→ Increase input gain slider
```

**No Audio Output**
```
Check:
✓ Correct output device selected?
✓ Radio connected?
✓ Volume not muted?

Try:
→ Audio Devices tab → try different devices
→ Increase output gain slider
→ Check Windows volume mixer
```

**Distorted Audio**
```
Solution:
→ Lower input gain (too high causes distortion)
→ Lower output gain
→ Check for clipping (level meters red)
→ Keep levels around 50-80%
```

### PTT Issues

**PTT Not Activating**
```
Check:
✓ USB relay connected?
✓ Correct serial port selected?
✓ Relay actually working? (LED on relay module)

Try:
→ PTT Settings tab → try different serial ports
→ Test relay with manual click
→ Use VOX mode instead
```

**More:** [Complete Troubleshooting Guide](Troubleshooting-Complete)

---
[⬅️ Back to Home](Home)
```