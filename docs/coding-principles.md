# Coding principles

## Facts
- Understanding correct code logic and generating logic from intent are not same. They are different skills and different muscles. It is okay to copy reusable logic if I understand how it works and what intent it solves. I should always know why I am using a snippet, even if I don’t write the logic from scratch.
- I am trying to jump from no reference → straight to final correct code. That’s too big a leap. Real developers don’t do that.
- Before writing code, I must write logic in words. Example for my filter: ❌ Bad approach “Let me remember filter syntax…”, ✅ Correct approach “Okay… I need all products, If category is ‘All’ don’t filter, Otherwise, match category, Then check if title contains keyword”. Only after that I write code.
- Here’s the rule I should follow from now on 1️⃣ First project: ✔ Copy, ✔ Modify, ✔ Understand. 2️⃣ Second project: ✔ Copy, ✔ Delete parts, ✔ Rebuild with changes. 3️⃣ Third project: ✔ Write from scratch, ✔ Refer back if stuck.
- If I force myself to “never copy”: I will freeze, progress will slow, confidence will drop. If I copy + consciously rebuild: patterns will internalize, my brain will start generating on its own, one day I will write this logic without thinking.
- I should Copy patterns. Generate intent. Translate intent into code.
- Iteration builds intuition. I can copy other people’s code, understand how it works, tweak it, and make it mine through repeated iteration. Intuition enables creation.
- The most important skill in programming is thinking, not syntax. Ideas, logic, and problem-solving come first. Code is just the language used to express those thoughts. AI is my syntax typist, not my brain. I decide what to build and how it should work. AI helps me write faster, cleaner syntax and navigate documentation efficiently. Documentation is unavoidable — and that’s okay. Modern developers don’t memorize everything. They know how to find answers. AI helps me search, summarize, and understand documentation faster in the AI age. Tutorial hell is dangerous. Tutorials reflect the teacher’s thinking, not mine. Following them blindly turns me into someone else’s code typist. If I rely on tutorials too much, I freeze at a blank page. That’s the real warning sign: when the guide is gone, my thinking disappears too. The right way to use tutorials: Watch once to understand the idea, Close it, Rebuild from memory, Make mistakes, Think independently. Practice > watching. Thinking > copying. Repetition with my own brain active builds real skill.
- “Out of the box” means something works immediately by default, without any extra setup, configuration, or libraries. Example 1: JavaScript — fetch() is promise-based out of the box; no installation required; no manual Promise wrapping needed. Example 2: React — useState works out of the box; no configuration needed; just import and use. Example 3: Next.js — Routing works out of the box; no router setup required; folder structure automatically maps to routes.
- Let errors crash loudly during development, but handle them gracefully in production to protect user trust.
- Anti-virus can block programming relative package, library and activity.
- Syntax is like muscle memory. You don’t need to feel guilty if you can’t remember it. Muscle memory is built through repeated coding and constant reference. It’s similar to driving a car or playing an RTS game: once you’ve done it enough times, you no longer think about every action. You simply act. Programming works the same way. You don’t need to memorize syntax; you let muscle memory handle it and focus on understanding what the syntax does. If you forget something, you can always reference your notes or use AI.
- Muscle memory emerges unconsciously through repeated, practice.
- Model (M). This is your data & business layer. Usually: services/, types/, stores/ (zustand), validation logic. This layer: Talks to backend, Knows business rules, Doesn’t care about UI.
- View (V). This is your UI like ```CustomerTable.tsx``` ```CustomerForm.tsx``` ```Modal.tsx```. It: Renders data, Calls functions, Doesn’t know how API works internally. It just says: ```const { customers } = useCustomerList()```.
- ViewModel (VM). This is the bridge. The brain between View and Model. In React world? It’s your custom hooks. Example: ```useCustomerList.ts``` ```useCustomerCreate.ts```. Inside that hook: Call service, Handle loading, Handle error, Transform data, Connect zustand, Then the View just consumes it. That hook = ViewModel.
- Separation of concerns is important.
- There is engineering guided vibe coding.
- Vibe coding maybe standard in future.
- Schema → Type, Hook → Logic, Component → UI
- Good file architecture is very important. Thanks to separation of concerns, each file has a clear responsibility, making it easier and faster to locate, understand, and maintain code.
- The ```services``` folder is responsible for API communication and external data handling, not UI logic.
- The ```types``` folder is responsible for storing shared TypeScript types and interfaces used across the application, including inferred schema types and payload definitions.
- The ```hooks``` folder is responsible for encapsulating reusable logic, including state management, side effects, and business logic. It may use schemas and types, but its main purpose is logic, not type storage.
- The ```components``` folder is responsible for rendering UI and receiving data through props. It focuses on presentation, not business logic.
- BFF (Backend for Frontend) is a backend layer designed specifically for one frontend, focus more on backend, understand UI needs deeply, understand backend services deeply, think across layers. Their mindset is very similar to full-stack thinking but they are still writing backend code.
- List hook (useCategoryList) fetches and manages multiple items. Detail hook (useCategoryDetail) fetches and manages one single item.
- When learning, isolate one concept (like useSearchParams) and focus only on understanding what it’s doing instead of thinking about everything at once. Zoom in and isolate that one thing like useSearchParams to understand what it is trying to do, and ignore other parts and syntax. After understanding what it is trying to do, zoom out and reconnect it back to the system. Don’t try to think about everything at once — it will overload your brain and cause confusion and frustration. Break problems into pieces, understand each piece, then reconnect the pieces.
- Backend defines the API contract, but frontend can rename fields after fetching the data.
- Data passing is like a pipeline. The real values come from the backend. TypeScript is just type checking. It doesn’t create real values and it disappears at runtime. The real data is created in the backend and carried through services and hooks until it reaches the component. Frontend only receives and renders the data. Now everything makes sense because I understand that TypeScript only checks structure, but backend is the one that provides the actual data.
- Engineering Mindset Rule is do not add abstraction / tools / structure unless the situation truly requires it. If something is unnecessary, if it adds confusion, if it doesn’t solve a real problem then remove it.
- From now on I view render and re-render from the user perspective and runtime perspective. Rendering does not happen because I coded the component. It happens at runtime when user interaction, state changes, routing, data fetching or browser refresh causes React to execute the component again.
- Whenever something confuses you, ask “From whose perspective am I seeing this?” Browser perspective, React perspective, User perspective, State perspective, Developer perspective. Frontend problems become solvable when you switch viewpoints.
- Sometimes the problem is not a frontend bug. If the backend server / API is down, slow, or not implemented yet, the frontend may show: No data rendering, Loading forever, Fetch / network errors, Filters or actions not working. Before debugging frontend logic deeply, always check API status, response, and backend readiness (Network tab / console / backend team confirmation).
- Learning Mindset Local Focus Principle - Don’t restart from full basics when confused. Isolate one unclear part of the system. Understand that small piece deeply. Then zoom out and reconnect to the whole flow Formula: Big Problem → Find Small Confusion → Fix → Reintegrate → Continue Building. Senior devs don’t know everything. They know where to zoom in.
- Break problems into small steps, understand the logic, and build it step by step—syntax will follow.
- We are valued for our ability to think and solve problems, not for memorizing syntax.
- Write down the problem first in simple human language (// Problem). Then break it into small steps (// Steps) and translate those steps into code. If I forget syntax, I can look it up. Syntax fluency will come with repetition like muscle memory. It’s okay to forget syntax—I need to focus more on understanding the logic.
- Documenting code means writing clear explanations about why the code exists, how it works, and the important decisions behind it by using comments or writing notes elsewhere, so future developers including yourself can understand and maintain it more easily.
- You have to understand and remember JavaScript because it is the foundation of modern web development.
- Frameworks change over time, but JavaScript fundamentals remain important.
- Learn patterns, not just syntax.
- Build projects to reinforce concepts.
- Read documentation instead of relying only on tutorials.
- Clean, readable code is better than clever code.
- JavaScript requires regular practice because it involves programming logic and problem-solving.
- Strong coding fundamentals are essential for building production-quality software.
- Understand the current line before tracing the data flow. Reading Order: Function, object, or value? → Defining or calling? → Arguments or properties? → What does this line do? → Mentally substitute variables with their current values (when possible) → Only then trace where the data comes from or where it is used. Reminder: Don't try to understand the entire application at once. First understand the local syntax, then investigate the broader data flow.
- Before writing code, describe the solution in plain English first → Explain what you're trying to do step by step without thinking about syntax → Once the logic is clear, decide what data structure you're working with (array or object), what function to use, and what methods or operators you need (e.g., `map()`, `filter()`, `find()`, spread `...`) → Logic comes first; syntax comes second → Think, "What do I want the program to do?" before asking, "How do I write it?" → Once you recognize the implementation pattern (recipe), writing the code becomes much faster.
- At the component level, the code is mostly written to match the current state so the function can run and do something.
- At the state management level (e.g. Zustand), the code is mostly written to update or return a new state.
- When an image isn't loading, compare it with another working image feature. If other MinIO/S3 images are working, first compare the image URLs and storage paths. Use the same working endpoint/path when appropriate, because the backend team may change image storage locations without the frontend team knowing.
- When a link or website is broken, check the Network tab in DevTools first → 2. Test the same link in another browser → 3. If one browser works and another doesn't, investigate cache, DNS, cookies, extensions, and browser-specific settings → 4. Don't assume the deployment is broken just because the website doesn't work in one browser → 5. Follow the evidence and test hypotheses until you find the actual cause.
- It is better to use lightweight tools like Vite for prototypes and hackathons rather than production-grade frameworks like Next.js.
- Choose the right tools for the situation instead of overengineering with unnecessarily complex technologies.
- Customers care more about the software's value, functionality, reliability, and user experience than how the code is written. In the AI era, delivering working, trustworthy software matters even more.
- Your software should offer unique value or capabilities that distinguish it from competitors and give customers a reason to choose it.
- Build software that customers rely on because it becomes an essential part of their daily operations and workflow.
- Reduce the amount of data users need to enter manually. Automate data collection and processing wherever possible to improve the user experience.
- Continuously research and observe your daily users and customers to understand their needs, behaviors, pain points, and expectations.
- Software should handle background operations seamlessly without interrupting users, allowing them to focus on their tasks while the system processes everything and delivers the expected results.
- Customer trust matters more than code complexity. Build software that is reliable, secure, transparent, and consistently delivers on its promises.
- Customers don't read or evaluate your source code. They judge your software by its functionality, reliability, user experience, and the value it delivers.
- The UI is often the customer's first impression of your software. Make it intuitive, visually appealing, and easy to use.
- Don't simply copy another company's visual identity. Develop a unique brand image that reflects your software's identity and values.
- Software should handle repetitive manual tasks automatically while communicating clearly with users. Reduce their workload, provide meaningful feedback, and build trust through a seamless experience that makes customers love using your software.
- Software development will become cheaper and more accessible as AI automates more of the development process, increasing competition and making unique value, customer trust, and user experience more important.
- Traditional jobs will continue to need software developers because businesses still require people to understand problems, make technical decisions, maintain systems, and take responsibility for software.
- Software developers should research the businesses they work with to understand their operations, workflows, challenges, and needs so they can build software that solves real business problems.
- Don't blindly follow social media opinions claiming AI will take over software development. Evaluate people based on their practical experience, actual work, and ability to deliver results rather than empty claims.
- The best software minimizes human intervention by automating repetitive tasks, handling complex workflows, and requiring human input only when necessary.
- Self-hosting can cost more than managed services because you are responsible for infrastructure, maintenance, monitoring, security, backups, and operational overhead.
- Software developers should strengthen their product thinking skills as AI increasingly automates coding tasks. Understanding customer needs, business problems, product value, and user experience becomes increasingly important.
- Every company has its own coding standards, naming conventions, documentation practices, and preferred ways of writing and organizing code.
- Unlike frontend, where filtering can be easily implemented through UI components, backend requires writing the actual filtering logic and database queries.
- Sometimes design and code requirements conflict, so designers and developers need to work together to find a suitable solution.
- Clearly communicate your work through meaningful Git commit messages, GitHub issues, and detailed work descriptions. Documenting your contributions makes your work visible, helps others understand your impact, and supports career growth and promotion.
- Backend: Focuses on business logic, data processing, validation, and managing data.
- Frontend: Focuses on presenting data, handling user interactions, and providing a good user experience.

## Syntax
**Next.js folder structure**
```css 
src/
├─ app/                              # ROUTES (where)
│  ├─ layout.tsx                     # Root layout (html, body, providers)
│  ├─ page.tsx                       # /  → uses features/home
│  ├─ loading.tsx
│  ├─ error.tsx
│  │
│  ├─ dashboard/     
│  │  ├─ layout.tsx                  # Dashboard shell (sidebar, header)
│  │  ├─ page.tsx                    # /dashboard
│  │  │
│  │  ├─ profile/
│  │  │  └─ page.tsx                 # /dashboard/profile
│  │  │
│  │  ├─ appearance/                 # /dashboard/appearance
│  │  │  └─ page.tsx         
│  │  │
│  │  └─ customer/
│  │     └─ page.tsx                
│  │
│  └─ auth/
│     ├─ login/page.tsx
│     └─ register/page.tsx
│
├─ modules/ or features/             # DOMAIN LOGIC (how)
│  ├─ home/                          # HOME FEATURE
│  │  ├─ components/
│  │  │  ├─ HomePage.tsx             # Main home UI
│  │  │  ├─ HeroSection.tsx
│  │  │  └─ FeatureList.tsx
│  │  └─ hooks/
│  │     └─ useHome.ts
│  │
│  ├─ customer/ or customers/
│  │  ├─ components/                  
│  │  │     ├─ create/
│  │  │     │  └─ CustomerCreateForm.tsx
│  │  │     ├─ delete/
│  │  │     │  └─ CustomerDeleteBtn.tsx
│  │  │     ├─ detail/            
│  │  │     │  ├─ CustomerDetailCard.tsx
│  │  │     │  └─ CustomerDetailCardLoader.tsx     # Skeleton Loader 
│  │  │     ├─ edit/  
│  │  │     │  └─ CustomerEditForm.tsx
│  │  │     └─ list/  
│  │  │        └─ CustomerListSection.tsx
│  │  │        └─ CustomerTable.tsx
│  │  └─ hooks/
│  │     └─ useCustomer.ts
│  │
│  ├─ dashboard/
│  │  ├─ components/
│  │  │  ├─ AppSidebar.tsx
│  │  │  └─ DashboardHeader.tsx
│  │  └─ hooks/
│  │     └─ useSidebar.ts
│  │
│  ├─ profile/
│  │  ├─ components/
│  │  │  ├─ ProfileForm.tsx
│  │  │  ├─ DeleteUser.tsx
│  │  │  └─ PageHeader.tsx
│  │  └─ hooks/
│  │     └─ useProfile.ts
│  │
│  ├─ appearance/
│  │  ├─ components/
│  │  │  └─ ThemeSelector.tsx
│  │  └─ hooks/
│  │     └─ useTheme.ts
│  │
│  └─ auth/
│     ├─ components/
│     │  ├─ LoginForm.tsx
│     │  └─ RegisterForm.tsx
│     └─ hooks/
│        └─ useAuth.ts
│
├─ components/
│  ├─ ui/                            # DESIGN SYSTEM (shadcn)
│  │  ├─ button.tsx
│  │  ├─ input.tsx
│  │  ├─ label.tsx
│  │  ├─ dropdown-menu.tsx
│  │  ├─ scroll-area.tsx
│  │  └─ sidebar.tsx
│  │
│  └─ TablePagination.tsx            # Custom Centralized Component     
│
├─ styles/                           # GLOBAL STYLES
│  ├─ globals.css
│  └─ themes.css
│
├─ lib/                              # CORE UTILITIES
│  ├─ api.ts                         # fetch/axios wrapper
│  ├─ utils.ts                       # cn(), helpers
│  ├─ constants.ts
│  └─ env.ts
│
├─ stores/                           # GLOBAL STATE (cross-feature)
│  ├─ user.store.ts
│  └─ settings.store.ts
│
├─ services/                         # GLOBAL SERVICES
│  ├─ authService.ts
│  └─ uploadService.ts
│
├─ hooks/                            # SHARED HOOKS
│  └─ useDebounce.ts
│
└─ types/                            # GLOBAL TYPES
   └─ index.ts
```
- app/ → routing & layouts only (no business logic), features/ → domain-based UI + logic (self-contained), components/ui → shadcn primitives (design system), styles/ → global CSS & themes, stores/ → app-wide state, services/ → cross-feature APIs, lib/ → utilities & helpers.
- If stores, services, types, or hooks are reused across features or modules, they live outside; if they belong to a single feature, they live inside that feature.
- create/detail/edit/index are CRUD and are features.
- If components don’t talk to an API, no need to use create/detail/edit/index structure. Just put normal components under feature/components.
- Use Noun + Verb + UI type naming (e.g., CustomerCreateForm.tsx) for feature-specific components.
- services files (e.g, authService.ts) are written in camelCase.
- The services folder handles API communication, such as fetching, creating, updating, and deleting data from the backend.
- types files (e.g, UserTypes.ts) are written in PascalCase since they define interfaces or types.
- hooks files (e.g, useCustomerCreate.ts) need to use ```use``` since they define custom React hooks. stores files also use ```use``` too since they are implemented as hook-based stores (e.g., with Zustand).
- Use plural nouns for route paths (e.g., /customers) to represent resource collections and keep routing consistent.
- MV = Model + View (data layer and UI layer), while VM = ViewModel, which acts as the logic layer connecting data to the UI (often implemented as hooks in React).
- Business and reusable UI logic can be separated into custom hooks, while components focus on rendering and presenting the UI.


**Vite SPA folder structure**
```css 
src/
├── components/                            # DESIGN SYSTEM (shadcn)
│   ├── ui/                                 # shadcn/ui components
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── label.tsx
│   │   ├── dropdown-menu.tsx
│   │   ├── scroll-area.tsx
│   │   └── sidebar.tsx
│   │
│   └── TablePagination.tsx                # Custom Centralized Component
│
├── features/                               # Domain-specific logic
│   ├── home/
│   │   ├── components/
│   │   │   ├── HomePage.tsx                # Main home UI
│   │   │   ├── HeroSection.tsx
│   │   │   └── FeatureList.tsx
│   │   │
│   │   └── hooks/
│   │       └── useHome.ts
│   │
│   └── customer/ or customers/                # Customer CRUD (Optional: Use only when frontend CRUD is required)
│       ├── components/                         
│       │   ├── create/
│       │   │   └── CustomerCreateForm.tsx
│       │   │
│       │   ├── delete/
│       │   │   └── CustomerDeleteBtn.tsx
│       │   │
│       │   ├── detail/
│       │   │   ├── CustomerDetailCard.tsx
│       │   │   └── CustomerDetailCardLoader.tsx  # Skeleton Loader
│       │   │
│       │   ├── edit/
│       │   │   └── CustomerEditForm.tsx
│       │   │
│       │   └── list/
│       │       ├── CustomerListSection.tsx
│       │       └── CustomerTable.tsx
│       │
│       └── hooks/
│           └── useCustomer.ts
│
├── styles/
│   └── globals.css
│
├── lib/                                    # Shared utilities
│   ├── utils.ts                            # cn(), helpers
│   ├── api.ts                              # When API is needed               
│   ├── constants.ts
│   └── env.ts
│
├── stores/                                 # Global Zustand stores
│   └── example.store.ts
│
├── services/                         # GLOBAL SERVICES (Use only when API integration is required)
│   ├── authService.ts
│   └── uploadService.ts
│
├── hooks/                                  # SHARED HOOKS
│   └── useDebounce.ts
│
├── types/                                  # GLOBAL TYPES
│   └── index.ts
│
├── App.tsx                                 # Root component
└── main.tsx                                # Entry point
```
- This is a lightweight Vite starter kit designed for rapid prototyping, experimentation, and hackathons.
- Services: Only introduce the services/ folder when external API or backend integration is required.
- CRUD Features: Customer, product, or other CRUD feature structures are optional. Add them only when the application requires data management through a backend.


**Problem Solving template**
```md
// Problem
Describe the goal in simple human language

// Steps
Break it into small logical actions

// Code
Translate each step into syntax
```
- Solve the problem using human language first
- break it down step by step
- turn those steps into code
- If I forget syntax, I look it up
- Focus on understanding the logic, not memorizing syntax