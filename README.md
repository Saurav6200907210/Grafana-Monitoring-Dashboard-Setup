# 🚀 Grafana Monitoring Dashboard Setup

A beginner-friendly step-by-step guide to create your **first Grafana Monitoring Dashboard** using **Prometheus + Grafana**.

Monitor:

* 🖥️ Server Health
* ⚡ CPU Usage
* 💾 Memory Usage
* 📊 Disk Usage

Perfect for beginners in **DevOps, Linux, and Cloud Monitoring** 🌍

---

## 📌 Step 1: Open Query Editor

* Open your Grafana panel
* Go to **Metric → Select metric**
* Click on **Code** (next to Builder)
* A textbox will open to write queries

---

## 📌 Step 2: Instance Health Panel

### 🔹 Query:

```bash id="p1q9a2"
up
```

### 🔹 Settings:

* **Legend:** `{{instance}}`
* **Visualization:** Time series (or Stat for simple view)

Click **Run Queries → Apply ✅**

---

## 📌 Step 3: CPU Usage Panel (%)

### 🔹 Query:

```bash id="z7k2n1"
100 - (avg by (instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

### 🔹 Settings:

* **Unit:** Percent (0–100%)
* **Legend:** `{{instance}}`

Click **Apply ✅**

---

## 📌 Step 4: Memory Usage Panel (%)

### 🔹 Query:

```bash id="x3d8v5"
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
```

### 🔹 Settings:

* **Unit:** Percent
* **Legend:** `{{instance}}`

Click **Apply ✅**

---

## 📌 Step 5: Disk Usage Panel (%)

### 🔹 Query:

```bash id="m8c4t6"
100 - ((node_filesystem_avail_bytes{fstype!~"tmpfs|squashfs"} / node_filesystem_size_bytes{fstype!~"tmpfs|squashfs"}) * 100)
```

### 🔹 Settings:

* **Unit:** Percent
* **Legend:** `{{instance}} - {{mountpoint}}`

Click **Apply ✅**

---

## 📌 Step 6: Save Dashboard

* Click **Save Dashboard** (top-right)
* Name it: `My First Monitoring Dashboard`
* Click **Save ✅**

### 🔹 Recommended Settings:

* **Time Range:** Last 15 minutes
* **Auto Refresh:** 10s

---

## 🎉 Result

You have successfully created your **first Grafana Monitoring Dashboard** 🚀

Now you can:

* Monitor system performance
* Track real-time metrics
* Build advanced dashboards

---

## 💡 Next Steps

* Add alerts for CPU & memory
* Create custom dashboards
* Monitor multiple servers
* Integrate with Slack/Email alerts

---

⭐ If you found this helpful, don’t forget to **star the repo**!

**Happy Monitoring ❤️**
