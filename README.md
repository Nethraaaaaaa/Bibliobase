📚 BiblioBase

 maybe for bookworms... shhhhh 🤫

BiblioBase is a cozy online bookstore where you can buy, rent, thrift, and connect with fellow readers — all in one place. Built with React, Framer Motion, Tailwind CSS & Supabase.

✨ Features

- 📦 **Buy Books** — Browse books by genre and purchase them directly
- 🔖 **Rent Books** — Rent books on a weekly basis at affordable prices
- ♻️ **Thrift Store** — Buy second-hand books at low cost or list your own books for sale
- 👥 **Reader Communities** — Automatically connect with people who bought the same book. You choose whether to join or skip.
- 🛒 **Cart System** — Add books (buy or rent) to your cart and checkout seamlessly
- 💳 **Payment Flow** — Card and UPI payment UI with an animated checkout experience
- 🔐 **Auth System** — Secure sign up and login powered by Supabase Auth

🎨 UI Highlights

- 🌑 Cinematic hero page with a glowing book flying in and opening across the screen
- 🌿 Earthy color palette — warm creams, deep browns, amber, and parchment tones
- 🎬 Smooth page transitions and animations using Framer Motion
- 📚 Floating book/pencil particle animation on the login page
- 🛒 Animated cart character on the payment page
- 🎉 Confetti success screen after checkout

🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + Vite |
| Styling | Tailwind CSS |
| Animations | Framer Motion |
| Backend / DB | Supabase (PostgreSQL) |
| Auth | Supabase Auth |
| Routing | React Router v6 |
| Notifications | React Hot Toast |

🗄️ Database Schema

users           — id, name, email, avatar_url, created_at
books           — id, title, author, genre, description, cover_image_url,
                  price, condition, is_rentable, rent_price_per_week,
                  seller_id, stock, created_at
orders          — id, buyer_id, book_id, order_type, total_price, status, created_at
communities     — id, book_id, name, created_at
community_members — id, community_id, user_id, joined_at
cart            — id, user_id, book_id, quantity, order_type

 📁 Project Structure

bibliobase/
├── src/
│   ├── pages/
│   │   ├── HeroPage.jsx
│   │   ├── LoginPage.jsx
│   │   ├── HomePage.jsx
│   │   ├── PaymentPage.jsx
│   │   └── SuccessPage.jsx
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Sidebar.jsx
│   │   ├── BookCard.jsx
│   │   ├── CartDrawer.jsx
│   │   ├── CommunityModal.jsx
│   │   └── SellBookModal.jsx
│   ├── lib/
│   │   └── supabaseClient.js
│   └── App.jsx
├── .env
├── tailwind.config.js
└── README.md

 🚀 Getting Started

 1. Clone the repository


git clone https://github.com/your-username/bibliobase.git
cd bibliobase


2. Install dependencies

npm install

 3. Set up environment variables

Create a `.env` file in the root of your project:

VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

> You can find these in your Supabase project under **Settings → API**

 4. Set up the database

- Go to your Supabase project → **SQL Editor**
- Run the schema SQL to create all tables
- Insert the sample book data

 5. Run the app

npm run dev


The app will be live at `http://localhost:5173`

 📸 Pages Overview

| Page | Description |
|------|-------------|
| **Hero Page** | Animated glowing book intro with "Enter" button |
| **Login / Signup** | Floating particle background with frosted glass auth card |
| **Home Page** | Collapsible sidebar with New Books, Thrift, Rent, and Communities |
| **Payment Page** | Animated cart scene, order summary, card & UPI payment form |
| **Success Page** | Confetti explosion and community join prompts |

 🌱 Environment Variables

| Variable | Description |
|----------|-------------|
| `VITE_SUPABASE_URL` | Your Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Your Supabase public anon key |


🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

1. Fork the project
2. Create your feature branch — `git checkout -b feature/your-feature`
3. Commit your changes — `git commit -m 'Add some feature'`
4. Push to the branch — `git push origin feature/your-feature`
5. Open a Pull Request



## 👤 Author

Made with ☕ and a love for books.

> *"maybe for bookworms... shhhhh 🤫"*
