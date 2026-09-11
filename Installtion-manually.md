## 🚀 Installation & Configuration

Follow these steps to set up and start WireTapper:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/h9zdev/WireTapper.git
   cd WireTapper
   ```

2. **Install dependencies:**
   It is recommended to use a Python virtual environment.
   ```bash
   pip install -r WireTapper.txt
   ```

3. **Configure API Keys:**

   API credentials are saved directly into a local SQLite database (`credentials.db`). You can configure them in one of two ways:

   *   **Option A: `.env` File (Automatic Seeding)**
       Create or edit the `.env` file in the root directory:
       ```env
       WIGLE_API_NAME=your_wigle_api_name
       WIGLE_API_TOKEN=your_wigle_api_token
       OPENCELLID_API_KEY=your_opencellid_api_key
       SHODAN_API_KEY=your_shodan_api_key
       CENSYS_API_ID=your_censys_api_id
       CENSYS_API_SECRET=your_censys_api_secret
       ```
       On application startup, `app.py` automatically initializes `credentials.db` and populates any missing keys from your `.env` file.

   *   **Option B: In-App Settings UI**
       Open the application dashboard in your browser and click the **Settings** gear icon in the navigation bar to enter or update your API credentials at runtime without restarting the server.

4. **Launch Application:**
   ```bash
   python app.py
   ```

   *   **Main Signal Intelligence Dashboard:** `http://localhost:8080/map-w` (or `http://localhost:8080/`)
   *   **Bluetooth LE & RPA Radar Interface:** `http://localhost:8080/btscan`
