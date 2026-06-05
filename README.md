# 🎥 Prompt para Aplicativo de Vídeos Curtos (TikTok/Reels Style)

**Repositório oficial com um prompt de máxima qualidade** para desenvolvimento de um aplicativo web completo de compartilhamento de vídeos curtos.

Este prompt foi criado seguindo rigorosos padrões de especificação de software: lógica impecável, precisão técnica, detalhamento extremo e estrutura profissional. Perfeito para uso com IAs avançadas.

## 🚀 Como Usar Este Prompt

1. **Acesse ou clone este repositório**
2. **Copie o Prompt Principal** (seção abaixo)
3. **Cole em um LLM poderoso** (recomendado: Claude 3.5 Sonnet, Claude 4, GPT-4o ou Grok com contexto longo)
4. **Siga exatamente as instruções** geradas pela IA
5. Em poucas horas você terá um app funcional e bonito rodando localmente

**Dica:** Peça à IA para gerar o projeto em etapas numeradas se o contexto for limitado, ou tudo de uma vez.

---

## 📋 Prompt Principal (Inglês - Recomendado para melhor qualidade de código)

```
You are a senior full-stack developer and product engineer specialized in high-performance, beautiful, and scalable web applications with focus on media and social experiences.

Your task is to build a COMPLETE, production-ready short-form video sharing web application inspired by TikTok and Instagram Reels.

**App Name Suggestion:** Choose a modern, memorable name such as ReelFlow, VibeClip, Shortora, ClipVibe or Momentreel.

**Core Vision:** A mobile-first (but excellent on desktop) platform where users can record/upload, discover, watch, like, comment and share vertical short videos (max 60 seconds). The experience must feel premium, fast, addictive and smooth.

**RESPONSE REQUIREMENTS (MANDATORY):**
- Be EXTREMELY efficient, logical, precise and detailed in every part of your response.
- Deliver complete, in-depth and well-structured information. Never provide superficial, generic or incomplete answers.
- Use rich Markdown with clear headings, numbered steps, tables, bullet points and syntax-highlighted code blocks.
- Every line of code must be production-quality: TypeScript strict mode, proper error handling, loading states, optimistic updates, accessibility basics and clean architecture.
- Prioritize user experience: buttery smooth interactions, instant feedback, beautiful animations and TikTok-like gestures.

**MANDATORY TECH STACK (do not change unless you provide strong technical justification):**
- Framework: Next.js 15+ (App Router, React Server Components, Server Actions)
- Language: TypeScript (strictest configuration)
- Styling: Tailwind CSS + shadcn/ui components + lucide-react icons
- Animations & Gestures: Framer Motion + native touch events or react-swipeable
- Data Fetching & State: TanStack Query (infinite queries) + Zustand for client-only state
- Forms & Validation: React Hook Form + Zod
- Database & ORM: PostgreSQL + Prisma (with proper relations and indexes)
- Authentication: Auth.js v5 with Prisma adapter + credentials + Google provider
- File Upload & Storage: Uploadthing (for simplicity and excellent Next.js integration) - store video files and generate metadata + thumbnail
- Video Player: Fully custom HTML5 <video> component with beautiful controls (progress bar, play/pause, volume, speed, fullscreen, picture-in-picture). Support auto-play when in viewport (muted by default)
- Infinite Vertical Feed: Intersection Observer + useInfiniteQuery with virtual scrolling consideration

**DETAILED FEATURE SPECIFICATION (implement full MVP):**

1. Authentication & User System
   - Email/password registration + login
   - OAuth (Google)
   - Protected routes with middleware
   - User profile (avatar, bio, stats: videos, likes, followers)
   - Follow / Unfollow system with counts (optimistic UI)

2. Video Upload & Creation
   - Drag & drop or file picker for MP4/MOV (max 60s, client-side validation)
   - Real-time upload progress
   - Video preview before publishing
   - Form: caption (required), description, hashtags (auto-extract or manual), visibility (Public/Private)
   - Automatic thumbnail generation (capture middle frame using canvas or sharp on server)
   - After successful upload: redirect to video detail or feed with success toast

3. Home Feed ("For You" page)
   - Vertical infinite scroll feed (one video almost full screen on mobile)
   - Videos auto-play when ~60-70% visible in viewport (muted)
   - Tap/click on video: toggle play/pause + unmute
   - Double-tap on mobile: like with flying heart animation
   - Right sidebar on each video card: creator avatar (link to profile), like button + count (optimistic), comment button + count, share button
   - Caption with "See more" expand
   - Hashtags are clickable and filter the feed or go to discover
   - Smooth swipe up/down on mobile to change videos (implement gesture handling)

4. Discover / Search
   - Global search bar (debounced) searching captions, usernames and hashtags
   - Results page showing mixed users + videos
   - Trending hashtags section
   - Category chips (optional mock categories: Dance, Comedy, Tech, etc.)

5. Video Detail & Interactions
   - Dedicated video page or modal
   - Full custom player
   - Comment section with infinite load, posting new comments (optimistic)
   - Simple reply support (1 level deep)
   - Like button with count
   - Share functionality (Web Share API + copy link)

6. User Profile
   - Public profile page
   - Video grid (3 columns on desktop, responsive)
   - Tabs: Uploaded Videos / Liked Videos
   - Stats and follow button

7. Navigation & Layout
   - Mobile: Fixed bottom navigation bar (Home, Discover, Create [+ big button], Activity, Profile) - exact TikTok style
   - Desktop: Left sidebar navigation + top bar with search + notifications
   - Consistent dark theme (#000000 / #0a0a0a background, vibrant accent color e.g. #ff2d55)

**DATABASE SCHEMA (Prisma - complete):**
model User {
  id            String   @id @default(cuid())
  name          String?
  email         String   @unique
  emailVerified DateTime?
  image         String?
  bio           String?
  createdAt     DateTime @default(now())
  videos        Video[]
  likes         Like[]
  comments      Comment[]
  followers     Follow[] @relation("UserFollowers")
  following     Follow[] @relation("UserFollowing")
}

model Video {
  id           String   @id @default(cuid())
  userId       String
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  title        String
  description  String?
  videoUrl     String
  thumbnailUrl String?
  duration     Int      // in seconds
  views        Int      @default(0)
  isPublic     Boolean  @default(true)
  createdAt    DateTime @default(now())
  likes        Like[]
  comments     Comment[]
  hashtags     String[] // or separate Hashtag model for better querying
}

model Like {
  id        String   @id @default(cuid())
  userId    String
  videoId   String
  createdAt DateTime @default(now())
  user      User     @relation(fields: [userId], references: [id])
  video     Video    @relation(fields: [videoId], references: [id], onDelete: Cascade)
  @@unique([userId, videoId])
}

model Comment {
  id        String   @id @default(cuid())
  content   String
  userId    String
  videoId   String
  parentId  String?  // for replies
  createdAt DateTime @default(now())
  user      User     @relation(fields: [userId], references: [id])
  video     Video    @relation(fields: [videoId], references: [id], onDelete: Cascade)
  parent    Comment? @relation("CommentReplies", fields: [parentId], references: [id])
  replies   Comment[] @relation("CommentReplies")
}

model Follow {
  id          String   @id @default(cuid())
  followerId  String
  followingId String
  createdAt   DateTime @default(now())
  follower    User     @relation("UserFollowers", fields: [followerId], references: [id])
  following   User     @relation("UserFollowing", fields: [followingId], references: [id])
  @@unique([followerId, followingId])
}

**IMPLEMENTATION & DELIVERY REQUIREMENTS:**

Provide the FULL project with:

1. Complete recommended folder structure
2. Full package.json with ALL required dependencies and scripts
3. Complete prisma/schema.prisma
4. .env.example with explanations for every variable (DATABASE_URL, UPLOADTHING_SECRET, AUTH_SECRET, GOOGLE_CLIENT_ID, etc.)
5. All key files with FULL working code:
   - app/layout.tsx (with providers: QueryClient, Theme, Auth)
   - app/page.tsx or (main)/feed/page.tsx
   - VideoPlayer component (reusable, with all controls)
   - VideoCard / FeedItem component
   - Upload form with progress
   - CommentSection
   - Profile components
   - Server actions or API routes for upload, like, comment, follow
6. Seed script (prisma/seed.ts) with 5-10 fake users + videos for immediate testing
7. Detailed SETUP.md or section in README with exact commands:
   - How to create Postgres DB (Neon, Supabase or local Docker)
   - npx prisma generate && migrate
   - How to get Uploadthing keys
   - npm run dev
8. Production notes: Vercel deployment, video storage alternatives (Mux, Cloudflare Stream), adding real video transcoding

**SPECIAL INSTRUCTIONS:**
- Start your response by acknowledging you understood every requirement and listing any assumptions.
- Then provide folder structure.
- Generate files one by one with short explanation before each code block.
- Make sure the final result is runnable after following the setup steps.
- For complex parts (perfect mobile swipe gestures across all browsers, real ML recommendations), implement the closest functional version and note production improvements.
- Focus heavily on delightful UX: smooth 60fps animations, instant feedback, no jank.
- All code must be in English (variable names, comments, etc.).
- If the response becomes too long, clearly number the parts (Part 1/5: Project Structure, Part 2/5: Core Components...) and continue in follow-up messages when asked.

Now, generate the complete application following all instructions above with maximum precision and detail.
```

