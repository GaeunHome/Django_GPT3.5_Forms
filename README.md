# 簡易 GPT-3.5 模型回應輸出

[![Python](https://img.shields.io/badge/Python-3-3776AB)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-Framework-092E20)](https://www.djangoproject.com/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--3.5-412991)](https://openai.com/)

## 專案描述

透過 Django 表單輸入內容，呼叫 OpenAI GPT-3.5 模型產生回應並輸出至頁面。112學年度第1學期「資訊管理專題」（MI652L）的練習，用來熟悉 Django 表單處理與 OpenAI Chat Completions API 的串接方式。

## 系統設計

```
使用者 ──GET /robot/──▶ robot_view ──▶ index.html（姓名、描述表單）
使用者 ──POST /robot/─▶ robot_view
                          │ infoForm 驗證
                          ▼
                   ChatGPT_conversation(descriptions)
                          │ system prompt + 使用者描述
                          ▼
                   OpenAI gpt-3.5-turbo
                          │
                          ▼
                   result.html（顯示姓名、描述與模型回答）
```

| 元件 | 說明 |
|------|------|
| `robot/forms.py` | `infoForm`：`name`（最多 20 字）與 `descriptions`（多行文字） |
| `robot/views.py` | `robot_view` 處理表單，`ChatGPT_conversation` 組成 system／user 訊息呼叫模型 |
| `templates/` | `index.html` 輸入頁、`result.html` 結果頁 |
| `requirements.txt` | 固定 `openai==0.28.0`，對應程式使用的 `openai.ChatCompletion` 介面 |

同一個網址同時處理 GET（顯示表單）與 POST（送出後直接以 `result.html` 回應），所以送出後網址不會改變。

## 運作流程

### forms.py

建立 Django 內建表單。

### views.py - `robot_view`

1. 在 `index.html` 中輸入內容，將 `descriptions` 交由 `ChatGPT_conversation` 處理。
2. 結果會跳轉至 `result.html`（**網址不會更動**）。

### views.py - `ChatGPT_conversation`

1. 呼叫 GPT-3.5 模型。
2. API KEY 從環境變數 `OPENAI_API_KEY` 讀取（可寫在專案根目錄的 `.env`），system 的 prompt 需自行填入。
3. system、user 的關係可參照 OpenAI 的 Playground。
4. 回傳 `response.choices[0].message.content`，即 GPT-3.5 的回答。

## 專案結構

```
Django_GPT3.5_Forms/
├── src/
│   ├── manage.py               # Django 管理指令
│   ├── demo/                   # Django 專案設定
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── robot/                  # GPT 對話 App
│   │   ├── forms.py            # 表單定義
│   │   ├── views.py            # 視圖（含 GPT API 呼叫）
│   │   ├── urls.py
│   │   └── migrations/
│   └── templates/              # 模板
│       ├── index.html          # 輸入頁面
│       └── result.html         # 結果頁面
├── requirements.txt
├── .env.example                # 環境變數範例（複製成 .env 使用）
├── .gitignore
└── README.md
```

## 快速開始

1. 把 `.env.example` 複製成 `.env`，填入個人 OpenAI API KEY（`OPENAI_API_KEY`），並把 `src/robot/views.py` 中 `ChatGPT_conversation` 裡的 system prompt 改成需要的內容。
2. 安裝套件並啟動：

```bash
pip install -r requirements.txt
cd src
python manage.py runserver
```

3. 開啟 <http://127.0.0.1:8000/robot/>。

> `settings.py` 的 `SECRET_KEY` 未設定環境變數時會使用開發用的預設值；部署到正式環境時，請在環境變數或 `.env` 設定 `DJANGO_SECRET_KEY`。
