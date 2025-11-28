# UP Vendas Clone

### Overview
This project is a clone of UP Vendas, a fintech platform for direct sales management. It automates payment splitting and multi-level commission distribution for resellers. The platform offers financial management, branding customization, and order tracking, supporting a multi-tenant architecture with hierarchical levels for administration, company management, reseller operations, and end-customer interactions. The business vision is to provide a comprehensive, scalable solution for direct sales, enhancing market potential through robust features and a user-friendly experience.

### User Preferences
I prefer clear and concise explanations. When making changes, please outline the proposed modifications and their impact before proceeding. I value iterative development and detailed explanations for complex features. Do not make changes to files related to `changelogs`, `update logs`, or `date-wise entries`.

### System Architecture
The system utilizes a modern web stack with a multi-tenant architecture supporting four hierarchical levels: Platform (Admin Master), Company/Brand, Reseller/Consultant, and End Customer, ensuring segregated data and customizable experiences.

-   **Frontend**: React, TypeScript, and Vite, with UI components styled using `shadcn-ui` and Tailwind CSS. React Query manages data fetching.
-   **Backend**: Supabase, leveraging PostgreSQL for the database and Edge Functions for serverless logic.
-   **UI/UX**: Provides dynamic branding capabilities (accent color, palette, logos with automatic color extraction) with real-time synchronization via Supabase Realtime subscriptions. Includes comprehensive admin and reseller dashboards for product management, sales tracking, and financial oversight.
-   **Technical Implementations**:
    -   Automated multi-level commission calculation and distribution with dynamic tiers.
    -   Payment link generation for resellers with customizable product sharing.
    -   Financial management, including withdrawal processing with D+1 (PIX), D+30 (Card), and D+0 (Cash) rules.
    -   Real-time stock updates, order tracking, and a Point of Sale (POS) system supporting PIX, Card, and Cash payments.
    -   Store builder interface for resellers with drag-and-drop customization and product filtering.
    -   Smart inventory management with best-selling product tracking, configurable low stock thresholds, real-time alerts (toast notifications and notification bell), and an inventory forecasting system based on sales data.
    -   Reseller analytics dashboard showing monthly sales volume, reseller profit, and company profit breakdown per reseller with expandable monthly history.
    -   Reseller profile personalization, allowing photo uploads, social media links, and bios.
    -   System for detecting significant drops (30% or more) in reseller sales compared to their average, generating alerts for administrators.
    -   Product request system allowing resellers to request products from company stock.
    -   Public-facing pages for products, checkout, storefronts, order success, and order tracking.

### Gamification System
The platform includes a complete gamification and ranking system to engage resellers:

-   **XP and Levels**: Resellers earn XP from sales. XP formula: `floor(100 * level^1.5)`
-   **Streaks**: Consecutive days with sales are tracked with bonus XP for milestones (7, 30, 100 days)
-   **Badges**: Achievement system with 6 categories (sales, streak, customers, referrals, ranking, special) and 4 rarities (common, rare, epic, legendary)
-   **Leagues**: 7-tier league system (Bronze, Prata, Ouro, Platina, Diamante, Mestre, Lenda) with weekly promotions/demotions
-   **Challenges**: Daily, weekly, and monthly challenges with XP rewards
-   **Rewards (Optional)**: Company-configurable prize system for reaching milestones

**Pages:**
-   `/reseller/gamification`: Reseller view with XP progress, streak, league, challenges, badges, and activity feed
-   `/admin/gamification`: Admin management with overview stats, configuration, CRUD for badges/challenges/rewards, and rankings

**Database Setup Required:**
Run the SQL migration script `SETUP_GAMIFICATION_SYSTEM.sql` in Supabase SQL Editor to create the gamification tables.

### External Dependencies
-   **Supabase**: PostgreSQL database, Edge Functions, and Storage for file uploads.
-   **Stripe**: Payment processing and automated payment splitting.
-   **shadcn-ui**: Component library for UI development.
-   **React Query**: Data fetching, caching, and state management.
-   **Vite**: Build tool and development server.
-   **npm**: Package manager.