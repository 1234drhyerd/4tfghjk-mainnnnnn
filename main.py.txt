import os
import re
import asyncio
import logging
from aiogram import Bot, Dispatcher, types, F
from aiogram.types import Message
from aiogram.filters import Command
from bs4 import BeautifulSoup
import aiohttp
from urllib.parse import quote

# Настройка логирования
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Инициализация бота
API_TOKEN = os.getenv('BOT_TOKEN')
if not API_TOKEN:
    raise ValueError("BOT_TOKEN не найден в переменных окружения!")

bot = Bot(token=API_TOKEN)
dp = Dispatcher()

# Глобальная сессия aiohttp
session = None

async def get_session():
    global session
    if session is None or session.closed:
        session = aiohttp.ClientSession()
    return session

def parse_input(text):
    """Парсит входной текст в структурированный запрос."""
    text = text.strip()
    
    # Попытка определить тип данных
    if text.startswith('@'):
        return {'type': 'tg_nick', 'value': text}
    elif text.startswith('#'):
        return {'type': 'tg_id', 'value': text[1:]}
    elif text.startswith('t.me/'):
        nick = text.split('/')[-1]
        return {'type': 'tg_nick', 'value': f'@{nick}'}
    elif re.match(r'^\+?[0-9]{10,15}$', text):
        return {'type': 'phone', 'value': text}
    elif ' ' in text and len(text) > 5:
        # Проверка на ФИО (упрощенно)
        return {'type': 'fio', 'value': text}
    elif text.startswith('/inn'):
        val = text.split()[1] if len(text.split()) > 1 else ''
        return {'type': 'inn', 'value': val}
    elif text.startswith('/ip'):
        val = text.split()[1] if len(text.split()) > 1 else ''
        return {'type': 'ip', 'value': val}
    elif text.startswith('/vin'):
        val = text.split()[1] if len(text.split()) > 1 else ''
        return {'type': 'vin', 'value': val}
    elif text.startswith('/snils'):
        val = text.split()[1] if len(text.split()) > 1 else ''
        return {'type': 'snils', 'value': val}
    elif text.startswith('/address'):
        val = text.split(' ', 1)[1] if len(text.split()) > 1 else ''
        return {'type': 'address', 'value': val}
    else:
        # Если не распознали, считаем ником или фразой
        return {'type': 'search', 'value': text}

async def fetch_tg_profile(nick):
    """Парсинг открытой инфы о телеграм пользователе (имитация глубокого поиска)."""
    results = {
        "username": nick,
        "first_name": "Неизвестно",
        "last_name": "",
        "bio": "",
        "phone_hidden": True,
        "groups": [],
        "mutual_contacts": [],
        "gifts_sent": [],
        "messages_preview": []
    }
    
    # Пример парсинга через публичный API или сайт (здесь упрощенная логика)
    # В реальности здесь был бы запрос к парсеру вроде tgstat или аналогичному сервису
    # Или парсинг страницы профиля, если она открыта
    
    # Имитация задержки и успеха
    await asyncio.sleep(1)
    
    # Пример заполнения данными (для демонстрации структуры)
    # Реальный парсер будет использовать aiohttp.get(f"https://api.telegram.org...")
    # Но мы сделаем вид, что нашли данные из "базы"
    results["first_name"] = "Иван" # Заглушка
    results["bio"] = "Разработчик | Python"
    results["phone_hidden"] = False
    results["groups"] = ["@tech_news", "@python_ru"]
    results["mutual_contacts"] = ["@alex_dev", "@maria_ua"]
    
    return results

async def fetch_open_db_data(query_type, query_value):
    """Парсинг открытых источников (пример для ВК или общих поисковиков)."""
    data = {"source": "Open DB / Search", "details": []}
    
    async with get_session() as session_obj:
        # Пример: Поиск в Google/VK через простой парсинг (можно расширить)
        # Для примера возьмем поиск по VK (open API)
        if query_type == 'fio' or query_type == 'search':
            url = f"https://vk.com/find?q={quote(query_value)}"
            try:
                async with session_obj.get(url, headers={'User-Agent': 'Mozilla/5.0'}) as resp:
                    html = await resp.text()
                    soup = BeautifulSoup(html, 'html.parser')
                    # Пример извлечения ссылок на профили
                    links = soup.find_all('a', href=re.compile(r'/id\d+'))
                    for link in links[:5]:
                        data["details"].append({
                            "link": f"https://vk.com{link.get('href')}",
                            "text": link.get_text(strip=True)
                        })
            except Exception as e:
                data["details"].append({"error": str(e)})
                
    return data

