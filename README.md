# فروشگاه آنلاین E-Commerce Platform

یک پلتفرم فروشگاه آنلاین کامل و آماده برای اجرا با React، Node.js و MongoDB

## 🚀 ویژگی‌های اصلی

### فرانت‌اند
- ⚛️ React با Hooks و Context API
- 🎨 Tailwind CSS برای طراحی مدرن
- 📱 طراحی ریسپانسیو (RTL Support)
- 🔐 احراز هویت JWT
- 🛒 مدیریت سبد خرید
- 🔍 جستجو و فیلتر محصولات
- ⭐ سیستم امتیاز و نظرات

### بک‌اند
- 🖥️ Node.js + Express
- 🗄️ MongoDB برای ذخیره‌سازی اطلاعات
- 🔐 احراز هویت JWT
- ✅ اعتبارسنجی داده‌ها
- 📊 API RESTful

### صفحات و بخش‌ها
1. **صفحه اصلی** - نمایش محصولات پرفروش و دسته‌بندی‌ها
2. **لیست محصولات** - با فیلتر و جستجو پیشرفته
3. **جزئیات محصول** - تصاویر، توضیحات، نظرات
4. **سبد خرید** - مدیریت سفارشات
5. **ثبت‌نام/ورود** - احراز هویت کاربران
6. **پروفایل کاربر** - تاریخچه سفارشات
7. **تسویه‌حساب** - فرآیند خرید نهایی
8. **پنل ادمین** - مدیریت محصولات و سفارشات

## 📁 ساختار پروژه

```
ecommerce-platform/
├── frontend/                 # اپلیکیشن React
│   ├── src/
│   │   ├── components/      # کامپوننت‌های اصلی
│   │   ├── pages/          # صفحات مختلف
│   │   ├── context/        # Context API برای state management
│   │   ├── hooks/          # Custom Hooks
│   │   ├── services/       # سرویس‌های API
│   │   ├── utils/          # توابع کمکی
│   │   ├── styles/         # CSS و Tailwind
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── backend/                  # سرویس Node.js
│   ├── src/
│   │   ├── routes/         # مسیرهای API
│   │   ├── controllers/    # کنترلرها
│   │   ├── models/         # مدل‌های MongoDB
│   │   ├── middleware/     # middleware‌های اختصاصی
│   │   ├── utils/          # توابع کمکی
│   │   ├── config/         # تنظیمات
│   │   └── server.js
│   ├── package.json
│   └── .env.example
│
├── docs/                     # مستندات
│   ├── API.md
│   └── INSTALLATION.md
│
└── docker-compose.yml        # برای اجرای سریع
```

## ⚙️ نیازمندی‌ها

- Node.js v16+
- MongoDB v4.0+
- npm یا yarn

## 🔧 نصب و اجرا

### 1. Clone کردن پروژه
```bash
git clone https://github.com/Abbasgh1348/ecommerce-platform.git
cd ecommerce-platform
```

### 2. نصب وابستگی‌های بک‌اند
```bash
cd backend
npm install
```

### 3. تنظیم متغیرهای محیطی (بک‌اند)
```bash
cp .env.example .env
# سپس .env را ویرایش کنید
```

### 4. اجرای بک‌اند
```bash
npm run dev
# بک‌اند در http://localhost:5000 اجرا می‌شود
```

### 5. نصب وابستگی‌های فرانت‌اند (در terminal جدید)
```bash
cd frontend
npm install
```

### 6. اجرای فرانت‌اند
```bash
npm run dev
# فرانت‌اند در http://localhost:5173 اجرا می‌شود
```

## 🐳 استفاده از Docker Compose

```bash
docker-compose up -d
```

## 📖 مستندات API

برای مشاهده تمام API endpoints، به فایل `docs/API.md` مراجعه کنید.

## 🎨 رنگ‌های پروژه
- **رنگ اصلی:** آبی (Blue-600)
- **رنگ دوم:** نارنجی (Orange-500)
- **پس‌زمینه:** سفید/خاکستری روشن

## 🔐 احراز هویت

پروژه از JWT برای احراز هویت استفاده می‌کند. توکن‌ها در localStorage ذخیره می‌شوند.

## 📝 لایسنس

MIT License

## 👨‍💻 نویسنده

Abbasgh1348