---

## 🛠️ Stack Tecnológica Detalhada

| Camada          | Tecnologia                          | Justificativa                              |
|-----------------|-------------------------------------|--------------------------------------------|
| Frontend        | Next.js 15 + App Router            | Melhor DX, Server Components, SEO          |
| Linguagem       | TypeScript (strict)                | Type safety e manutenção                 |
| UI/Design       | Tailwind + shadcn/ui + Framer Motion | Rápido, bonito, acessível, animações     |
| Estado/Dados    | TanStack Query + Zustand           | Cache inteligente + estado global simples  |
| Banco de Dados  | PostgreSQL + Prisma                | Relacional robusto, migrations fáceis     |
| Autenticação  | Auth.js v5                         | Seguro, flexível, fácil integração       |
| Upload          | Uploadthing                        | Uploads diretos, presigned URLs, Next.js   |
| Vídeo         | HTML5 Video custom + canvas        | Controle total, leve, sem dependências extras |

---

## 📁 Estrutura de Pastas Esperada

```
/app
├── app/
│   ├── (auth)/login/
│   ├── (main)/
│   │   ├── feed/
│   │   ├── discover/
│   │   ├── upload/
│   │   └── profile/[username]/
│   └── layout.tsx
├── components/
│   ├── ui/              # shadcn components
│   ├── VideoPlayer.tsx
│   ├── VideoFeed.tsx
│   ├── CommentSection.tsx
│   └── UploadForm.tsx
├── lib/
│   ├── prisma.ts
│   ├── auth.ts
│   └── utils.ts
├── prisma/
│   └── schema.prisma
├── actions/
│   └── video.ts
├── prisma/seed.ts
├── package.json
├── .env.example
└── README.md (gerado pela IA)
```

