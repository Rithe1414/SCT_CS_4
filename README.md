# ⚠️ Educational Keylogger Tool

**SkillCraft Technology - Cybersecurity Internship Task 04**

📋 What It Does

This tool shows how keyloggers work by:
- Recording keys you press
- Saving them to a text file
- Adding timestamps to each session
- Showing what hackers might capture

🔧 Features

- **Safe Design** - Runs for limited time only
- **Clear Logs** - Easy to read output
- **Stop Control** - Press ESC to stop anytime
- **Session Info** - Shows start/end times
- **File Management** - View and clear logs

🚀 How To Use
 1. Install Required Library
```
pip install keyboard
```
 2. Run the Program
```
python keylogger.py
```
 3. Choose What To Do
- **Option 1:** Quick 30-second test
- **Option 2:** Set your own time
- **Option 3:** See what was recorded
- **Option 4:** Delete the log file
- **Option 5:** Read safety warnings again

 4. Stop Early
- Press **ESC** to stop before time ends
- Or press **Ctrl+C** in terminal

 📊 Example Output

```
🔴 KEYLOGGER STARTED
⏰ Will run for 30 seconds  
📁 Saving to: keylog.txt
⚠️  REMINDER: Only use on your own computer!

Key logged: h
Key logged: e  
Key logged: l
Key logged: l
Key logged: o
Key logged: [SPACE]
Key logged: [ENTER]

✅ KEYLOGGER STOPPED
```
 🛡️ Security Learning

This project teaches:
- **How keyloggers work** - Understanding the threat
- **Data capture methods** - What information is at risk
- **File logging** - How stolen data is stored
- **Detection awareness** - Recognizing suspicious behavior


 🔧 Technical Details

**Built with:**
- Python 3.x
- `keyboard` library for key detection
- `datetime` for timestamps
- File I/O for logging

System Requirements:**
- Windows/Mac/Linux
- Python 3.6+
- Admin/sudo permissions (may be needed)

 🎯 What I Learned

- How malicious software captures data
- The importance of system permissions
- File handling and data logging
- Ethical considerations in cybersecurity
- Real-time event processing

 🛠️ Troubleshooting

**"Permission denied" error:**
- Run as administrator (Windows)
- Use `sudo python keylogger.py` (Mac/Linux)

**"keyboard module not found":**
- Install with `pip install keyboard`

**Keys not recording:**
- Check if antivirus is blocking
- Ensure program has proper permissions

---

**⚠️ REMEMBER: With great power comes great responsibility!**

Use this knowledge to:
- Protect yourself from keyloggers
- Understand cybersecurity threats  
- Build better security systems
- Help others stay safe online