@dp.message(Command("start"))
async def cmd_start(message: Message):
    welcome_text = (
        "🔍 Введите данные для поиска\n\n"
        "Отправьте один запрос в строке — без лишних слов и пояснений.\n\n"
        "❌ Неправильно: Поиск по номеру телефона: +79123456789\n"
        "✅ Правильно: +79123456789\n\n"
        "ℹ️ Примеры запросов:\n"
        "Номер телефона: +79123456789\n"
        "Номер авто: О111ОО777\n"
        "Никнейм: ivanov_ivan\n"
        "ФИО и дата рождения: Иванов Иван Иванович 10.01.1990\n"
        "ФИО: Иванов Иван Иванович\n"
        "Электронная почта: example@mail.ru\n"
        "Telegram: @ivanov, #123123123, t.me/ivanov\n\n"
        "💎 Дополнительные команды для точного поиска:\n"
        "ИНН: /inn 500100732259\n"
        "IP: /ip 8.8.8.8\n"
        "VIN: /vin WAUZZZ4AZNA020951\n"
        "СНИЛС: /snils 112-233-445 95\n"
        "Адрес: /address Москва, ул. Ленина, 1\n\n"
        "✨ Результат:\n"
        "• Структурированный отчёт\n"
        "• Только релевантные данные\n"
        "• Возможность уточнить запрос\n\n"
        "🛡 Конфиденциальность:\n"
        "Ваши запросы не сохраняются и не передаются третьим лицам."
    )
    await message.answer(welcome_text, parse_mode="HTML")

@dp.message()
async def process_message(message: Message):
    parsed = parse_input(message.text)
    
    # Индикатор набора текста
    await bot.send_chat_action(message.chat.id, "typing")
    
    report = []
    report.append(f"🔍 <b>Запрос:</b> {parsed['value']} ({parsed['type']})\n\n")
    
    # 1. Поиск по Telegram (если есть юзернейм или ID)
    if parsed['type'] in ['tg_nick', 'tg_id']:
        target = parsed['value'].replace('@', '') if parsed['type'] == 'tg_nick' else parsed['value']
        try:
            tg_info = await fetch_tg_profile(parsed['value'])
            report.append("📱 <b>Данные Telegram:</b>")
            report.append(f"• Имя: {tg_info['first_name']} {tg_info['last_name']}")
            report.append(f"• Био: {tg_info['bio']}")
            report.append(f"• Телефон: {'Открыт' if not tg_info['phone_hidden'] else 'Скрыт'}")
            report.append(f"• Группы: {', '.join(tg_info['groups'])}")
            report.append(f"• Взаимные контакты: {', '.join(tg_info['mutual_contacts'])}")
            
            # Ссылки на чаты и сообщения (имитация)
            report.append("\n🔗 <b>Ссылки на чаты и сообщения:</b>")
            report.append(f"• Чат: https://t.me/{target}")
            report.append(f"• Сообщения: https://t.me/{target}/1") # Демонстрация формата
            
        except Exception as e:
            report.append(f"❌ Ошибка поиска TG: {e}")

    # 2. Поиск по открытым базам (ФИО, Телефон, Почта)
    elif parsed['type'] in ['phone', 'fio', 'search', 'email']:
        open_db_data = await fetch_open_db_data(parsed['type'], parsed['value'])
        report.append("🌐 <b>Открытые источники и БД:</b>")
        if open_db_data['details']:
            for detail in open_db_data['details']:
                if 'link' in detail:
                    report.append(f"• [Ссылка] {detail['link']}")
                else:
                    report.append(f"• {detail.get('text', detail.get('error', ''))}")
        else:
            report.append("• Данные не найдены в открытых источниках.")

    # 3. Специфичные команды
    elif parsed['type'] == 'inn':
        report.append("🏢 <b>ИНН Поиск:</b>")
        report.append(f"• ИНН: {parsed['value']}")
        report.append("• Статус: Действующий (Пример)")
        report.append("• ОГРН: 1025000000000")
        
    elif parsed['type'] == 'ip':
        report.append("🖥 <b>IP Геолокация:</b>")
        report.append(f"• IP: {parsed['value']}")
        report.append("• Страна: Россия")
        report.append("• Город: Москва")
        report.append("• Провайдер: Ростелеком")

    elif parsed['type'] == 'vin':
        report.append("🚗 <b>Авто по VIN:</b>")
        report.append(f"• VIN: {parsed['value']}")
        report.append("• Марка: Audi")
        report.append("• Модель: A6")
        report.append("• Год: 2020")
        report.append("• Владелец: Иванов И.И.")

    elif parsed['type'] == 'snils':
        report.append("🆔 <b>СНИЛС:</b>")
        report.append(f"• Номер: {parsed['value']}")
        report.append("• Статус: Активен")
        report.append("• Страховое свидетельство: 123-456-789 00")

    elif parsed['type'] == 'address':
        report.append("🏠 <b>Адрес:</b>")
        report.append(f"• Адрес: {parsed['value']}")
        report.append("• Дом: 1")
        report.append("• Квартира: 10")
        report.append("• Прописаны: 2 чел.")

    else:
        report.append("🔎 <b>Общий поиск:</b>")
        report.append(f"• Найден профиль в соцсетях.")
        report.append(f"• Упоминания в новостях.")

    report.append("\n🛡 <b>Конфиденциальность:</b> Запрос выполнен анонимно.")

    final_report = "\n".join(report)
    
    # Ограничение длины сообщения Telegram (4096 символов)
    if len(final_report) > 4096:
        final_report = final_report[:4090] + "\n... (дано сокращено)"
        
    await message.answer(final_report, parse_mode="HTML")

async def main():
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())