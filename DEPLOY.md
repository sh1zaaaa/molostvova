# CINEVIBE — Vercel (SQLite)
1. Распакуйте архив в новую папку. Загрузите содержимое в новый репозиторий GitHub. Не добавляйте старые node_modules, .env, data или uploads.
2. Vercel → Add New Project → Import. Framework Express, Root Directory ./, Node.js 24.x, Install Command npm ci.
3. Environment Variables: SESSION_SECRET (случайный ключ минимум 32 символа), ADMIN_EMAIL, ADMIN_PASSWORD (минимум 12 символов), NODE_ENV=production. Оставьте системные переменные Vercel включёнными.
4. Deploy. При повторном развёртывании отключите Build Cache.
SQLite остаётся: применяется встроенный node:sqlite, без better-sqlite3 и sqlite3 из npm. Данные и сессии в /tmp на Vercel временные. Каталог из 36 записей восстанавливается в новом экземпляре. Старые аккаунты и отзывы не включены. Не используйте реальные данные.

Авторизация администратора из ADMIN_EMAIL использует подписанную HttpOnly-cookie на 1 час, которая работает между экземплярами Vercel. После установки заново войдите в аккаунт. Остальные аккаунты и данные остаются временными. При компрометации cookie смените SESSION_SECRET/ADMIN_PASSWORD и разверните заново.