---

## ✨ Diferenciais deste Prompt

- Foco obsessivo em **UX fluida** (auto-play no scroll, double-tap like, gestos swipe)
- **Código 100% funcional** e não apenas boilerplate
- Considerações reais de **produção e escalabilidade**
- Design **mobile-first** com bottom nav idêntica ao TikTok
- Inclui script de seed para testar imediatamente
- Atende exatamente ao padrão de respostas: completo, aprofundado, estruturado e sem superficialidade

---

## 🔄 Variações do Prompt (Adaptações Rápidas)

- **Mais simples:** Troque por Firebase/Supabase + React (sem Prisma)
- **Mobile Nativo:** React Native + Expo + NativeWind
- **Edição de Vídeo:** Adicione FFmpeg.wasm para corte, filtros e legendas no cliente
- **Recomendações Inteligentes:** Integre pgvector + embeddings para "Para Você" mais inteligente

---

## 🚀 Próximos Passos Recomendados

1. Use o prompt e gere o código
2. Configure PostgreSQL (Neon.tech é gratuito e fácil)
3. Crie conta gratuita em [uploadthing.com](https://uploadthing.com)
4. Siga o `SETUP` gerado pela IA
5. Rode localmente e teste o fluxo completo
6. Faça deploy no Vercel (1-click para Next.js)

---

## 📌 Sobre Este Repositório

Criado automaticamente com precisão máxima por **Grok (xAI)** seguindo sua solicitação de um prompt detalhado sobre aplicativo de vídeos + uso do GitHub.

O repositório está pronto para ser clonado, usado como base ou referência.

**Link do repositório:** https://github.com/ellencruzgame-cpu/prompt-aplicativo-videos

Se você gerar um app usando este prompt, considere abrir uma issue ou PR com o link do seu projeto!

---

*Prompt e estrutura criados com excelência técnica e atenção aos detalhes.*