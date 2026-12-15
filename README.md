🌐 **English** · [فارسی](README.fa.md)

# TelegramBot-MakeSessions-OnlineSim.io

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Telethon](https://img.shields.io/badge/Telethon-Telegram%20MTProto-26A5E4?logo=telegram&logoColor=white)
![OnlineSim](https://img.shields.io/badge/API-OnlineSim.io-green)

A Telegram bot built with Telethon that automates purchasing virtual phone numbers from [OnlineSim.io](https://onlinesim.io) and creating `.session` files for Telegram accounts.

> **Note:** This repository is an older codebase and is provided as-is.

## Screenshots

| Admin Panel | Country Selection |
| :---: | :---: |
| ![Admin Panel](./readme/admin_panel.png) | ![Buy Panel](./readme/buy_phone_number.png) |

## Features

- **Admin-Only Access**: Restricts `/start` and all inline callbacks to private chats from user IDs listed in `Config/Config.json`.
- **Balance Check**: Fetches and displays the current OnlineSim account balance.
- **Multi-Country Virtual Numbers**: Inline keyboard supporting 15 countries (Vietnam, India, Indonesia, Brazil, Kazakhstan, Israel, Ireland, Afghanistan, Egypt, Argentina, Mexico, Venezuela, Nepal, Belarus, Thailand).
- **Automated Session Creation**: Purchases a number, requests a Telegram verification code, polls OnlineSim for the SMS code, signs up the account, and sends the resulting `<number>.session` file directly in Telegram.
- **Rotating API Credentials**: Picks a random `Api_ID` / `Api_Hash` pair from `Sessinos/APIS/APIs.json` for each session creation attempt.
- **Automatic Error Handling & Cancellation**: Handles `PhoneNumberBannedError`, `PhoneNumberInvalidError`, `FloodWaitError`, non-SMS delivery (`SentCodeType.APP`), `TRY_AGAIN_LATER`, and verification timeouts (300s) by removing the local `.session` file and cancelling the number on OnlineSim.
- **File Logging**: Logs activity to `log.txt`.

## Tech Stack

- **Language**: Python 3
- **Telegram Client & Bot**: `telethon`
- **HTTP Client**: `requests`
- **External API**: OnlineSim API (`onlinesim.ru` / `onlinesim.io`)

## Project Structure

```text
.
├── Api/
│   └── Api.py                  # OnlineSim API wrapper (balance, buy_number, get_sms, change_status, cancel)
├── Config/
│   └── Config.json             # Bot credentials and authorized admin IDs
├── KeyBoard/
│   └── KeyBoard.py             # Inline keyboard layouts (admin menu & country list)
├── Sessinos/
│   ├── APIS/
│   │   ├── APIs.json           # Pool of Telegram API ID/Hash pairs for session creation
│   │   └── doct.txt            # Format example for APIs.json
│   └── SessionCreator.py       # Automated Telegram sign-up and SMS polling logic
├── readme/
│   ├── admin_panel.png
│   └── buy_phone_number.png
├── log.txt                     # Runtime log file
├── main.py                     # Bot entrypoint and callback handlers
└── README.md
```

## Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/Arbabpouri/TelegramBot-MakeSessions-OnlineSim.io.git
   cd TelegramBot-MakeSessions-OnlineSim.io
   ```

2. **Install dependencies**

   ```bash
   pip install telethon requests
   ```

3. **Configure the bot and API keys** (see [Configuration](#configuration) below).

## Configuration

### 1. Bot Settings (`Config/Config.json`)

| Key | Type | Description |
| :--- | :--- | :--- |
| `ApiID` | `integer` | Your Telegram `api_id` from [my.telegram.org](https://my.telegram.org) |
| `ApiHash` | `string` | Your Telegram `api_hash` from [my.telegram.org](https://my.telegram.org) |
| `Token` | `string` | Telegram Bot Token from [@BotFather](https://t.me/BotFather) |
| `Admins` | `list[int]` | List of Telegram user IDs allowed to use the bot |

### 2. OnlineSim API Key (`Api/Api.py`)

Set your OnlineSim API key inside `Request.__init__` in `Api/Api.py`:

```python
self.APIKEY = "YOUR_ONLINESIM_API_KEY"
```

### 3. Session API Pool (`Sessinos/APIS/APIs.json`)

Add one or more `{"Api_ID": "Api_Hash"}` entries under the `"API"` array in `Sessinos/APIS/APIs.json` (used randomly when creating new Telegram sessions).

## Usage

Start the bot:

```bash
python main.py
```

In Telegram (from an admin account listed in `Admins`):

- Send `/start` in a private chat with the bot to open the Persian admin panel.
- Use **موجودی پنل** (`balance`) to check your OnlineSim balance.
- Use **ساخت سشن** (`create`) and select a country to buy a virtual number and receive the generated `.session` file.
