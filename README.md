# Telegram-Integrated-System-Monitor-on-AWS-EC2

Monitoring system health is crucial for any cloud infrastructure. This guide walks through creating a real-time monitoring solution on an AWS EC2 instance that sends system metrics and alerts directly to Telegram.

## 1️⃣ Prerequisites
- An AWS EC2 instance (Ubuntu recommended)
- Python 3.x installed
- A Telegram account and a Telegram bot
- Basic familiarity with Linux commands

## 2️⃣ Create a Telegram Bot
1. Open Telegram and search for BotFather.
2. Start a chat and create a new bot:
```
/newbot
```
3. Follow the prompts to get a Bot Token.
4. Note down your Chat ID (you can get it by messaging your bot and using a small Python script or tools like @userinfobot).

## 3️⃣ Install Required Python Packages
SSH into your EC2 instance and install necessary packages:
```
sudo apt update
sudo apt install python3-pip -y
pip3 install psutil requests schedule
```
- psutil: To fetch system metrics like CPU, memory, disk, and network usage
- requests: To send HTTP requests to Telegram API
- schedule: To run periodic monitoring tasks

## 4️⃣ Python Script for Monitoring
Create a Python script system_monitor.py:
```
import psutil
import requests
import schedule
import time

# Telegram bot credentials
BOT_TOKEN = 'YOUR_BOT_TOKEN'
CHAT_ID = 'YOUR_CHAT_ID'
TELEGRAM_URL = f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage"

def send_telegram_message(message):
    payload = {'chat_id': CHAT_ID, 'text': message}
    requests.post(TELEGRAM_URL, data=payload)

def monitor_system():
    cpu = psutil.cpu_percent(interval=1)
    memory = psutil.virtual_memory().percent
    disk = psutil.disk_usage('/').percent

    message = (
        f"📊 *EC2 System Metrics*\n"
        f"CPU Usage: {cpu}%\n"
        f"Memory Usage: {memory}%\n"
        f"Disk Usage: {disk}%"
    )

    send_telegram_message(message)

    # Example alert
    if cpu > 80:
        send_telegram_message(f"⚠️ High CPU Usage Alert: {cpu}%")
    if memory > 85:
        send_telegram_message(f"⚠️ High Memory Usage Alert: {memory}%")
    if disk > 90:
        send_telegram_message(f"⚠️ High Disk Usage Alert: {disk}%")

# Schedule the monitoring every 5 minutes
schedule.every(5).minutes.do(monitor_system)

print("🚀 System monitor started...")

while True:
    schedule.run_pending()
    time.sleep(1)
```

## 5️⃣ Run the Monitor
Start the monitoring script:
```
python3 system_monitor.py
```
- You will start receiving metrics and alerts on Telegram every 5 minutes.
- Customize thresholds and frequency as per your requirements.

## 6️⃣ Optional: Run as a Background Service
To ensure the script runs continuously, you can use tmux, screen, or create a systemd service.

Example using tmux:
```
sudo apt install tmux -y
tmux new -s monitor
python3 system_monitor.py
```
Detach with Ctrl+b then d. The script will continue running in the background.

## ✅ Benefits of This Setup
- Real-time monitoring: Stay updated on system health without logging into the server.
- Lightweight: Minimal overhead on EC2 instance.
- Custom alerts: Define thresholds for CPU, memory, and disk.
- Telegram notifications: Instant push messages on mobile or desktop.

## 7️⃣ Next Steps
- Integrate network metrics like bandwidth usage.
- Add log monitoring to detect errors or unusual activity.
- Extend to monitor multiple EC2 instances using the same bot.
- Combine with AWS CloudWatch for advanced metrics and historical data.
