# GachaMerch

A Genshin Impact-themed gacha merchandise platform buy, collect, and manage rare weapons using an in-game coin system.

---

## Repositories

| Repo                                                         | Stack                          | Description          |
| ------------------------------------------------------------ | ------------------------------ | -------------------- |
| [GachaMerch-BE](https://github.com/GachaMerch/GachaMerch-BE) | Node.js · Express · PostgreSQL | REST API backend     |
| [GachaMerch](https://github.com/GachaMerch/GachaMerch)       | Flutter · Dart                 | Mobile app (Android) |

---

## Features

- **Shop** — browse weapons by rarity & price, purchase with coins
- **Inventory** — view collected weapons you own
- **Weapon Detail** — full weapon info (stats, passive, ascension material)
- **Notifications** — transaction and update notifications
- **Profile** — user account management
- **Admin Panel** — manage weapons (create, edit, delete)
- **Auth** — login via email/password and Google Sign-In
- **Dark / Light Mode** — adaptive theme, default dark

---

## Architecture

```
GachaMerch (Flutter)  ──────►  GachaMerch-BE (Express)  ──────►  PostgreSQL
     Mobile App                    REST API                         Database
```

**Backend** — Express.js v5, Prisma ORM, JWT + Google OAuth, Swagger UI (`/api/docs`)

**Frontend** — Flutter 3.8+, Dart, adaptive theming, Android

---

## API Base URL

| Environment              | URL                                 |
| ------------------------ | ----------------------------------- |
| Production               | `https://gachamerch-be.drian.my.id` |
| Local (Android emulator) | `http://10.0.2.2:3000`              |

---

## Getting Started

See the setup guide in each repository:

- [Backend Setup](https://github.com/GachaMerch/GachaMerch-BE#getting-started)
- [Mobile Setup](https://github.com/GachaMerch/GachaMerch#getting-started)
