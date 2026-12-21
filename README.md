# Threat Intelligence Platform

A **Flask** and **OpenSearch**-powered Threat Intelligence Platform designed to check **IP addresses, domains, URLs, and file hashes** across multiple threat intelligence services simultaneously, aggregate the findings into a unified risk score, and export structured PDF reports.

## Key Features

* **Multi-Source IOC Lookups:** Automatically detects indicator types (IP, domain, URL, file hash) and queries **VirusTotal**, **ThreatFox**, **URLhaus**, **AbuseIPDB**, and a local threat feed concurrently—without actively visiting malicious sites.

* **Unified Risk Scoring:** Aggregates multi-engine verdicts into clear **Low**, **Medium**, or **High** risk levels with live backend activity logging.

* **Automated Daily GitHub C2 Feed:** Integrates a GitHub-hosted daily Command & Control (C2) IP list with one-click updates and batch scanning (with a rate-limited VirusTotal toggle).

* **OpenSearch Storage & Analytics:** Indexes all scan results in OpenSearch (`threat-checks`) to power:

  * Interactive **Global Threat Map** and **Top Countries** breakdown

  * **Daily History** timeline with clickable UTC day logs

  * Risk-level and service-attribution dashboards

* **Instant PDF Reporting:** Generates downloadable, structured PDF threat reports for both individual lookups and bulk C2 feed scans.

## Tech Stack & Architecture

| Component | Technology / Service | Purpose | 
| ----- | ----- | ----- | 
| **Backend** | Python (Flask) | Input classification, concurrent API orchestration, rate-limit tracking, and live activity logs | 
| **External APIs** | VirusTotal, ThreatFox, URLhaus, AbuseIPDB | Multi-engine reputation lookups and abuse intelligence | 
| **Local Feed** | GitHub Daily C2 IP Repo | Up-to-date Command & Control IP feed for instant local matching and batch scans | 
| **Database** | OpenSearch | Persistent storage, historical queries, and dashboard analytics | 
| **Reporting** | Automated PDF Generator | Shareable single-check and batch-scan threat intelligence reports | 

## How OpenSearch Integration Works

OpenSearch serves as the central data store and analytics engine for the platform:

* **Data Persistence:** Every single-indicator lookup and batch C2 scan is automatically indexed into OpenSearch under the `threat-checks` index with timestamps (UTC), indicator type, risk level, geolocation, and per-service findings.

* **Live Analytics:** The web dashboard queries OpenSearch in real time to render the **Global Threat Map**, **Top Countries** chart, **Daily History** bar graph, and **Services That Flagged Most** breakdown.

* **Connection Status:** The top-right status badge in the web UI (`OpenSearch: connected`) confirms that the Flask backend is successfully communicating with your local OpenSearch instance (typically running on `https://localhost:9200` or `http://localhost:9200`, configured in `.env`).

## Automating the Daily GitHub C2 IP Feed

The platform stays up to date with active Command & Control (C2) infrastructure by syncing with a daily-updated GitHub C2 IP repository:

1. **On-Demand Sync:** Click **Update from GitHub now** in the **Local Threat Feed** section of the dashboard to fetch the latest daily C2 IP list directly from GitHub and reload it into the local feed.

2. **Batch Scanning:** Under **Scan Feed IPs**, select how many IPs to scan (e.g., 50) and click **Start scan** to check all loaded C2 IPs at once against your connected threat intelligence services and generate a combined PDF report.

3. **Scheduled Automation (Cron):** To refresh the feed automatically every day without manual clicks, you can schedule a daily `cron` job in Linux (`crontab -e`) to hit your local feed-update script or endpoint:

   ```bash
   0 9 * * * curl -s -X POST http://127.0.0.1:5000/update-feed > /dev/null 2>&1
   ```

   *(Adjust the endpoint path if your Flask route uses a different name.)*

## Prerequisites

