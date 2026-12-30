# MKN Online Store

A full-stack fashion store built by a team of six for CS308 Software Engineering at Sabancı University (Fall 2025). Customers can browse products, order and return them, while product managers, sales managers and support agents work from their own screens.

This is my fork of the [team repository](https://github.com/yagmurgcm/CS308--OnlineStoreProject). Its `main` branch holds our final demo version.

![Product list for the women's category](docs/screenshots/product-list.jpg)

![Shopping cart with discounted items and order summary](docs/screenshots/cart.jpg)

## What it does

**Customers**
- Browse by category, search, filter and sort products
- Choose a color and size, with live stock information
- Fill a cart as a guest and keep it after signing in
- Check out, get a PDF invoice, track orders, cancel or request a return
- Rate and review products they have received, and keep a wishlist
- Chat with support

**Staff**
- **Product managers** manage products, stock, orders and returns, and approve reviews before they are published
- **Sales managers** set prices and discounts, view invoices, and follow revenue and profit
- **Support agents** pick up customer chats from a queue

## My contributions

I worked across the backend and frontend. My main areas were:

- **Reviews and ratings:** the full feature, from database to product page, including the approval step
- **Cart and stock:** separate cart items per color and size, stock warnings, and stock that drops after a sale
- **Admin panel:** screens for orders, reviews and products
- **Orders:** order history and tracking on the profile page, invoice and email improvements
- **Search and sorting:** search suggestions and sorting by popularity

## Tech stack

| Part | Technologies |
|:--|:--|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS |
| Backend | NestJS 11, TypeORM, Socket.IO, PDFKit, Nodemailer |
| Database | MySQL |
| Auth | JWT with role-based access |
| Tests | Jest, React Testing Library |

## Running it locally

You need Node.js 20 or newer and a MySQL 8 database.

1. Create an empty database and import `backend/db/onlinestore-seed.sql` for sample products.
2. Create `backend/.env`:

   ```env
   DB_HOST=localhost
   DB_PORT=3306
   DB_USERNAME=your_user
   DB_PASSWORD=your_password
   DB_NAME=onlinestore
   JWT_SECRET=any_long_random_text
   TYPEORM_SYNC=true
   ```

   `TYPEORM_SYNC=true` creates the missing tables. Use it only with a local database.

3. Start the backend on port 3001:

   ```bash
   cd backend
   npm install
   npm run start:dev
   ```

4. Start the frontend in a second terminal, then open http://localhost:3000:

   ```bash
   cd frontend
   npm install
   npm run dev
   ```

Email needs `MAIL_USER` and `MAIL_PASS`. The rest of the store works without them.

## Team

| Member | Roles & Responsibilities |
|:--------|:--------------------------|
| **Yağmur Geçim** | Scrum Master • Frontend • Backend |
| **Berkay Bilici** | Database Design & Management |
| **Fatih Geçkil** | Frontend Development |
| **Melih Durhasan** | Frontend Development |
| **Yiğit Narcı** | Backend Development |
| **Arda Karayel** | Backend Development |

We shared the work week by week, so everyone touched more than one part of the project.
