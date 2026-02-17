# LINE Bot (GCP 龍蝦版)

這是一個執行在 GCP 上，由 OpenClaw 管理的 LINE 官方帳號後端。

## 環境變數 (Required)
- `LINE_CHANNEL_ACCESS_TOKEN`
- `LINE_CHANNEL_SECRET`

## 執行方式
```bash
python3 -m pip install -r requirements.txt
export LINE_CHANNEL_ACCESS_TOKEN='...'
export LINE_CHANNEL_SECRET='...'
python3 app.py
```
