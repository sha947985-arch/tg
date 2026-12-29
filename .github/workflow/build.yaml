import psutil
import requests
import time

# ================= НАСТРОЙКИ =================
BOT_TOKEN = "8865847420:AAEMkiEeZ1j_2oBJBiyfVPW_1WKFMhI3Hco"
CHAT_ID = "-1004391078050"
# ============================================

def send_message(text):
    """Отправка сообщения в Telegram"""
    try:
        url = f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage"
        payload = {
            "chat_id": CHAT_ID,
            "text": (
                "📊 Мониторинг ПК:\n\n"
                f"🔹 Процессор (CPU): {text['cpu']}\n"
                f"🔹 Память (RAM): {text['ram']}\n"
                f"🔹 Диск: {text['disk']}\n"
                f"🔹 Сеть: {text['network']}"
            ),
            "parse_mode": "Markdown"
        }
        response = requests.post(url, json=payload, timeout=10)
        if response.status_code == 200:
            print("✅ Сообщение отправлено в ТГ")
            return True
        else:
            print(f"❌ Ошибка отправки (код: {response.status_code})", response.text)
            return False
    except Exception as e:
        print("❌ Ошибка при отправке:", e)
        return False

def get_system_info():
    """Сбор данных с компьютера"""
    try:
        cpu_percent = psutil.cpu_percent(interval=1)
        memory_percent = psutil.virtual_memory().percent
        disk_percent = psutil.disk_usage('/').percent
        net_speed = psutil.net_io_counters()
        network_recv = net_speed.bytes_recv / (1024**3)

        data = {
            'cpu': f"{cpu_percent}%",
            'ram': f"{memory_percent}%",
            'disk': f"{disk_percent}%",
            'network': f"{network_recv:.2f} Гб"
        }
        return data
    except Exception as e:
        print("Ошибка сбора данных:", e)
        return None

def main():
    print("🚀 Запущен мониторинг ПК...")
    print("💡 Сообщения будут уходить каждые 10 секунд.")
    while True:
        info = get_system_info()
        if info:
            send_message(info)
        time.sleep(10)

if __name__ == "__main__":
    main()
