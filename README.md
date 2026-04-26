# 🌐 Website Uptime Checker — RPA Automation

An RPA automation built with UiPath that monitors website availability, logs status and response times to Excel, and sends automated email alerts when any website goes down.

---

## 📌 Problem Statement

Manually checking whether websites are up or down is time-consuming and not scalable. This automation handles the entire monitoring pipeline — checking each website, recording results, and immediately alerting via email if downtime is detected.

---

## ⚙️ How It Works

1. **Reads** a list of website URLs from `WebsiteList.xlsx`
2. **Sends** an HTTP GET request to each URL and captures the response
3. **Records** the HTTP status code, response time, timestamp, and UP/DOWN status
4. **Handles** three types of failures separately:
   - Timeout — site took too long to respond
   - Connection Failed — site could not be reached
   - General Error — any other unexpected failure
5. **Logs** all results to Sheet2 of the Excel file after each check
6. **Sends an email alert** listing all failed websites if any are down
7. **Sends a confirmation email** if all websites are working fine

---

## 📂 Repository Structure

```
├── Main.xaml           ← Main UiPath workflow
├── WebsiteList.xlsx    ← Input file containing website URLs to monitor
├── project.json        ← UiPath project configuration
└── README.md
```

---

## 📊 Output — Excel Log (Sheet2)

| URL | Timestamp | Status Code | UP/DOWN | Response Time (ms) |
|-----|-----------|-------------|---------|-------------------|
| https://example.com | 26-04-2026 10:00 | 200 | UP | 342 |
| https://down-site.com | 26-04-2026 10:00 | 503 | DOWN | 10000 |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| UiPath Studio | RPA workflow development |
| HTTP Request Activity | Sending GET requests to each URL |
| Excel Activities | Reading URL list and writing results |
| SMTP Mail Activity | Sending email alerts |
| Try-Catch | Handling timeouts, connection failures, and errors |

---

## 🚀 How to Run

1. Clone or download this repository
2. Open `Main.xaml` in **UiPath Studio**
3. Update the Excel file path in the workflow — search for `WebsiteList.xlsx` and replace with your local path
4. Add your website URLs to `WebsiteList.xlsx` under the `Website_URL` column
5. Configure your SMTP email connection in UiPath Integration Service
6. Run the workflow — results will be logged to Sheet2 and an email will be sent

---

## 📋 Input Format — WebsiteList.xlsx

The Excel file should have a column named exactly `Website_URL`:

| Website_URL |
|-------------|
| https://google.com |
| https://github.com |
| https://yourwebsite.com |

---

## 💡 Key Learnings

- HTTP status codes and what they indicate (200 OK, 503 Service Unavailable, timeouts)
- Retry logic — the automation retries on transient failures before marking a site as down
- Error handling — different failure types (Timeout, Connection Failed, General Error) are caught and handled separately
- Automated alerting — conditional email logic based on monitoring results
- Excel automation — reading input and writing structured output programmatically

---

## 🔮 Future Improvements

- Schedule the automation to run every hour automatically
- Add a dashboard to visualise uptime history over time
- Include response time thresholds — alert if a site is slow even if it's technically up
- Support for multiple alert recipients

---

## 👩‍💻 Author

**Shruti Bommagani**
B.Sc. Data Science | K.E.S. B K Shroff College, Mumbai
📧 shrutibommagani319@gmail.com
