# Build it from scratch

This guide takes you from an empty box of parts to a working station and dashboard. Do the parts in order. Each part ends with a check so you know it worked before you move on.

You will set up four things:

1. The **website and database** (Render for the website, about $7 a month; Supabase free plan for the database; code on GitHub).
2. The **Raspberry Pi** with its sensors.
3. The **phone alerts**.
4. The **backup watchdogs**.

Allow a weekend. Use your own passwords and keys everywhere; the ones in the repository are placeholders.

---

## 0. Parts

| Part | Notes |
|---|---|
| Raspberry Pi (any model with WiFi, e.g. Pi Zero 2 W, 3 or 4) + power supply + microSD card (16 GB or more) | Official power supply recommended |
| DHT22 temperature and humidity sensor (the 3-pin board version has a built-in resistor) | If yours has 4 bare pins, add a 10 k ohm resistor between the data pin and 3.3 V |
| Veinasa XS-WSDS01 wind sensor (RS485 version) | See [WIND_SENSOR.md](WIND_SENSOR.md) |
| USB-to-RS485 adapter | Plugs into the Pi |
| 12 V DC power supply, 1 A or more | Powers the wind sensor only |
| Screw terminal strip, small flat screwdriver, multimeter | |
| 3 jumper wires (female-to-female) for the DHT22 | |
| Weatherproof box(es), cable glands, and Cat6 cable if the wind sensor sits far from the Pi | See WIND_SENSOR.md |
| A phone | For the ntfy app |

Accounts needed: GitHub (free), Render (about $7 a month for an always-on web service; a free plan exists but sleeps when idle), Supabase (free plan), UptimeRobot (optional, free), and the free ntfy app. See "What it costs" in the [README](../README.md).

---

## 1. The website and database

### 1.1 Get the code

1. Create a GitHub account if you do not have one.
2. Open the project page, <https://github.com/gittmaster/tritown-monitor>, and press **Fork** (this makes your own copy), or download the code and push it to a new repository of your own.

### 1.2 Create the database (Supabase)

Render's web host forgets files when it restarts, so readings live in a separate database.

1. Create a project at <https://supabase.com>. Choose a strong database password and save it somewhere safe.
2. In the project, press **Connect** and copy the **Session pooler** connection string. It looks like `postgresql://postgres.xxxx:[YOUR-PASSWORD]@aws-0-us-east-1.pooler.supabase.com:5432/postgres`. Put your password in place of `[YOUR-PASSWORD]`.
3. **Use the pooler, not the "Direct connection".** The direct address only works over IPv6 and Render cannot reach it; the symptom is the website failing to start with a "network is unreachable" error.

The website creates its own tables the first time it starts. You do not need to run any SQL.

4. **Lock the tables (do this once, after the website has started and created them).** Supabase puts a public "front door" on every table. Without a lock, anyone with the project's public key could read or change the data (Supabase sends a "Table publicly accessible" warning). The website and the Pis never use that door, so the lock costs nothing. In Supabase open **SQL Editor**, paste this and press **Run**. "Success. No rows returned" is the right answer:

```sql
ALTER TABLE public.readings ENABLE ROW LEVEL SECURITY; ALTER TABLE public.device_status ENABLE ROW LEVEL SECURITY; ALTER TABLE public.alert_emails ENABLE ROW LEVEL SECURITY;
```

   Then open **Advisors > Security Advisor** and rerun it: it should say "No errors detected". Refresh the dashboard to confirm readings still show. To undo, run the same line with `DISABLE` instead of `ENABLE`. **Any table added in the future needs the same line.** (Done on the live database on Nov 12, 2026.)

### 1.3 Put the website on Render

1. Create an account at <https://render.com> and choose **New, Web Service**, then connect your GitHub repository.
2. Render reads `render.yaml`. If it asks, use: build command `pip install -r requirements.txt`, start command `gunicorn app:app`, branch `master`. Plan: the paid "Starter" instance (about $7 a month) keeps the site always on; the free plan also works but sleeps when idle.
3. Open **Environment** and add:

