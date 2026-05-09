I'm in read-only mode and cannot modify files. Here's the complete README.md content you should add to your project:

---

# Lumina - Blog Platform

A modern blog platform built with Next.js 16, Supabase, and shadcn/ui components.

## Project Overview

This is a full-stack blog application where authenticated users can create and publish posts with images. The app features:
- Server-side rendering with Next.js 16
- Supabase authentication and database
- Responsive card-based post grid
- Protected routes with middleware

## Directory Structure

```
lumina/
├── app/
│   ├── layout.tsx          # Root layout with font configuration
│   ├── page.tsx            # Home page - displays published posts
│   ├── login/
│   │   └── page.tsx        # Login page for authentication
│   └── new-post/
│       └── page.tsx        # Post creation form
├── components/
│   ├── ui/
│   │   ├── button.tsx      # shadcn UI button component
│   │   └── card.tsx        # shadcn UI card component
│   └── ImageUpload.tsx     # Image upload component
├── lib/
│   ├── supabase.ts         # Supabase client (client-side only)
│   └── actions.ts          # Server actions for post creation
├── types/
│   └── blog.ts             # TypeScript types for Post
├── middleware.ts           # Auth middleware for route protection
└── next.config.ts          # Next.js configuration
```

## Login Flow for Adding New Posts

1. **Access the login page** at `/login`
2. **Enter your credentials** (email and password registered in Supabase)
3. **Click "Sign In"** - you'll be redirected to the home page
4. **Click "Create New Post"** in the header
5. **Fill in post details:**
   - Title: Your post title
   - Slug: Auto-generated from title (editable)
   - Cover Image: Upload via the image component
   - Content: Your post content
6. **Click "Publish"** to save to Supabase

## What Was Fixed

### The Problem
Navigation wasn't working after successful login. The user would authenticate but stay on the `/login` page instead of being redirected to `/new-post`.

### Root Cause
The Supabase client wasn't properly sharing authentication cookies between the client and server layers:
- The login page was using basic `createClient` which uses localStorage
- The middleware was using `createServerClient` which expects cookies
- This mismatch meant the middleware couldn't see the authenticated session

### The Solution
1. **Login page** now uses `createBrowserClient` from `@supabase/ssr`
   - This sets cookies in a format the middleware can read
2. **Server actions** use `createServerClient` with `cookies()` from `next/headers`
   - This reads the same cookies the browser client sets
3. **Middleware** uses `createServerClient` for consistent cookie handling

## Files to Check for Similar Issues

When debugging authentication problems, check these files:

| File | Purpose | Common Issues |
|------|---------|---------------|
| `lib/supabase.ts` | Client-side Supabase client | Don't use `next/headers` here - can't be imported by client code |
| `lib/actions.ts` | Server actions | Must use `createServerClient` with `cookies()` from `next/headers` |
| `middleware.ts` | Route protection | Must use `createServerClient` to read cookies properly |
| `app/login/page.tsx` | Login page | Must use `createBrowserClient` from `@supabase/ssr` |

## Future Enhancements

### 1. User Registration Flow
- Add `/register` page with email/password signup
- Email verification flow
- Password reset functionality via email

### 2. Rich Text Editor
- Integrate `react-quill` or `tiptap` for formatted content
- Drag-and-drop image embedding
- Markdown support option

### 3. Post Management Dashboard
- List all posts with edit/delete options
- Post scheduling (publish at future date)
- Draft saving functionality

### 4. Categories & Tags
- Tag posts with categories
- Filter posts by tag
- Tag cloud component

### 5. SEO Improvements
- Dynamic meta tags per post
- Open Graph image generation
- Sitemap generation

### 6. Performance Optimizations
- Implement ISR (Incremental Static Regeneration) for posts
- Add loading skeletons
- Optimize image sizes with Supabase transformations

### 7. Notifications
- Real-time notifications for new comments
- Browser notifications for post interactions

### 8. Analytics
- Track post views
- Popular posts section
- Basic engagement metrics

## Running the Project

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm run start
```

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth
- **UI**: Tailwind CSS + shadcn/ui
- **Language**: TypeScript
- **Image Uploads**: Supabase Storage# lumina
