# NTAVis Project

**Network Traffic Analysis & Visualization (NTAVis)** is a real-time network monitoring tool that detects threats, visualizes network activity, and sends instant alerts.

## Features
- Real-time packet capture and analysis
- Threat detection (Malformed, UDP Flood, Suspicious, SYN Flood)
- Interactive dashboard for data visualization
- Telegram alerts for detected threats
- Geo-mapping of threat sources

## How to Use
1. Run `app.py` or `dashboard.py` to launch the dashboard.
2. View analytics and threat maps in your browser.

## Project Scripts

- **capture.py**: Captures network packets for analysis.
- **clear_db.py**: Clears all data from the packets database.
- **fix_db.py**: Fixes or updates the database schema/data.
- **insert_packets.py**: Inserts packet data with geolocation into the database.
- **NTAVis_bot.py**: Sends Telegram alerts for detected threats (configure your own TOKEN and CHAT_ID).
- **parse_and_save.py**: Parses and saves packet data.
- **streamlit_dashboard.py**: Main dashboard for data visualization.

## Author
Muhammad Hadif Shah

## License
This is for the Final Year Project.
