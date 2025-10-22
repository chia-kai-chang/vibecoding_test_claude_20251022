# Flask 小型電商網站

這是一個使用 Flask 建立的小型電商網站，適合內部員工使用。

## 功能特色

### 👤 會員系統
- 用戶註冊與登入
- 密碼加密保護
- 會員權限管理

### 🛍️ 商品管理
- 瀏覽商品列表
- 查看商品詳情
- 管理員可新增/編輯/刪除商品
- 商品圖片上傳

### 📦 訂單系統
- 會員可下訂單
- 查看個人訂單記錄
- 管理員可查看所有訂單

### 🔐 管理後台
- 商品管理
- 用戶管理
- 訂單管理

## 安裝步驟

1. **安裝依賴套件**
```bash
pip install -r requirements.txt
```

2. **初始化資料庫**
```bash
python app.py
```
然後在瀏覽器訪問: `http://localhost:5000/init-db`

3. **啟動網站**
```bash
python app.py
```

4. **訪問網站**
打開瀏覽器，前往: `http://localhost:5000`

## 預設管理員帳號

- **用戶名**: admin
- **密碼**: admin123
- **Email**: admin@example.com

⚠️ **重要**: 首次使用後請務必修改管理員密碼！

## 專案結構

```
.
├── app.py                  # 主程式
├── requirements.txt        # 依賴套件
├── shop.db                # SQLite 資料庫（自動生成）
├── static/                # 靜態文件
│   ├── css/
│   │   └── style.css      # 樣式表
│   └── uploads/           # 商品圖片上傳目錄
└── templates/             # HTML 模板
    ├── base.html          # 基礎模板
    ├── index.html         # 首頁
    ├── login.html         # 登入頁面
    ├── register.html      # 註冊頁面
    ├── product_detail.html # 商品詳情
    ├── add_product.html   # 新增商品
    ├── edit_product.html  # 編輯商品
    ├── admin_products.html # 商品管理
    ├── admin_users.html   # 用戶管理
    ├── admin_orders.html  # 訂單管理
    └── my_orders.html     # 我的訂單
```

## 使用說明

### 一般用戶
1. 註冊新帳號
2. 登入系統
3. 瀏覽商品並下單
4. 查看訂單記錄

### 管理員
1. 使用管理員帳號登入
2. 在導航欄點選「管理後台」
3. 可以管理商品、查看用戶、處理訂單

## 資料庫架構

### User (用戶表)
- id: 用戶ID
- username: 用戶名
- email: Email
- password: 密碼（加密）
- is_admin: 是否為管理員
- created_at: 註冊時間

### Product (商品表)
- id: 商品ID
- name: 商品名稱
- description: 商品描述
- price: 價格
- stock: 庫存
- image: 圖片檔名
- created_at: 建立時間

### Order (訂單表)
- id: 訂單ID
- user_id: 用戶ID
- product_id: 商品ID
- quantity: 數量
- total_price: 總金額
- status: 訂單狀態
- created_at: 訂單時間

## 安全性建議

1. **修改 SECRET_KEY**: 在 `app.py` 中將 `SECRET_KEY` 改為隨機字串
2. **修改管理員密碼**: 首次登入後立即修改
3. **使用 HTTPS**: 正式環境請使用 HTTPS
4. **定期備份資料庫**: 定期備份 `shop.db` 文件

## 擴展功能建議

- 購物車功能
- 支付整合
- 訂單狀態更新
- Email 通知
- 商品分類
- 商品搜尋
- 評價系統

## 技術棧

- **後端**: Flask
- **資料庫**: SQLite + SQLAlchemy
- **前端**: Bootstrap 5
- **認證**: Werkzeug Security

## 授權

此專案僅供學習和內部使用。