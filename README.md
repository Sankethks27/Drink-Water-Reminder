<div align="center">

# 💧 Drink Water Reminder

**A simple Python desktop notification tool to help you remember to stay hydrated.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Plyer](https://img.shields.io/badge/Library-Plyer-00AEEF?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Desktop-555555?style=for-the-badge)

</div>

## 📖 Overview

**Drink Water Reminder** is a lightweight Python script that reminds you to drink water with a desktop notification and a terminal message. It is useful when studying, coding, or working at a computer for long periods.

When launched, the script sends its first reminder immediately and then continues sending reminders **every 60 minutes** until you stop it.

## ✨ Features

- 🔔 **Desktop notifications** reminding you to drink water.
- ⏰ **Hourly reminders** using a 60-minute interval.
- 💻 **Terminal messages** alongside each notification.
- 🪶 **Minimal setup** with only one external Python dependency.
- 🔁 **Continuous operation** until you manually stop the script.

## 🛠️ Tech Stack

| Technology | Purpose |
| --- | --- |
| Python | Core programming language |
| `plyer` | Sends desktop notifications |
| `time` | Controls the interval between reminders |

## 🚀 Getting Started

### Prerequisites

- Python 3 installed on your computer
- `pip` available for installing Python packages
- A desktop environment that supports notifications through Plyer

### 1. Clone the repository

```bash
git clone https://github.com/Sankethks27/Drink-Water-Reminder.git
cd Drink-Water-Reminder
```

### 2. Install the required library

```bash
python -m pip install plyer
```

> On some systems, use `python3` instead of `python`.

### 3. Run the application

```bash
python main.py
```

A notification will appear as soon as the script starts, followed by another every hour.

### 4. Stop the application

Press **Ctrl + C** in the terminal where the script is running.

## ⚙️ How It Works

1. The program starts an infinite loop.
2. It prints `Please sip some water!` to the terminal.
3. Plyer sends a desktop notification titled **Please drink some water**, with the message **You need to drink some water**.
4. The script waits for 60 minutes.
5. The cycle repeats until the program is stopped.

### Reminder logic

```python
import time
from plyer import notification

while True:
    print("Please sip some water!")
    notification.notify(
        title="Please drink some water",
        message="You need to drink some water",
    )
    time.sleep(60 * 60)
```

## 📁 Project Structure

```text
Drink-Water-Reminder/
├── main.py       # Python reminder script
└── README.md     # Project documentation
```

## 📝 Notes

- The reminder interval is currently fixed at **one hour**. To change it, edit the `time.sleep(60 * 60)` expression in `main.py`.
- Keep the program running to continue receiving reminders.
- Desktop notifications depend on your operating system, notification settings, and Plyer's platform support.
- The project does not currently track water consumption or run automatically when your computer starts.

## 🔮 Possible Future Improvements

- Add customizable reminder intervals.
- Track daily water intake and hydration goals.
- Provide a graphical user interface.
- Add start, pause, and resume controls.
- Support automatic launch at system startup.

## 👤 Author

**Sanketh KS**  
GitHub: [@Sankethks27](https://github.com/Sankethks27)

---

<div align="center">

💧 **Stay hydrated, one reminder at a time!**

</div>

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
