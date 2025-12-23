# ☁️ AWS Cloud Club Discord Bot

An automated assistant built with `discord.py` to support the **AWS Cloud Club** at [University Name]. This bot helps keep club members informed about local university events, AWS news, and career opportunities in Cloud and Software Engineering.

## 🚀 Features

* **University Event Tracking:** Real-time updates on club workshops and campus events.
* **AWS News Feed:** Automatic RSS delivery of "What's New with AWS."
* **Job Board Integration:** Curated updates for Cloud and Software Engineering roles.
* **Cloud Resources:** Quick-access commands for AWS documentation and certification paths.

## 🛠️ Tech Stack

* **Language:** Python 3.9+
* **Library:** [discord.py](https://github.com/Rapptz/discord.py)
* **Data Parsing:** `feedparser` for RSS feeds.
* **Environment Management:** `python-dotenv`

---

## ⚙️ Installation & Setup

### Prerequisites
- Python 3.9 or higher installed.
- A Discord Bot Token (from the [Discord Developer Portal](https://discord.com/developers/applications)).

### Local Setup
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/aws-cloud-club-bot.git](https://github.com/YOUR_USERNAME/aws-cloud-club-bot.git)
   cd aws-cloud-club-bot
   ```


2. **Create a Virtual Environment:**
```bash
  python -m venv venv
  source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install Dependencies:**

```bash
  pip install -r requirements.txt
```

4. **Configure Environment Variables: Create a .env file in the root directory:**

```Code snippet 
  DISCORD_TOKEN=your_token_here
  NEWS_CHANNEL_ID=your_channel_id_here
```

5. **Run the Bot:**

```Bash
  python bot.py
```


# 🤝 Contributing
If you are a member of the AWS Cloud Club and want to contribute:

```
Fork the repo.

Create a feature branch (git checkout -b feature/NewFeature).

Commit your changes (git commit -m 'Add some NewFeature').

Push to the branch (git push origin feature/NewFeature).

Open a Pull Request.
```
