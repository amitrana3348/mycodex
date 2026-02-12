# Course Platform + Website Builder Blueprint

This repository now contains a practical starter blueprint for building a web app that can later be ported to mobile.

## 1) Product vision
Build an all-in-one platform where:
- Students can browse, buy, and consume online courses.
- Admins can sell **individual courses** and **bundles**.
- Users can manage accounts, enrollments, and progress.
- Marketing/content teams can publish blogs.
- Non-technical users can create landing pages with a **drag-and-drop website builder**.

## 2) Recommended stack (mobile-ready)
To support web now and mobile later with minimal rewrite:

### Frontend
- **Next.js (React + TypeScript)** for web app and SSR marketing pages.
- **Tailwind CSS + shadcn/ui** for fast UI development.
- **TanStack Query** for API data fetching and caching.

### Mobile path
- Build a parallel **Expo React Native** app later.
- Reuse business logic (validation, API client, auth rules) through a shared package in a monorepo.

### Backend
- **NestJS** (TypeScript) or **Next.js API routes** for MVP.
- **PostgreSQL** + **Prisma ORM**.
- **Redis** for caching/session/rate limiting.

### Payments and infra
- **Stripe** for one-time purchases, bundles, and coupons.
- **S3-compatible storage** for course media and website-builder assets.
- Deploy with **Vercel (frontend)** + **Railway/Fly/Render (backend/db)**.

## 3) Core modules

### A) Authentication & users
- Email/password + OAuth (Google/Apple).
- Role system: `student`, `instructor`, `admin`.
- User profile, billing history, and purchased content.

### B) Courses
- Course listing with categories, tags, pricing, and difficulty.
- Course details with lessons, attachments, and drip scheduling.
- Progress tracking per lesson and course completion.

### C) Bundles
- Bundle = collection of courses sold at discounted price.
- Support upsell/cross-sell on checkout.

### D) Commerce
- Cart + checkout.
- Individual course purchase and bundle purchase.
- Order history + invoices.

### E) Student dashboard
- “My courses” page.
- Continue-watching/resume lesson behavior.
- Certificates (phase 2).

### F) Blog/CMS
- Rich-text editor for blog posts.
- Categories, SEO metadata, slug routing.
- Draft/publish workflow.

### G) Drag-and-drop website builder
- Page model: sections/blocks (`hero`, `features`, `pricing`, `faq`, `cta`, etc.).
- Builder canvas with drag, drop, reorder, and style controls.
- Published pages available at custom slugs.
- Template system for reusable layouts.

## 4) High-level database model
- `users`
- `roles`
- `courses`
- `lessons`
- `bundles`
- `bundle_courses`
- `orders`
- `order_items` (course or bundle)
- `enrollments`
- `lesson_progress`
- `blog_posts`
- `blog_categories`
- `site_pages`
- `site_page_blocks`

## 5) API surface (example)
- `POST /auth/register`
- `POST /auth/login`
- `GET /courses`
- `GET /courses/:slug`
- `POST /checkout/session`
- `GET /me/courses`
- `PATCH /me/lesson-progress`
- `GET /blog/posts`
- `POST /admin/blog/posts`
- `GET /pages/:slug`
- `POST /admin/pages`
- `PATCH /admin/pages/:id/blocks`

## 6) Suggested implementation phases

### Phase 1 (MVP)
1. Auth + roles.
2. Courses + lesson player.
3. Stripe checkout for individual courses.
4. Student dashboard (“My courses”).
5. Basic blog (list/detail/admin create).

### Phase 2
1. Bundles + discounts/coupons.
2. Enhanced analytics (conversion, retention).
3. Certificates + reviews.

### Phase 3
1. Drag-and-drop builder.
2. Theme system + reusable templates.
3. Static optimization/edge caching for published pages.

### Phase 4 (Mobile)
1. Launch Expo app with shared API/auth.
2. Course consumption and progress sync.
3. Push notifications for lesson reminders.

## 7) Non-functional requirements
- Secure media delivery (signed URLs).
- RBAC checks on all protected APIs.
- SEO for marketing/blog pages.
- Performance targets: <2.5s LCP on core pages.
- Audit log for admin actions.

## 8) Immediate next steps
1. Create monorepo layout (`apps/web`, `apps/api`, `packages/shared`).
2. Set up PostgreSQL + Prisma schema with the entities above.
3. Implement auth and seed roles.
4. Add Stripe checkout for single-course purchase flow.
5. Build student dashboard and enrollment logic.
6. Add blog CRUD.
7. Start v1 builder with block schema + render engine.

---
If you want, the next step can be generating the actual project scaffold (Next.js + API + Prisma) in this repo.
