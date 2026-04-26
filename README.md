# -*- coding: utf-8 -*-
import requests
import xml.etree.ElementTree as ET
from datetime import datetime
import schedule
import time
import threading

# ============================================================
# ТОХИРГОО
# ============================================================
CONFIG = {
    "telegram_bot_token": "8790987597:AAFxqqZj8PiWC6WPlZbslSKUpLeGryGXrxw",
    "telegram_chat_id":   "8705309056",

    "хот":        "Улаанбаатар",
    "latitude":   47.9077,
    "longitude":  106.8832,
    "timezone":   "Asia/Ulaanbaatar",

    "салхи_анхааруулга":  10,
    "салхи_аюул":         20,

    "илгээх_цаг":   "08:00",
    "үргэлж_илгээх": True,
}
# ============================================================


def цаг_агаар_татах():
    url = "https://api.open-meteo.com/v1/forecast"
    params = {
        "latitude": CONFIG["latitude"],
        "longitude": CONFIG["longitude"],
        "current": "temperature_2m,relative_humidity_2m,wind_speed_10m,weathercode",
        "daily": "temperature_2m_max,temperature_2m_min,wind_speed_10m_max,weathercode",
        "wind_speed_unit": "ms",
        "timezone": CONFIG["timezone"],
        "forecast_days": 5,
    }
    r = requests.get(url, params=params, timeout=10)
    r.raise_for_status()
    return r.json()


# 🔥 ЗАСВАРЛАСАН IKON
def ikon_medeenii_tatах():
    urls = [
        "https://ikon.mn/rss",
        "https://ikon.mn/rss.xml"
    ]

    headers = {"User-Agent": "Mozilla/5.0"}

    for url in urls:
        try:
            r = requests.get(url, headers=headers, timeout=10)
            r.raise_for_status()

            root = ET.fromstring(r.content)
            medeenuud = []

            for item in root.findall(".//item"):
                garchig = item.findtext("title", "").strip()
                link = item.findtext("link", "").strip()

                keywords = ["цаг агаар", "температур", "салхи", "бороо", "цас"]

                if any(k in garchig.lower() for k in keywords):
                    medeenuud.append({
                        "гарчиг": garchig,
                        "линк": link
                    })

                if len(medeenuud) >= 3:
                    break

            if medeenuud:
                return medeenuud

        except Exception as e:
            print(f"RSS алдаа ({url}):", e)

    return []


def цаг_агаарын_төлөв(code):
    return {
        0: "☀️ Цэлмэг",
        1: "⛅ Багавтар үүлтэй",
        2: "⛅ Багавтар үүлтэй",
        3: "☁️ Үүлэрхэг",
        45: "🌫 Манантай",
        48: "🌫 Манантай",
        51: "🌦 Шиврээ",
        53: "🌦 Шиврээ",
        55: "🌦 Шиврээ",
        61: "🌧 Бороо",
        63: "🌧 Бороо",
        65: "🌧 Бороо",
        71: "🌨 Цас",
        73: "🌨 Цас",
        75: "🌨 Цас",
        80: "🌧 Аадар",
        81: "🌧 Аадар",
        82: "🌧 Аадар",
        95: "⛈ Аянга",
    }.get(code, "🌤 Тодорхойгүй")


def салхи_түвшин(хурд):
    if хурд >= CONFIG["салхи_аюул"]:
        return "аюул"
    if хурд >= CONFIG["салхи_анхааруулга"]:
        return "анхааруулга"
    return "хэвийн"


def цаг_агаар_боловсруулах():
    data = цаг_агаар_татах()

    одоогийн = {
        "температур": data["current"]["temperature_2m"],
        "салхи": data["current"]["wind_speed_10m"],
        "чийгшил": data["current"]["relative_humidity_2m"],
        "код": data["current"]["weathercode"],
    }

    ГАРАГ = ["Даваа", "Мягмар", "Лхагва", "Пүрэв", "Баасан", "Бямба", "Ням"]

    таамаглал = []
    for i, огноо in enumerate(data["daily"]["time"]):
        д = datetime.strptime(огноо, "%Y-%m-%d")

        таамаглал.append({
            "гараг": ГАРАГ[д.weekday()],
            "дээд": data["daily"]["temperature_2m_max"][i],
            "доод": data["daily"]["temperature_2m_min"][i],
            "салхи": data["daily"]["wind_speed_10m_max"][i],
            "код": data["daily"]["weathercode"][i],
        })

    return одоогийн, таамаглал


def мессеж_бүтээх(одоогийн, таамаглал, гарчиг, ikon=None):
    мөр = []
    мөр.append(f"🌤 {гарчиг}")
    мөр.append(f"📍 {CONFIG['хот']} {datetime.now().strftime('%Y/%m/%d %H:%M')}")
    мөр.append("━"*26)

    мөр.append(f"🌡 {одоогийн['температур']:.0f}°C")
    мөр.append(f"💨 {одоогийн['салхи']:.0f} м/с")
    мөр.append(f"💧 {одоогийн['чийгшил']}%")
    мөр.append(цаг_агаарын_төлөв(одоогийн["код"]))

    мөр.append("━"*26)

    for д in таамаглал:
        мөр.append(f"{д['гараг'][:3]} {д['дээд']:.0f}/{д['доод']:.0f}°")

    if ikon:
        мөр.append("━"*26)
        мөр.append("📰 Ikon.mn")
        for м in ikon:
            мөр.append(f"• {м['гарчиг']}")
            мөр.append(f"{м['линк']}")

    return "\n".join(мөр)


def telegram_илгээх(text, chat_id=None):
    url = f"https://api.telegram.org/bot{CONFIG['telegram_bot_token']}/sendMessage"
    requests.post(url, json={
        "chat_id": chat_id or CONFIG["telegram_chat_id"],
        "text": text
    })


def өглөөний_мэдэгдэл():
    одоогийн, таамаглал = цаг_агаар_боловсруулах()
    ikon = ikon_medeenii_tatах()
    msg = мессеж_бүтээх(одоогийн, таамаглал, "Өглөөний мэдээ", ikon)
    telegram_илгээх(msg)


def команд_сонсох():
    offset = None

    while True:
        url = f"https://api.telegram.org/bot{CONFIG['telegram_bot_token']}/getUpdates"
        r = requests.get(url, params={"offset": offset, "timeout": 30})
        data = r.json()

        for upd in data.get("result", []):
            offset = upd["update_id"] + 1
            msg = upd.get("message", {})
            text = msg.get("text", "").lower()
            chat_id = msg.get("chat", {}).get("id")

            if text in ["одоо", "now"]:
                одоогийн, таамаглал = цаг_агаар_боловсруулах()
                ikon = ikon_medeenii_tatах()
                msg = мессеж_бүтээх(одоогийн, таамаглал, "Одоо", ikon)
                telegram_илгээх(msg, chat_id)


if __name__ == "__main__":
    өглөөний_мэдэгдэл()

    schedule.every().day.at(CONFIG["илгээх_цаг"]).do(өглөөний_мэдэгдэл)

    threading.Thread(target=lambda: [schedule.run_pending() or time.sleep(30) for _ in iter(int, 1)], daemon=True).start()

    команд_сонсох()