* **OS:** Kali Linux (or any Linux distribution)

* **Python:** Python 3.x

* **Database:** OpenSearch running locally

* **Network:** Active internet connection

* **API Keys:** API keys for the integrated services (VirusTotal, AbuseIPDB, etc.)

## Setup & Installation

1. **Clone the repository or extract the release archive:**

   ```bash
   unzip threat-platform-share.zip
   cd threat-platform
   ```

   *(If cloning directly from GitHub, run `git clone <your-repo-url>` and `cd` into the folder.)*

2. **Create your `.env` file from the example template:**

   ```bash
   cp .env.example .env
   ```

3. **Configure your API keys and OpenSearch settings:**

   ```bash
   nano .env
   ```

   Fill in the required keys and OpenSearch connection details listed in `.env.example`. Save and exit using `Ctrl+O`, `Enter`, then `Ctrl+X`.

4. **Create a virtual environment and install dependencies:**

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

## Running the Application

Ensure OpenSearch is running and your virtual environment (`venv`) is active, then start the server:

```bash
python app.py
```

Open the local URL displayed in the terminal (e.g., `http://127.0.0.1:5000`) in your browser. Press `Ctrl+C` to stop the server.

## Burp Suite & FoxyProxy Interception

> **Disclaimer:** Only intercept traffic on your own application or systems you have explicit permission to test.

### 1. Launch Burp Suite & Obtain the IP and Port

1. Open Burp Suite from the Kali menu (or run `burpsuite` in the terminal). Select **Temporary project** → **Use Burp defaults** → **Start Burp**.

2. Go to **Proxy** → **Proxy settings** (or **Options** in older versions) → **Proxy listeners**.

3. Look at the **Interface** column—this is where you obtain the IP address and port number to use in FoxyProxy:

   * **IP Address (`127.0.0.1`):** Represents `localhost` (your own machine).

   * **Port (`8080`):** Burp Suite's default proxy listening port.

   * Confirm the **Running** checkbox next to `127.0.0.1:8080` is ticked.

### 2. Configure FoxyProxy in Firefox

1. Install the **FoxyProxy** extension in Firefox, click its icon, and open **Options**.

2. Go to **Proxies** → **Add** and enter the exact IP and port obtained from Burp Suite:

   * **Title:** `Burp`

   * **Type:** `HTTP`

   * **Hostname:** `127.0.0.1`

   * **Port:** `8080`

3. Click **Save**, then click the FoxyProxy icon and select **Burp**.

### 3. Allow Localhost Traffic & Install CA Certificate

1. **Allow Localhost Interception:** Because the app runs on `127.0.0.1`, Firefox bypasses proxies for localhost by default. Open `about:config` in Firefox, search for `network.proxy.allow_hijacking_localhost`, and set it to `true`.

2. **Install Burp CA Certificate (for HTTPS):** With FoxyProxy set to **Burp**, visit `http://burpsuite` and download the **CA Certificate**. In Firefox, go to **Settings** → search **Certificates** → **View Certificates** → **Authorities** → **Import**, select the certificate, and check **"Trust this CA to identify websites"**.

### 4. Intercept Requests

In Burp Suite, go to **Proxy** → **Intercept** → turn **Intercept on**. Reload the app to inspect requests and click **Forward** to pass them through. Turn **Intercept off** and set FoxyProxy to **Disable** when finished so normal browsing is not blocked.

*(Note: If your app itself runs on port `8080`, change Burp's listener port to `8081` in **Proxy listeners** and update the port in FoxyProxy to `8081` as well.)*

## Important Notes

* **Protect Your Secrets:** Never commit or share your `.env` file—it contains your private API keys. Always ensure `.env` and `venv/` are listed in `.gitignore`.

* **Troubleshooting:** If you encounter a `ModuleNotFoundError`, verify your virtual environment is active (`source venv/bin/activate`) and install the missing package with `pip install <package-name>`.