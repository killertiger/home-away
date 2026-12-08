# HomeAway

Full-stack Airbnb clone built with Next.js 14 (App Router) and TypeScript. Users can list their properties, browse and search rentals, save favorites, leave reviews and book stays with payments processed through Stripe.

Based on the course [Mastering Next.js: Build an Airbnb Clone from Scratch](https://bairesdev.udemy.com/course/mastering-nextjsbuild-an-airbnb-clone-from-scratch-2024) ([original repository](https://github.com/john-smilga/nextjs-course-home-away/tree/main/02-home-away-project)).

## Features

- **Authentication** with Clerk and user profiles with avatar upload
- **Property listings**: create, edit and delete rentals with images, amenities, location and pricing
- **Browse & search**: filter properties by category and search by name
- **Property details**: interactive map, amenities, host info and social sharing
- **Favorites** and **reviews** with ratings
- **Bookings**: date selection with blocked dates, price calculation and Stripe embedded checkout
- **Host dashboard**: reservations received with stats (nights booked and earnings)
- **Admin dashboard**: app-wide stats and a bookings chart (restricted to an admin user)

## Tech Stack

Next.js 14 · TypeScript · Prisma · PostgreSQL (Supabase) · Supabase Storage · Clerk · Stripe · Tailwind CSS · shadcn/ui · Zod · Zustand · Leaflet · Recharts

## Getting Started

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root (see [Environment variables](#environment-variables)).

3. Push the Prisma schema to the database:

   ```bash
   npx prisma db push
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

   Open http://localhost:3000.

### Environment variables

```bash
# Database (Supabase / PostgreSQL)
DATABASE_URL="{SUPABASE_TRANSACTION_CONNECTION_URL}?pgbouncer=true&connection_limit=1"
DIRECT_URL="{SUPABASE_SESSION_CONNECTION_URL}"

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

# Supabase Storage (property and profile images)
SUPABASE_URL=
SUPABASE_KEY=

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=

# App
NEXT_PUBLIC_WEBSITE_URL=http://localhost:3000
# Clerk user ID allowed to access /admin
ADMIN_USER_ID=
```

### Prisma

Open Prisma Studio (http://localhost:5555):

```bash
npx prisma studio
```

Push schema changes to the database:

```bash
npx prisma db push
```

## References

### External packages

- [shadcn/ui](https://ui.shadcn.com/) - Beautifully designed components that you can copy and paste into your apps.
- [react-icons](https://react-icons.github.io/react-icons/) - Include popular icons in your React projects easily.
- [zod](https://zod.dev/) - TypeScript-first schema validation with static type inference.
- [prisma](https://www.prisma.io/) - Simplify working and interacting with databases.
- [world-countries](https://www.npmjs.com/package/world-countries) - List of world countries in JSON, CSV, XML and YAML.
- [use-debounce](https://www.npmjs.com/package/use-debounce) - React libraries for debouncing without tears!
- [react-share](https://www.npmjs.com/package/react-share) - Social media share buttons and share counts for your React apps.
- [Leaflet](https://leafletjs.com/) - JavaScript library for mobile-friendly interactive maps.
- [Zustand](https://zustand.docs.pmnd.rs/getting-started/introduction) - A small, fast, and scalable bare-bones state management solution.
- [recharts](https://recharts.org/) - A composable charting library built on React components.

### External services

- [Clerk](https://clerk.com/) - User management and authentication.
- [Supabase](https://supabase.com/) - PostgreSQL database and file storage.
- [Stripe](https://stripe.com/) - Payment gateway.

### Recommended VS Code extensions

- [Prisma](https://marketplace.visualstudio.com/items?itemName=Prisma.prisma)
