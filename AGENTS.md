# FLEX Project — Agent & Developer Guide

Ushbu hujjat FLEX loyihasida ishlovchi har qanday AI agent (Antigravity, Claude Code, Cursor, Codex) va dasturchilar uchun yagona yo'riqnoma hisoblanadi.

---

## 1. Loyiha haqida va Arxitektura

**FLEX** — Telegram Mini App ekotizimida ishlovchi **Multi-tenant SaaS Marketplace** platformasi.
Har bir do'kon o'z Telegram boti orqali mijozlarga o'z Mini App do'konini taqdim etadi (White-label), lekin tizim bitta umumiy backend va bitta ma'lumotlar bazasida (`store_id` bo'yicha) ishlaydi.

### Monorepo strukturasi:
- `apps/server`: Express.js backend (Raw SQL `pg`, Redis kesh, Telegram Webhook, JWT auth).
- `apps/client`: Mijozlar uchun Telegram Mini App (React 19 + Vite + TailwindCSS + @telegram-apps/sdk-react).
- `apps/admin`: Do'kondorlar va Super Admin uchun Veb Boshqaruv Paneli (React 19 + Vite + TailwindCSS).
- `packages/shared`: Umumiy TypeScript tiplari va Zod validatsiya sxemalari (`@flex/shared`).

---

## 2. Infratuzilma va Hosting (Production)

| Servis | Hosting platforma | Loyiha nomi / Domen | Vazifasi |
|---|---|---|---|
| **Database** | **Neon.tech** (PostgreSQL 16) | Frankfurt AWS pooler | Barcha jadvallar va do'konlar ma'lumotlari |
| **Backend** | **Render.com** (Web Service) | `flex` Web Service | REST API, Webhooklar, POS integratsiya |
| **Client Frontend** | **Vercel** | `flex-client` (`https://flex-client-eta.vercel.app`) | Xaridorlar Telegram Mini App'i |
| **Admin Frontend** | **Vercel** | `flex-admin` (`https://flex-admin-orpin.vercel.app`) | Do'kondor va Super Admin Dashboardi |

---

## 3. QAT'IY QOIDALAR (Barcha agentlar uchun MAJBURIY!)

1. **Yagona ishchi branch:** `adham`
   - Barcha o'zgarishlar, kod yozish, testlar va commit/push FAQAT `adham` branchida qilinadi.
   - **`main` BRANCHIGA TEGINISH QAT'IYAN TAQIQLANGAN!**
   - Hech qachon `main` ga checkout, merge yoki push qilinmasin.
   - Production reliz va `main` ga merge qilish huquqi **100% loyiha egasiga (Adham)** tegishli.

2. **Database & SQL:**
   - **ORM ISHLATILMAYDI** (Prisma, TypeORM, Drizzle taqiqlangan).
   - Faqat parametrlashtirilgan Raw SQL (`query('SELECT ... WHERE store_id = $1', [storeId])`).
   - String interpolation (`${id}`) mutlaqo taqiqlangan!
   - Har bir queryda `store_id` bo'lishi shart (multi-tenancy izolyatsiyasi).

3. **TypeScript:**
   - `strict: true`, `any` tipi taqiqlangan.

---

## 4. Vercel bilan ishlash va Loglarni kuzatish

Loyihada **Vercel CLI** global o'rnatilgan (`vercel@latest`).

### Autentifikatsiya:
```bash
vercel whoami
# Agar login qilinmagan bo'lsa:
vercel login
```

### Loglarni kuzatish va Monitoring:
```bash
# Jonli loglarni oqim (stream) ko'rinishida kuzatish:
vercel logs --scope adhams-projects-45c04bd4 --project flex-client --follow
vercel logs --scope adhams-projects-45c04bd4 --project flex-admin --follow

# So'nggi xatoliklar va so'rovlar tarixini ko'rish:
vercel logs --scope adhams-projects-45c04bd4 --project flex-client
vercel logs --scope adhams-projects-45c04bd4 --project flex-admin

# Deployment holati va konfiguratsiyasini tekshirish:
vercel inspect --scope adhams-projects-45c04bd4 https://flex-client-eta.vercel.app
vercel inspect --scope adhams-projects-45c04bd4 https://flex-admin-orpin.vercel.app

# Barcha Vercel loyihalarini ko'rish:
vercel project ls
```

### Build va Monorepo qoidasi:
- `apps/client` va `apps/admin` ning `package.json` fayllarida `"prebuild": "npm run build -w @flex/shared"` mavjud.
- Shuning uchun Vercel'da alohida buyruq kiritish shart emas — standart `npm run build` o'zi avval `@flex/shared` ni yig'adi, so'ng frontendni yig'adi.
- Har ikkala frontendda SPA sahifalash (reload paytida 404 chiqmasligi) uchun `vercel.json` fayllari kiritilgan.

---

## 5. Yangi funksiyalar qo'shish tartibi

1. `packages/shared/src/` da tiplar va Zod sxemalarni aniqlash.
2. `apps/server/src/modules/<modul>/` da repository (SQL), service (biznes logika), controller va route yozish.
3. Kerak bo'lsa `apps/server/src/db/migrations/` ga yangi migratsiya qo'shish.
4. `apps/client` va `apps/admin` frontendlarida UI komponentlarni ulash.
5. `npm run build` orqali butun monoreponi tekshirish.
6. Commit va push amallarini **faqat `adham`** branchiga yo'naltirish.
