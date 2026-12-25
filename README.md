# StarMaker Room Assistant Bot

यह Python + aiogram 3 + SQLite पर आधारित Telegram बॉट है। यह केवल यूज़र द्वारा जोड़ी गई Room ID, शीर्षक और नोट्स को व्यवस्थित करता है।

## सीमाएँ
- यह StarMaker का आधिकारिक API client नहीं है।
- यह locked/private rooms में प्रवेश नहीं करता और न ही access control bypass करता है।
- `/status` केवल इस बॉट के SQLite रिकॉर्ड की मौजूदगी बताता है; यह live room status नहीं है।
- StarMaker से जुड़ी वास्तविक जानकारी केवल आधिकारिक/अनुमत API उपलब्ध होने पर ही जोड़ी जा सकती है।

## Setup
1. Python 3.11+ और FFmpeg की आवश्यकता इस संस्करण को नहीं है।
2. `pip install -r requirements.txt`
3. `.env.example` की कॉपी `.env` नाम से बनाएँ।
4. BotFather से token लेकर `BOT_TOKEN` में डालें।
5. अपना Telegram numeric user ID `ADMIN_IDS` में डालें।
6. `python main.py` चलाएँ।

## Commands
User: `/start`, `/help`, `/room ROOM_ID`, `/addroom ROOM_ID | TITLE | NOTE`,
`/status ROOM_ID`, `/addfavorite ROOM_ID`, `/removefavorite ROOM_ID`,
`/favorites`, `/profile`, `/vip`

Admin: `/admin`, `/stats`, `/ban USER_ID`, `/unban USER_ID`,
`/addvip USER_ID`, `/removevip USER_ID`, `/broadcast MESSAGE`

## Hosting
Worker/background process के रूप में `python main.py` चलाएँ। Free hosting में sleep, runtime, storage और outbound network की सीमाएँ हो सकती हैं। SQLite फ़ाइल को persistent disk/volume पर रखें, अन्यथा redeploy पर data मिट सकता है।
