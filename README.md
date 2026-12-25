# Network Monitoring Dashboard

A Flask-based network monitoring dashboard that monitors network connectivity and displays real-time network performance metrics through a web interface.

This project is based on the open-source work by [ChangLeo1](https://github.com/ChangLeo1/Network-Monitor-Dashboard), with additional enhancements and customizations.

## Features

- **Network Monitoring:** Monitor multiple network targets using hostnames and IP addresses.
- **Connectivity Checks:** Check whether configured network targets are reachable.
- **DNS Resolution:** Resolve hostnames into IP addresses.
- **Latency Monitoring:** Measure and display network response time.
- **Packet Loss Monitoring:** Track packet loss percentages.
- **TCP Port Checking:** Check whether a specified TCP port is open or closed.
- **Network Health Indicator:** Classify network conditions as Healthy, Unstable, Poor, or Offline based on latency and packet loss.
- **Visual Status Indicators:** Display colour-coded health badges.
- **Uptime Tracking:** View network availability percentages.
- **Historical Monitoring:** View latency and packet-loss trends through charts.
- **Multiple Targets:** Add and remove network targets through the dashboard.

## Technologies Used

- Python
- Flask
- JavaScript
- HTML
- CSS
- SQLite
- Git and GitHub
- Pytest

## Project Structure

```text
Network-Monitor-Dashboard/
│
├── app.py
├── monitor.py
├── db.py
├── templates/
├── static/
│   ├── app.js
│   └── style.css
├── tests/
├── requirements.txt
└── README.md
```

## Acknowledgements

This project is originally developed by **[ChangLeo1](https://github.com/ChangLeo1)**.

I forked the original repository [Network-Monitor-Dashboard](https://github.com/ChangLeo1/Network-Monitor-Dashboard) and extended it with additional features and improvements as part of my learning and development in Python, Flask, and computer networking.

All credit for the original implementation and project foundation goes to the original author. My contributions are documented in this fork.
## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/ridhiiis/Network-Monitor-Dashboard.git
cd Network-Monitor-Dashboard
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python app.py
```

### 6. Open the dashboard

Visit:

```text
http://127.0.0.1:5000
```

## Network Health Classification

The dashboard includes a custom network health classification feature.

| Status | Condition |
|---|---|
| Healthy | No packet loss and latency below 150 ms |
| Unstable | Packet loss above 0% or latency of at least 150 ms |
| Poor | Packet loss of at least 50% or latency of at least 300 ms |
| Offline | Network target is unreachable |

*Note: These are project-defined thresholds for basic health classification, not universal networking standards.*

## Running Tests

Run the test suite using:

```bash
pytest
```

## Custom Enhancements

The following enhancement was implemented in my fork:

- Added network health classification using latency and packet-loss measurements.
- Integrated health status into the monitoring results.
- Updated the dashboard to display dynamic health badges.
- Added colour-coded indicators for different network conditions.
- Maintained compatibility with existing functionality and verified the test suite.

## Original Project and Attribution

This project is forked from:

[ChangLeo1/Network-Monitor-Dashboard](https://github.com/ChangLeo1/Network-Monitor-Dashboard)

The original project structure and existing functionality are retained, with additional modifications and enhancements made in this fork.

## Author

**Ridhi Sukhani**

GitHub: [@ridhiiis](https://github.com/ridhiiis)

---

*This project is being enhanced as part of my learning in Python, networking concepts, and software development.*