| Name | Value |
|---|---|
| `DATABASE_URL` | The Supabase pooler string from 1.2 |
| `API_KEY` | A long random secret you make up (this is the Pi's password; write it down) |
| `ALERT_METHOD` | `class_day` (the fire chief's method) or leave unset for the original rule |
| `HERBACEOUS_STAGE` | `transition`, `cured` or `green` |
| `RETENTION_DAYS` | Optional. Default 60 |

4. Press **Save, rebuild, and deploy**. Wait for the log to say the service is live.

**Check:** open your Render address (for example `https://your-name.onrender.com`). You should see the dashboard with no readings yet. Open `/api/stats` on the same address; it should show `total_readings: 0` and your `alert_method`.

On the free plan, the first request after it has slept takes up to a minute. That is normal and is why we add a keep-awake ping later. On a paid instance this does not happen.

### 1.4 Try it on your own computer first (optional)

See "Quick start" in the [README](../README.md). It needs no database and no Render.

---

## 2. The Raspberry Pi

### 2.1 Install the system

You need a **microSD card reader** (or a laptop with an SD slot plus the card's SD adapter) to write the card. The card in the Pi's own slot cannot be written from the Pi.

1. On your computer, install **Raspberry Pi Imager**. Choose your Pi model (ours: Raspberry Pi 3), then **Raspberry Pi OS Lite (32-bit)**, then your card (an SDHC card of about 32 GB; leave "exclude system drives" on so you cannot pick your computer's own disk).
2. In the imager's settings (the gear or "Edit settings"), set: a **hostname that is different for every Pi** (first unit `raspberrypi`; second unit `pi-firestation`), user name `pi` and **your own password**, your WiFi name and password (not a hidden network unless yours is), your **WiFi country (US)**, and turn **SSH on with password sign-in**. Leave **Raspberry Pi Connect** off.
3. Write the card, put it in the Pi and power it up. Wait about two minutes.
4. Find the Pi on your network: from a command prompt try `ssh pi@HOSTNAME.local` (for example `ssh pi@pi-firestation.local`). If that name does not work (it often does not on Windows), look up the Pi's number in your router's list of devices (ours was `10.0.0.97`) and use that instead, for example with PuTTY. PuTTY works fine with `pi@pi-firestation.local` in the Host Name box.

**Two Pis, two names.** `raspberrypi.local` answers from the first unit, so never use it for a second one. Each Pi needs its own hostname.

**Check:** you can log in and see a prompt like `pi@pi-firestation:~ $`.

**If the Pi joined the wrong WiFi** (it picks the first network it finds), use the Pi's own screen and keyboard or SSH, then:

```bash
sudo raspi-config nonint do_wifi_country US     # needed to list all networks
sudo nmcli device wifi list
sudo nmcli device wifi connect "YOUR WIFI NAME" --ask
```

Your computer and the Pi must be on the same network for `.local` names to work (a VPN on the computer can hide the Pi).

**Operating system note.** As of December 2026 this installs Debian 13 ("trixie") with Python 3.13. Section 2.3 explains the two differences from older versions.

Then update it:

```bash
sudo apt update && sudo apt upgrade -y
```

### 2.2 Wire the DHT22

With the Pi powered **off** and unplugged, connect the three pins, **one wire at a time**:

| DHT22 board label | Pi pin |
|---|---|
| **VCC** (+) | Pin 1 (3.3 V) |
| **S** or OUT (data) | Pin 11 (GPIO 17) |
| **GND** (-) | Pin 9 (ground) |

The two rows of pins are numbered 1-2, 3-4, 5-6 ... across: the **odd numbers are the row farther from the board's edge** (the inner row) and the even numbers are the row at the edge. Pin 1 is the inner-row pin at the **SD-card end**. So, counting from the SD-card end along the inner row: pin 1 is the first, pin 9 is the **5th**, pin 11 is the **6th**. Pin 2, right beside pin 1, is **5 volts - never use it** for this sensor: 5 V on the sensor can send 5 V back into the Pi's data pin and damage it.

`pi_sender.py` reads GPIO 17 (`DHT_PIN = 17`). If you use a different pin, change that constant.

Before powering up, check the three plugs in a photo taken straight down at the pins: VCC on the 1st inner pin, GND on the 5th, S on the 6th, nothing on the outer row. (The sensor board may have 4 bare pins instead of 3 labelled ones; see the parts table.)

### 2.3 Install the libraries

```bash
sudo apt install -y git python3-pip python3-dev build-essential
sudo pip3 install --break-system-packages -r requirements-pi.txt
```

Two things that differ on Debian 13 ("trixie", Python 3.13), found while building the second unit:

1. The package `libgpiod2` **does not exist** there and is not needed. Leave it out; the command above is the one that worked.
2. `Adafruit_DHT` installs, but the ready-made file from piwheels is missing its compiled part, so the first sensor test fails with `ImportError: cannot import name 'Raspberry_Pi_2_Driver'`. The fix is to **rebuild it from source on the Pi** (takes about a minute; the `build-essential` and `python3-dev` packages above are what make that work):

```bash
sudo pip3 uninstall -y Adafruit_DHT --break-system-packages && sudo pip3 install --no-binary :all: Adafruit_DHT --break-system-packages
```

**Check (the sensor works):**

```bash
python3 -c "import Adafruit_DHT as d; print(d.read_retry(d.DHT22, 17))"
```

It takes up to about 15 seconds and prints two numbers, humidity then temperature in Celsius, for example `(29.3, 22.2)`. `(None, None)` means no answer: re-check the three wires (section 2.2).

(All the Pi's libraries are listed in `requirements-pi.txt`. After copying the repository files to the Pi you can instead run `bash setup_pi.sh`, which does 2.3, 2.5's copying and 2.7 in one go; you still edit the settings in `pi_sender.py` first and add the cron lines in 2.8. On Debian 13 "trixie" run the `Adafruit_DHT` rebuild above afterwards; `setup_pi.sh` does not do it. Note that `setup_pi.sh` also starts the sender, so use it only when the unit is in its final place.)

### 2.4 Wire and test the wind sensor

Follow [WIND_SENSOR.md](WIND_SENSOR.md): wiring, polarity check, and the `wind_probe.py` test. Come back here when the probe says `SENSOR ANSWERED`.

Order that worked on the second unit: plug the USB adapter into the Pi and check `ls /dev/ttyUSB*` shows `/dev/ttyUSB0`; wire only yellow (A+) and green (B-) to the adapter; join the 12 V supply's two wires to two separate blocks of the screw strip **before** the sensor is attached; with a multimeter on DC volts (red probe on block 1) confirm the display shows about **+12**; then attach the sensor's red to that plus block and black to the other; then plug in the supply and run `python3 /home/pi/wind_probe.py`. Spin the cups: the speed rises and the direction changes.

### 2.5 Copy the program files to the Pi

Copy these files from the repository into `/home/pi/` (WinSCP, `scp`, or `git clone` on the Pi):

```
pi_sender.py  wind_sensor.py  reading_queue.py  check_heartbeat.py  wind_probe.py  wifi_watchdog.sh
```

Example from a Windows PowerShell window in the project folder:

```
scp pi_sender.py wind_sensor.py reading_queue.py check_heartbeat.py wind_probe.py wifi_watchdog.sh pi@10.0.0.97:/home/pi/
```

Now open `pi_sender.py` on the Pi (`nano /home/pi/pi_sender.py`) and edit the settings at the top:

| Setting | Set it to |
|---|---|
| `DEVICE_ID` | A short name for this Pi, e.g. `pi-library` |
| `LOCATION` | The name shown on the dashboard, e.g. `Middleton Fire Station` |
| `SERVER_URL` | Your website address plus `/api/reading` |

The API key does **not** go in the file. Save it privately on the Pi (use the same value you put in Render):

```bash
read -s -p "Paste key then Enter: " K; echo "$K" > /home/pi/.tritown_api_key; chmod 600 /home/pi/.tritown_api_key; unset K; echo; awk '{print NR": "length($0)" characters"}' /home/pi/.tritown_api_key
```

Paste only the key (nothing shows as you paste); the last line must say `1: 48 characters`. This keeps the key out of the Pi's command history. The full procedure, including changing the key later, is in [API_KEY.md](API_KEY.md).

If you are building a **second** unit, give it its own `DEVICE_ID` and its own `LOCATION`; see [EMAIL_AND_LOCATIONS.md](EMAIL_AND_LOCATIONS.md).

Save (Ctrl+O, Enter) and exit (Ctrl+X). Do the same for `API` in `check_heartbeat.py` (your address plus `/api/stats`).

### 2.6 First run by hand

```bash
timeout 90 python3 /home/pi/pi_sender.py; tail -n 8 /home/pi/sender.log
```

This runs the sender for 90 seconds (enough for one reading), then stops by itself and shows the log. You should see a line like `[OK] Sent: Temp=... Wind=...`. Without a wind sensor plugged in it says `[WIND] cannot open /dev/ttyUSB0 ... wind disabled until it works` and still sends the temperature, which is expected. Open your dashboard: the card shows your first reading. If it says `Wind: no data`, check section 2.4.

**A test reading is a real reading.** It appears on the live dashboard under the unit's `LOCATION`, and if the unit is on a desk indoors, its numbers (warm, dry air) can show a high danger level. Keep a unit that is not installed outdoors off the public view (see [EMAIL_AND_LOCATIONS.md](EMAIL_AND_LOCATIONS.md), "What the dashboard does").

### 2.7 Make it start by itself

Copy the service file and switch it on:

```bash
sudo cp pi-sender.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now pi-sender
sudo systemctl status pi-sender --no-pager
```

(If you copied only the Python files, create `pi-sender.service` from the repository first.) The status should say **active (running)**. The log is `/home/pi/sender.log`:

```bash
tail -n 20 /home/pi/sender.log
```

Run exactly **one** sender. Never also start it from cron or `rc.local`; two copies send every reading twice. To see whether one is already running: `systemctl is-active pi-sender; systemctl is-enabled pi-sender`.

**Do this step only when the unit is in its final place outdoors.** Once enabled, the service starts at every power-up and reports every 5 minutes. To switch it off again (for example while building or moving a unit): `sudo systemctl disable --now pi-sender`.

### 2.8 Schedules (cron)

```bash
crontab -e
```

Add these lines (replace the website address with yours):

```
# Keep a free Render plan awake (harmless on a paid plan)
*/3 * * * * curl -s https://YOUR-NAME.onrender.com/api/stats > /dev/null

# WiFi watchdog: reconnect, reboot if it cannot (script below)
*/5 * * * * /home/pi/wifi_watchdog.sh

# Heartbeat: phone alert if readings stop
*/15 * * * * /usr/bin/python3 /home/pi/check_heartbeat.py >> /home/pi/heartbeat.log 2>&1
```

`crontab.new` in the repository is a reference copy of the first two.

**Second and later Pis:** add the first two lines (keep-awake and WiFi watchdog) but **not the heartbeat line**. `check_heartbeat.py` reads the website's totals for every location, so running it on two Pis sends every phone alert twice.

**WiFi watchdog script.** The Pi's WiFi can drop and stay down. `wifi_watchdog.sh` in the repository is the one we run: copy it to the Pi and make it runnable.

```bash
scp wifi_watchdog.sh pi@YOUR-PI:/home/pi/     # from your computer
chmod +x /home/pi/wifi_watchdog.sh            # on the Pi
```

It pings the internet; if that fails it restarts WiFi, and if that fails too it reboots the Pi. It logs to `/home/pi/wifi_watchdog.log`.

**Check:** wait 15 minutes, then `tail /home/pi/heartbeat.log`. It should show it checked and found data.

---

## 3. Phone alerts (ntfy)

1. Install the free **ntfy** app on your phone.
2. Choose a topic name nobody will guess, for example `yourtown-fire-monitor-8f3k2` (anyone who knows the name can read it; do not put private information in it).
3. In the app, subscribe to that topic.
4. In `check_heartbeat.py` and `outside_check.py`, set `NTFY_TOPIC` to your topic name (and on GitHub, the optional `NTFY_TOPIC` secret, see section 4).
5. Test it from any computer: `python -c "import requests; requests.post('https://ntfy.sh/YOUR-TOPIC', data='test alert')"` and confirm the phone buzzes.

The repository's topic belongs to the original owner. Replace it with your own, or the alerts will go to the wrong phone.

### 3.1 Email alerts (optional, spring)

To email a list of people when the fire danger reaches High during burning season (January 15 to April 30), follow "Email when the fire danger reaches HIGH" in [EMAIL_AND_LOCATIONS.md](EMAIL_AND_LOCATIONS.md): make a Gmail app password, add three settings in Render, send the test message.

---

## 4. Backup watchdogs

### 4.1 Outside check (GitHub Actions)

`outside_check.py` runs every 30 minutes on GitHub's computers and warns you when the Pi has been silent for 45 minutes, even if the Pi has lost power.

1. Make sure `.github/workflows/outside-check.yml` is in your repository on the **default branch** (scheduled runs only start from there).
2. In GitHub: **Settings, Secrets and variables, Actions, New repository secret**, name `NTFY_TOPIC`, value your topic. (Optional; without it the code's built-in topic is used.)
3. Open the **Actions** tab, choose **Outside check**, press **Run workflow** to test it once.
4. Change the website address inside `outside_check.py` to yours.

### 4.2 UptimeRobot (optional)

Create a free account at <https://uptimerobot.com>, add an HTTP(s) monitor for your dashboard address with a 5-minute interval, and add your email or phone for alerts.

---

## 5. Final end-to-end check

| Step | You should see |
|---|---|
| `sudo systemctl status pi-sender` | active (running) |
| `tail -n 5 /home/pi/sender.log` | `[OK] Sent:` lines every 5 minutes |
| Dashboard | Temperature, humidity, wind, danger level; "last updated" less than 5 minutes ago |
| `/api/stats` | `wind_last_seen` is filled in, `alert_method` is what you chose |
| Spin the wind cups by hand and wait for the next reading | Wind speed rises on the dashboard |
| Unplug the wind sensor's adapter for 20 minutes | A phone alert and a dashboard warning; replug and a RESOLVED message follows |
| Run `python run_tests.py` on your computer | `All as expected.` |

Everything about what happens when something breaks is in [RELIABILITY.md](RELIABILITY.md). How the danger level is worked out is in [ALERTS.md](ALERTS.md).

---

## 6. Hardening before you call it finished

- Keep your `API_KEY` out of the repository: it lives in Render's settings and in the Pi's private file `/home/pi/.tritown_api_key` (see 2.5). Make it long and random, for example `python -c "import secrets; print(secrets.token_hex(24))"`.
- Change the Pi's password and keep SSH off the open internet (do not forward port 22 on your router).
- Keep a copy of the Pi's SD card image (Imager or `dd`) once everything works.
- Database tables are locked with Row Level Security (step 1.2 part 4). Recheck Supabase's Security Advisor after adding any table.
- Never commit `DATABASE_URL`, passwords, the Gmail app password or `.env` files. Email settings live only in Render.

## 7. Updating later

Follow "Installing an update" in the [README](../README.md): website first, then the Pi, then switch settings.
