# پیپرکلیپ فارسی

فورک فارسی و راست‌چین Paperclip با فونت وزیر. این مخزن برای اجرای محلی و توسعهٔ نسخهٔ فارسی استفاده می‌شود.

## اجرای محلی

با Node.js 24.11 یا جدیدتر از ریشهٔ مخزن اجرا کنید.

```sh
corepack pnpm install --frozen-lockfile
corepack pnpm dev
```

برنامه به‌صورت پیش‌فرض در [پورت ۳۱۰۰](http://localhost:3100) در دسترس است.
برای اجرای محلی، PostgreSQL درون‌ساخت استفاده می‌شود.

```sh
corepack pnpm --filter @paperclipai/ui build
```

[راهنمای توسعه](doc/DEVELOPING.md) · [پروژهٔ اصلی](https://github.com/paperclipai/paperclip) · [مجوز MIT](LICENSE)
