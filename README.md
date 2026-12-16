# Repository-name-douyin-hot-monitor
 抖音全站热点自动监控

import os
import json
import smtplib
import requests
from email.mime.text import MIMEText
from pathlib import Path

STATE_FILE = Path("seen.json")

def get_hot_topics():
    url = "https://www.douyin.com/aweme/v1/web/hot/search/list/"
    params = {
        "device_platform": "webapp",
        "aid": "6383"
    }
    headers = {
        "User-Agent": "Mozilla/5.0"
    }

    response = requests.get(
        url, params=params, headers=headers, timeout=20
    )
    response.raise_for_status()
    data = response.json()

    topics = data.get("data", {}).get("word_list", [])
    return [
        {
            "title": item.get("word", ""),
            "hot": item.get("hot_value", 0)
        }
        for item in topics if item.get("word")
    ]

def send_email(new_topics):
    sender = os.environ["GMAIL_USER"]
    password = os.environ["GMAIL_APP_PASSWORD"]
    receiver = os.environ["EMAIL_TO"]

    content = "抖音发现新热点：\n\n"
    for item in new_topics:
        content += (
            f"话题：{item['title']}\n"
            f"热度：{item['hot']}\n\n"
        )

    message = MIMEText(content, "plain", "utf-8")
    message["Subject"] = "抖音热点提醒"
    message["From"] = sender
    message["To"] = receiver

    with smtplib.SMTP_SSL("smtp.gmail.com", 465) as server:
        server.login(sender, password)
        server.send_message(message)

def main():
    topics = get_hot_topics()
    old = set()

    if STATE_FILE.exists():
        old = set(json.loads(STATE_FILE.read_text("utf-8")))

    current = {item["title"] for item in topics}
    new_topics = [
        item for item in topics
        if item["title"] not in old
    ]

    if old and new_topics:
        send_email(new_topics)

    STATE_FILE.write_text(
        json.dumps(sorted(current), ensure_ascii=False, indent=2),
        encoding="utf-8"
    )

    print(f"监控成功：{len(topics)} 个话题")
    print(f"新发现：{len(new_topics)} 个话题")

if __name__ == "__main__":
    main()
