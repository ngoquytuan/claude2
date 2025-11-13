# TÀI LIỆU THIẾT KẾ UI - DỰ ÁN MORPHIC

## TỔNG QUAN DỰ ÁN

**Tên dự án:** Morphic - AI-Powered Search Engine with Generative UI

**Mô tả:** Một công cụ tìm kiếm được hỗ trợ bởi AI với giao diện người dùng tự động tạo (Generative UI), hoàn toàn mã nguồn mở.

**Demo:** https://morphic.sh | Beta: https://beta.morphic.sh

**Repository:** https://github.com/miurla/morphic

---

## 1. TECH STACK & DEPENDENCIES

### 1.1 Core Framework
```json
{
  "framework": "Next.js 15+ (App Router)",
  "language": "TypeScript",
  "runtime": "React 19+ với Server Components",
  "deployment": "Vercel / Cloudflare Pages / Docker"
}
```

### 1.2 UI Component Libraries

#### Radix UI Components (Headless, Accessible)
```json
{
  "@radix-ui/react-alert-dialog": "^1.0.5",
  "@radix-ui/react-avatar": "^1.1.9",
  "@radix-ui/react-checkbox": "^1.0.4",
  "@radix-ui/react-collapsible": "^1.0.3",
  "@radix-ui/react-dialog": "^1.1.11",
  "@radix-ui/react-dropdown-menu": "^2.0.6",
  "@radix-ui/react-label": "^2.1.6",
  "@radix-ui/react-popover": "^1.1.5",
  "@radix-ui/react-select": "^2.1.2",
  "@radix-ui/react-separator": "^1.1.4",
  "@radix-ui/react-slider": "^1.1.2",
  "@radix-ui/react-slot": "^1.2.2",
  "@radix-ui/react-switch": "^1.0.3",
  "@radix-ui/react-toggle": "^1.1.1",
  "@radix-ui/react-tooltip": "^1.2.4"
}
```

**Lý do sử dụng:** Radix UI cung cấp các primitive components không có styling, đảm bảo accessibility (WCAG compliant) và cho phép custom styling hoàn toàn.

### 1.3 Styling Framework

```json
{
  "tailwindcss": "^3.4.1",
  "@tailwindcss/typography": "^0.5.12",
  "tailwind-merge": "^2.6.0",
  "tailwindcss-animate": "^1.0.7",
  "class-variance-authority": "^0.7.1",
  "clsx": "^2.1.0"
}
```

**Chiến lược styling:**
- **Tailwind CSS**: Utility-first CSS framework
- **shadcn/ui**: Re-usable component patterns built on Radix UI
- **CVA (Class Variance Authority)**: Quản lý component variants
- **tailwind-merge**: Merge Tailwind classes intelligently
- **clsx**: Conditional className utility

### 1.4 Icons & Visual Assets

```json
{
  "lucide-react": "^0.507.0",
  "react-icons": "^5.0.1"
}
```

**Icon system:** Lucide React - Beautiful & consistent SVG icons

### 1.5 Content Rendering

```json
{
  "react-markdown": "^8.0.7",
  "react-syntax-highlighter": "^15.5.0",
  "rehype-katex": "latest",
  "remark-gfm": "latest",
  "remark-math": "latest"
}
```

**Chức năng:**
- Render Markdown với GitHub Flavored Markdown
- Syntax highlighting cho code blocks
- LaTeX/KaTeX support cho công thức toán học

### 1.6 UI Utilities

```json
{
  "embla-carousel-react": "^8.0.0",
  "react-resizable-panels": "^3.0.0",
  "vaul": "^1.1.2",
  "next-themes": "^0.3.0",
  "sonner": "^1.4.41"
}
```

---

## 2. DESIGN SYSTEM

### 2.1 Color System (HSL Format)

#### Light Mode Colors
```css
--background: 0 0% 100%;           /* Pure white */
--foreground: 0 0% 3.9%;           /* Near black */

--primary: 0 0% 9%;                /* Dark gray */
--primary-foreground: 0 0% 98%;    /* Light gray */

--secondary: 0 0% 96.1%;           /* Light gray */
--secondary-foreground: 0 0% 9%;   /* Dark gray */

--destructive: 0 84.2% 60.2%;      /* Red for errors */
--destructive-foreground: 0 0% 98%;

--accent-blue: 210 100% 97%;       /* Light blue background */
--accent-blue-foreground: 210 100% 50%; /* Blue text */

--muted: 0 0% 96.1%;
--muted-foreground: 0 0% 45.1%;    /* Medium gray */

--border: 0 0% 89.8%;              /* Light border */
--input: 0 0% 89.8%;               /* Input border */
--ring: 0 0% 3.9%;                 /* Focus ring */

--card: 0 0% 96.1%;
--card-foreground: 0 0% 3.9%;

--popover: 0 0% 100%;
--popover-foreground: 0 0% 3.9%;
```

#### Dark Mode Colors
```css
--background: 0 0% 3.9%;           /* Near black */
--foreground: 0 0% 98%;            /* Near white */

--primary: 0 0% 98%;
--primary-foreground: 0 0% 9%;

--secondary: 0 0% 14.9%;
--secondary-foreground: 0 0% 98%;

--destructive: 0 62.8% 30.6%;      /* Darker red */
--destructive-foreground: 0 0% 98%;

--muted: 0 0% 14.9%;
--muted-foreground: 0 0% 63.9%;

--border: 0 0% 14.9%;
--input: 0 0% 14.9%;
--ring: 0 0% 83.1%;

--card: 0 0% 14.9%;
--card-foreground: 0 0% 98%;

--popover: 0 0% 3.9%;
--popover-foreground: 0 0% 98%;
```

#### Sidebar Colors (Light Mode)
```css
--sidebar-background: 0 0% 98%;
--sidebar-foreground: 240 5.3% 26.1%;
--sidebar-primary: 240 5.9% 10%;
--sidebar-primary-foreground: 0 0% 98%;
--sidebar-accent: 240 4.8% 95.9%;
--sidebar-accent-foreground: 240 5.9% 10%;
--sidebar-border: 220 13% 91%;
--sidebar-ring: 217.2 91.2% 59.8%;
```

#### Sidebar Colors (Dark Mode)
```css
--sidebar-background: 240 5.9% 10%;
--sidebar-foreground: 240 4.8% 95.9%;
--sidebar-primary: 224.3 76.3% 48%;
--sidebar-primary-foreground: 0 0% 100%;
--sidebar-accent: 240 3.7% 15.9%;
--sidebar-accent-foreground: 240 4.8% 95.9%;
--sidebar-border: 240 3.7% 15.9%;
--sidebar-ring: 217.2 91.2% 59.8%;
```

#### Chart Colors (5-color palette)
```css
/* Light Mode */
--chart-1: 12 76% 61%;
--chart-2: 173 58% 39%;
--chart-3: 197 37% 24%;
--chart-4: 43 74% 66%;
--chart-5: 27 87% 67%;

/* Dark Mode */
--chart-1: 220 70% 50%;
--chart-2: 160 60% 45%;
--chart-3: 30 80% 55%;
--chart-4: 280 65% 60%;
--chart-5: 340 75% 55%;
```

### 2.2 Typography

**Font Family:**
```typescript
import { Inter } from 'next/font/google'

const fontSans = Inter({
  subsets: ['latin'],
  variable: '--font-sans',
})

// CSS
font-family: var(--font-sans), ui-sans-serif, system-ui, sans-serif;
```

**Đặc điểm:**
- Google Font: **Inter** (Modern, clean, highly readable)
- Subsets: Latin
- Variable font support
- Fallback: System UI fonts

**Typography Scale** (sử dụng Tailwind defaults + @tailwindcss/typography):
```css
/* Headings */
.prose h1: 2.25rem (36px) - font-bold
.prose h2: 1.875rem (30px) - font-semibold
.prose h3: 1.5rem (24px) - font-semibold
.prose h4: 1.25rem (20px) - font-medium

/* Body */
.prose p: 1rem (16px) - font-normal
.prose-sm: 0.875rem (14px)
.prose-xs: 0.75rem (12px)

/* Code */
.prose code: monospace, font-medium
.prose pre: monospace, font-normal
```

### 2.3 Spacing & Layout

**Border Radius:**
```css
--radius: 0.5rem; /* 8px - default */

/* Computed variants */
--radius-lg: calc(var(--radius) + 2px);  /* 10px */
--radius-md: var(--radius);               /* 8px */
--radius-sm: calc(var(--radius) - 2px);  /* 6px */
```

**Container:**
```typescript
container: {
  center: true,
  padding: '2rem',  // 32px
  screens: {
    '2xl': '1400px',  // Max width
  },
}
```

**Spacing Scale** (Tailwind defaults):
- xs: 0.25rem (4px)
- sm: 0.5rem (8px)
- md: 1rem (16px)
- lg: 1.5rem (24px)
- xl: 2rem (32px)
- 2xl: 3rem (48px)

### 2.4 Animations

#### Accordion Animation
```css
@keyframes accordion-down {
  from { height: 0 }
  to { height: var(--radix-accordion-content-height) }
}
@keyframes accordion-up {
  from { height: var(--radix-accordion-content-height) }
  to { height: 0 }
}
/* Duration: 0.2s ease-out */
```

#### Collapsible Animation
```css
@keyframes collapsible-down {
  from { height: 0 }
  to { height: var(--radix-collapsible-content-height) }
}
@keyframes collapsible-up {
  from { height: var(--radix-collapsible-content-height) }
  to { height: 0 }
}
/* Duration: 0.1s ease-out */
```

#### Slide Animations
```css
@keyframes slide-in-from-right {
  from { transform: translateX(100%) }
  to { transform: translateX(0) }
}
@keyframes slide-out-to-right {
  from { transform: translateX(0) }
  to { transform: translateX(100%) }
}
/* Duration: 0.2s ease-in-out */
```

---

## 3. LAYOUT ARCHITECTURE

### 3.1 Root Layout Structure

```
┌─────────────────────────────────────────────┐
│ ThemeProvider (dark/light mode support)    │
│ ┌─────────────────────────────────────────┐ │
│ │ SidebarProvider                         │ │
│ │ ┌─────────────┬─────────────────────────┐││
│ │ │             │ Header (fixed top)      │││
│ │ │             ├─────────────────────────┤││
│ │ │ AppSidebar  │                         │││
│ │ │ (collapsible│ Main Content Area       │││
│ │ │  offcanvas) │ (ArtifactRoot wrapper)  │││
│ │ │             │                         │││
│ │ │             │                         │││
│ │ └─────────────┴─────────────────────────┘││
│ └─────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

**Layout Classes:**
```tsx
<body className="min-h-screen flex flex-col font-sans antialiased">
  <SidebarProvider defaultOpen={true}>
    <AppSidebar />
    <main className="flex-1 flex flex-col">
      <Header />
      <div className="flex-1">
        {children}
      </div>
    </main>
  </SidebarProvider>
</body>
```

### 3.2 Header Component

**Cấu trúc:**
```tsx
<header className="
  fixed top-0 right-0 z-50
  w-full md:w-[calc(100%-var(--sidebar-width))]
  transition-[width] duration-200 ease-linear
  border-b border-border
  bg-background/80 backdrop-blur-md md:backdrop-blur-none
">
  <div className="flex items-center justify-between px-4 py-3">
    <div>{/* Logo/Brand space */}</div>
    <div>
      {user ? <UserMenu user={user} /> : <GuestMenu />}
    </div>
  </div>
</header>
```

**Đặc điểm:**
- **Position:** Fixed top-right
- **Width:** Responsive based on sidebar state
  - Mobile: Full width
  - Desktop: `calc(100% - sidebar-width)`
- **Backdrop blur:** Mobile/tablet only
- **Border:** Bottom border with theme color
- **Height:** Auto (padding-based)
- **Z-index:** 50 (above content, below modals)

### 3.3 Sidebar Component (AppSidebar)

**Cấu trúc:**
```tsx
<Sidebar collapsible="offcanvas" className="border-r">
  <SidebarHeader>
    <SidebarMenu>
      <SidebarMenuItem>
        <SidebarMenuButton asChild>
          <Link href="/">
            {/* Morphic Logo */}
            <span>Morphic</span>
          </Link>
        </SidebarMenuButton>
      </SidebarMenuItem>
    </SidebarMenu>
    <SidebarTrigger />
  </SidebarHeader>

  <SidebarContent className="flex-1 overflow-y-auto">
    <SidebarGroup>
      <SidebarMenu>
        <SidebarMenuItem>
          <SidebarMenuButton asChild>
            <Link href="/">
              <Plus className="size-4" />
              <span>New Chat</span>
            </Link>
          </SidebarMenuButton>
        </SidebarMenuItem>
      </SidebarMenu>
    </SidebarGroup>

    <Suspense fallback={<ChatHistorySkeleton />}>
      <ChatHistory />
    </Suspense>
  </SidebarContent>

  <SidebarRail />
</Sidebar>
```

**Đặc điểm:**
- **Behavior:** Offcanvas (overlay on mobile)
- **Width:** CSS variable `--sidebar-width` (default ~280px)
- **Scroll:** Content area scrollable, header/footer fixed
- **Lazy loading:** Chat history với Suspense boundary

---

## 4. MAIN COMPONENTS

### 4.1 Chat Component (Trang chủ)

**Mục đích:** Component chính quản lý conversation UI với AI

**Key Features:**
1. **Message Organization:** ChatSection objects (user query + AI response)
2. **Streaming Support:** Real-time AI response streaming
3. **Scroll Behavior:** Auto-scroll to new messages
4. **Message Actions:** Edit, reload, regenerate
5. **State Management:** useChat hook từ @ai-sdk/react

**Props:**
```typescript
interface ChatProps {
  id: string;              // Session ID
  query?: string;          // Initial search query
  savedMessages?: Message[]; // Pre-loaded messages
  models: Model[];         // Available AI models
}
```

**Component Tree:**
```
Chat (client component)
├── ChatMessages
│   ├── ChatSection[]
│   │   ├── UserMessage
│   │   └── BotMessage
│   │       ├── MemoizedReactMarkdown
│   │       ├── CodeBlock
│   │       └── Citing (links)
│   └── ScrollToBottomButton
└── ChatPanel (input interface)
    ├── Input field
    ├── Submit button
    └── Model selector
```

**Streaming Configuration:**
```typescript
const { messages, isLoading, append, reload } = useChat({
  experimental_throttle: 100, // 100ms throttle
  onFinish: () => {
    // URL update, save history, etc.
  },
  onError: (error) => {
    toast.error('Error occurred')
  }
})
```

### 4.2 BotMessage Component

**Markdown Rendering:**
```tsx
<MemoizedReactMarkdown
  remarkPlugins={[remarkGfm, remarkMath]}
  rehypePlugins={[
    rehypeExternalLinks,
    rehypeKatex
  ]}
  components={{
    code: ({ inline, className, children }) => {
      // Custom code block rendering
      // Syntax highlighting
      // Copy button
    },
    a: ({ href, children }) => {
      return <Citing href={href}>{children}</Citing>
    }
  }}
  className="prose dark:prose-invert max-w-none"
>
  {content}
</MemoizedReactMarkdown>
```

**LaTeX Support:**
- Block equations: `\[...\]` → `$$...$$`
- Inline equations: `\(...\)` → `$...$`
- KaTeX rendering via rehype-katex

**Code Block Features:**
- Syntax highlighting (react-syntax-highlighter)
- Language detection
- Copy to clipboard button
- Line numbers
- Dark theme optimized

**Styling Classes:**
```css
.prose /* Tailwind Typography */
.prose-neutral /* Neutral color scheme */
.prose-invert /* Dark mode */
.max-w-none /* No max-width constraint */
```

### 4.3 ChatPanel (Search Input)

**UI Pattern:**
```tsx
<div className="relative">
  <Textarea
    placeholder="Ask a question..."
    className="pr-12" // Space for button
    value={input}
    onChange={handleInputChange}
    onKeyDown={(e) => {
      if (e.key === 'Enter' && !e.shiftKey) {
        e.preventDefault()
        handleSubmit()
      }
    }}
  />
  <Button
    type="submit"
    size="icon"
    className="absolute right-2 bottom-2"
    disabled={!input.trim() || isLoading}
  >
    {isLoading ? <Loader2 className="animate-spin" /> : <ArrowRight />}
  </Button>
</div>
```

**Features:**
- Auto-resize textarea
- Enter to submit, Shift+Enter for newline
- Loading indicator
- Model selector dropdown
- Character/token counter (optional)

---

## 5. UI COMPONENTS LIBRARY (shadcn/ui patterns)

### 5.1 Button Component

**Variants:**
```typescript
const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring disabled:opacity-50 disabled:pointer-events-none",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
        outline: "border border-input hover:bg-accent hover:text-accent-foreground",
        secondary: "bg-secondary text-secondary-foreground hover:bg-secondary/80",
        ghost: "hover:bg-accent hover:text-accent-foreground",
        link: "underline-offset-4 hover:underline text-primary",
      },
      size: {
        default: "h-10 py-2 px-4",
        sm: "h-9 px-3 rounded-md",
        lg: "h-11 px-8 rounded-md",
        icon: "h-10 w-10",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)
```

### 5.2 Input Component

```tsx
<Input
  type="text"
  placeholder="Enter text..."
  className="
    flex h-10 w-full rounded-md border border-input
    bg-background px-3 py-2 text-sm
    ring-offset-background
    file:border-0 file:bg-transparent file:text-sm file:font-medium
    placeholder:text-muted-foreground
    focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2
    disabled:cursor-not-allowed disabled:opacity-50
  "
/>
```

### 5.3 Dialog/Modal Component

**Anatomy:**
```
Dialog
├── DialogTrigger (button/element)
└── DialogContent
    ├── DialogHeader
    │   ├── DialogTitle
    │   └── DialogDescription
    ├── [Custom content]
    └── DialogFooter
        └── Actions (buttons)
```

**Styling:**
```css
DialogContent:
  - Fixed position (centered)
  - Max-width: 32rem (512px)
  - Backdrop: bg-black/50
  - Animation: fade-in + slide-in
  - Border radius: --radius-lg
  - Shadow: large drop shadow
```

### 5.4 Dropdown Menu

**Pattern:**
```tsx
<DropdownMenu>
  <DropdownMenuTrigger asChild>
    <Button variant="ghost" size="icon">
      <MoreVertical />
    </Button>
  </DropdownMenuTrigger>
  <DropdownMenuContent align="end">
    <DropdownMenuLabel>Actions</DropdownMenuLabel>
    <DropdownMenuSeparator />
    <DropdownMenuItem onClick={handleEdit}>
      <Pencil className="mr-2 h-4 w-4" />
      <span>Edit</span>
    </DropdownMenuItem>
    <DropdownMenuItem onClick={handleDelete} className="text-destructive">
      <Trash className="mr-2 h-4 w-4" />
      <span>Delete</span>
    </DropdownMenuItem>
  </DropdownMenuContent>
</DropdownMenu>
```

### 5.5 Tooltip Component

```tsx
<TooltipProvider>
  <Tooltip>
    <TooltipTrigger asChild>
      <Button variant="ghost" size="icon">
        <Info className="h-4 w-4" />
      </Button>
    </TooltipTrigger>
    <TooltipContent>
      <p>Helpful information</p>
    </TooltipContent>
  </Tooltip>
</TooltipProvider>
```

**Positioning:** Auto (Radix UI Popper)
**Animation:** Fade + slide from trigger
**Delay:** 200ms default

### 5.6 Select Component

```tsx
<Select value={value} onValueChange={setValue}>
  <SelectTrigger className="w-[180px]">
    <SelectValue placeholder="Select option" />
  </SelectTrigger>
  <SelectContent>
    <SelectGroup>
      <SelectLabel>Category</SelectLabel>
      <SelectItem value="option1">Option 1</SelectItem>
      <SelectItem value="option2">Option 2</SelectItem>
    </SelectGroup>
  </SelectContent>
</Select>
```

### 5.7 Avatar Component

```tsx
<Avatar>
  <AvatarImage src={user.avatar} alt={user.name} />
  <AvatarFallback>{user.initials}</AvatarFallback>
</Avatar>
```

**Sizing:**
```css
default: h-10 w-10 (40px)
sm: h-8 w-8 (32px)
lg: h-12 w-12 (48px)
```

### 5.8 Separator Component

```tsx
{/* Horizontal */}
<Separator className="my-4" />

{/* Vertical */}
<Separator orientation="vertical" className="mx-4" />
```

### 5.9 Switch Component

```tsx
<div className="flex items-center space-x-2">
  <Switch id="dark-mode" checked={isDark} onCheckedChange={setIsDark} />
  <Label htmlFor="dark-mode">Dark Mode</Label>
</div>
```

### 5.10 Collapsible Component

```tsx
<Collapsible open={isOpen} onOpenChange={setIsOpen}>
  <CollapsibleTrigger asChild>
    <Button variant="ghost">
      <ChevronDown className={cn(
        "h-4 w-4 transition-transform",
        isOpen && "rotate-180"
      )} />
      <span>Toggle Content</span>
    </Button>
  </CollapsibleTrigger>
  <CollapsibleContent className="space-y-2">
    {/* Hidden content */}
  </CollapsibleContent>
</Collapsible>
```

---

## 6. THEME SYSTEM

### 6.1 ThemeProvider Setup

```tsx
import { ThemeProvider } from 'next-themes'

<ThemeProvider
  attribute="class"              // Use class-based theming
  defaultTheme="system"          // Follow system preference
  enableSystem                   // Enable system detection
  disableTransitionOnChange      // Prevent flash
>
  {children}
</ThemeProvider>
```

### 6.2 Theme Toggle Component

```tsx
import { useTheme } from 'next-themes'

function ThemeToggle() {
  const { theme, setTheme } = useTheme()

  return (
    <Button
      variant="ghost"
      size="icon"
      onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')}
    >
      <Sun className="h-5 w-5 rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
      <Moon className="absolute h-5 w-5 rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
    </Button>
  )
}
```

### 6.3 CSS Variables Strategy

**Lợi ích:**
1. **Single source of truth:** Thay đổi theme chỉ cần update CSS variables
2. **Runtime switching:** Dark/light mode instant switching
3. **Type safety:** TypeScript autocomplete cho color tokens
4. **Scalability:** Dễ dàng add new themes

**Implementation:**
```css
/* globals.css */
:root {
  /* Light mode variables */
}

.dark {
  /* Dark mode variables (same names, different values) */
}
```

---

## 7. RESPONSIVE DESIGN

### 7.1 Breakpoints (Tailwind defaults)

```javascript
{
  'sm': '640px',   // Mobile landscape
  'md': '768px',   // Tablet
  'lg': '1024px',  // Desktop
  'xl': '1280px',  // Large desktop
  '2xl': '1536px'  // Extra large
}
```

### 7.2 Mobile-First Approach

**Example:**
```tsx
<div className="
  flex flex-col         // Mobile: stack vertically
  md:flex-row           // Tablet+: horizontal layout
  gap-4                 // 16px gap on all screens
  md:gap-6              // 24px gap on tablet+
">
  <Sidebar className="
    w-full              // Mobile: full width
    md:w-64             // Tablet+: fixed 256px width
  " />
  <MainContent className="
    flex-1              // Take remaining space
  " />
</div>
```

### 7.3 Responsive Patterns

#### Header
```tsx
// Mobile: Full width with backdrop blur
// Desktop: Adjusted for sidebar, no blur
className="
  w-full
  md:w-[calc(100%-var(--sidebar-width))]
  backdrop-blur-md
  md:backdrop-blur-none
"
```

#### Sidebar
```tsx
// Mobile: Offcanvas overlay
// Desktop: Persistent side panel
<Sidebar collapsible="offcanvas">
```

#### Container
```tsx
// Mobile: 16px padding
// Desktop: 32px padding, max-width 1400px
<div className="container">
```

### 7.4 Typography Scaling

```css
/* Mobile */
h1: text-2xl (1.5rem / 24px)
h2: text-xl (1.25rem / 20px)
h3: text-lg (1.125rem / 18px)
p: text-base (1rem / 16px)

/* Desktop (md:) */
h1: md:text-4xl (2.25rem / 36px)
h2: md:text-3xl (1.875rem / 30px)
h3: md:text-2xl (1.5rem / 24px)
p: md:text-lg (1.125rem / 18px)
```

---

## 8. ACCESSIBILITY (A11Y)

### 8.1 Keyboard Navigation

**Requirements:**
- [ ] Tab navigation through all interactive elements
- [ ] Enter/Space to activate buttons
- [ ] Escape to close modals/dropdowns
- [ ] Arrow keys for menu navigation
- [ ] Focus visible indicators

**Focus Ring:**
```css
focus-visible:outline-none
focus-visible:ring-2
focus-visible:ring-ring
focus-visible:ring-offset-2
```

### 8.2 Screen Reader Support

**ARIA Labels:**
```tsx
<button aria-label="Close menu">
  <X className="h-4 w-4" />
</button>

<input
  type="search"
  aria-label="Search conversations"
  placeholder="Search..."
/>

<div role="alert" aria-live="polite">
  {errorMessage}
</div>
```

**Semantic HTML:**
```tsx
<header> {/* Not <div className="header"> */}
<main>
<nav>
<article>
<aside>
<footer>
```

### 8.3 Color Contrast

**WCAG AA Compliance:**
- Normal text: Minimum 4.5:1 contrast ratio
- Large text (18pt+): Minimum 3:1 contrast ratio
- UI components: Minimum 3:1 contrast ratio

**Radix UI Benefit:** Built-in accessibility features
- Focus management
- Keyboard interactions
- ARIA attributes
- Screen reader announcements

---

## 9. ANIMATION & INTERACTIONS

### 9.1 Transition Standards

**Default:**
```css
transition-colors        /* Color changes: 150ms */
transition-transform     /* Transforms: 150ms */
transition-opacity       /* Opacity: 150ms */
transition-all           /* All properties: 150ms */
```

**Durations:**
```css
duration-75    /* 75ms - Very fast */
duration-100   /* 100ms - Fast */
duration-150   /* 150ms - Default */
duration-200   /* 200ms - Normal */
duration-300   /* 300ms - Slow */
duration-500   /* 500ms - Very slow */
```

**Easings:**
```css
ease-linear
ease-in
ease-out
ease-in-out  /* Default for most transitions */
```

### 9.2 Loading States

**Spinner:**
```tsx
<Loader2 className="h-4 w-4 animate-spin" />
```

**Skeleton:**
```tsx
<div className="animate-pulse space-y-2">
  <div className="h-4 bg-muted rounded w-3/4"></div>
  <div className="h-4 bg-muted rounded w-1/2"></div>
</div>
```

**Streaming Text:**
```tsx
{isStreaming && (
  <span className="animate-pulse">▍</span>
)}
```

### 9.3 Hover Effects

**Buttons:**
```css
hover:bg-primary/90      /* Darken primary */
hover:text-accent        /* Change text color */
hover:scale-105          /* Subtle scale up */
hover:shadow-lg          /* Add shadow */
```

**Cards:**
```css
hover:border-accent
hover:shadow-md
transition-all duration-200
```

### 9.4 Micro-interactions

**Icon Rotations:**
```tsx
<ChevronDown className={cn(
  "h-4 w-4 transition-transform duration-200",
  isOpen && "rotate-180"
)} />
```

**Button Press:**
```css
active:scale-95
transition-transform duration-100
```

---

## 10. COMPONENT FILE STRUCTURE

```
morphic/
├── app/
│   ├── layout.tsx              # Root layout
│   ├── page.tsx                # Home page (Chat interface)
│   ├── globals.css             # Global styles + CSS variables
│   └── search/
│       └── [id]/
│           └── page.tsx        # Individual chat page
│
├── components/
│   ├── app-sidebar.tsx         # Main sidebar
│   ├── header.tsx              # Top header
│   ├── footer.tsx              # Footer
│   ├── chat.tsx                # Main chat component
│   ├── message.tsx             # BotMessage component
│   ├── chat-panel.tsx          # Input interface
│   ├── theme-provider.tsx      # Theme context
│   │
│   ├── ui/                     # shadcn/ui components
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── dialog.tsx
│   │   ├── dropdown-menu.tsx
│   │   ├── tooltip.tsx
│   │   ├── select.tsx
│   │   ├── avatar.tsx
│   │   ├── separator.tsx
│   │   ├── switch.tsx
│   │   ├── collapsible.tsx
│   │   ├── alert-dialog.tsx
│   │   ├── checkbox.tsx
│   │   ├── label.tsx
│   │   ├── popover.tsx
│   │   ├── slider.tsx
│   │   ├── toggle.tsx
│   │   ├── sonner.tsx
│   │   ├── markdown.tsx
│   │   └── codeblock.tsx
│   │
│   └── custom-link.tsx         # Citing component
│
├── lib/
│   ├── utils.ts                # cn() utility + helpers
│   └── hooks/
│       └── use-chat.ts         # Chat state management
│
├── public/
│   └── config/
│       └── models.json         # AI models configuration
│
├── tailwind.config.ts          # Tailwind configuration
├── components.json             # shadcn/ui config
└── package.json
```

---

## 11. IMPLEMENTATION CHECKLIST

### Phase 1: Setup & Configuration
- [ ] Initialize Next.js 15+ with TypeScript
- [ ] Install all dependencies from section 1.2-1.6
- [ ] Setup Tailwind CSS with config from section 2
- [ ] Add Google Fonts (Inter)
- [ ] Configure `components.json` for shadcn/ui
- [ ] Setup CSS variables in `globals.css`

### Phase 2: Design System
- [ ] Implement color system (light + dark mode)
- [ ] Configure typography scale
- [ ] Setup spacing and layout tokens
- [ ] Add animations and transitions
- [ ] Create theme provider and toggle

### Phase 3: Layout Components
- [ ] Build root layout with sidebar structure
- [ ] Create Header component
- [ ] Create AppSidebar component
- [ ] Implement responsive behavior
- [ ] Add theme switching

### Phase 4: shadcn/ui Components
- [ ] Install and configure all UI components
- [ ] Customize variants and styles
- [ ] Test accessibility features
- [ ] Document component usage

### Phase 5: Chat Interface
- [ ] Build Chat component with streaming
- [ ] Create BotMessage with Markdown rendering
- [ ] Implement ChatPanel (input interface)
- [ ] Add LaTeX/Math support
- [ ] Implement code syntax highlighting
- [ ] Add message actions (edit, reload)

### Phase 6: Features & Polish
- [ ] Implement chat history
- [ ] Add model selection
- [ ] Create search functionality
- [ ] Add loading states and skeletons
- [ ] Implement error handling
- [ ] Add toast notifications

### Phase 7: Testing & Optimization
- [ ] Test responsive design (mobile, tablet, desktop)
- [ ] Verify accessibility (keyboard nav, screen readers)
- [ ] Test dark/light mode switching
- [ ] Optimize performance (lazy loading, code splitting)
- [ ] Cross-browser testing

---

## 12. DESIGN PRINCIPLES

### 12.1 Core Values

1. **Minimalism:** Clean, uncluttered interface focusing on content
2. **Accessibility-First:** WCAG AA compliant, keyboard navigable
3. **Performance:** Fast load times, optimized rendering
4. **Consistency:** Unified design language across all components
5. **Responsiveness:** Mobile-first, works on all screen sizes

### 12.2 Visual Hierarchy

```
Primary: AI responses, search input
Secondary: Navigation, settings, user menu
Tertiary: Timestamps, metadata, helper text
```

### 12.3 Interaction Patterns

1. **Progressive Disclosure:** Show advanced options only when needed
2. **Immediate Feedback:** Visual response to all user actions
3. **Forgiving UX:** Undo options, confirmation dialogs for destructive actions
4. **Consistent Navigation:** Same patterns throughout the app

---

## 13. STYLE GUIDE QUICK REFERENCE

### Colors
```typescript
// Usage examples
bg-background text-foreground         // Default
bg-primary text-primary-foreground    // Primary actions
bg-secondary text-secondary-foreground // Secondary elements
bg-muted text-muted-foreground        // Disabled/subtle
bg-destructive text-destructive-foreground // Errors/delete
border-border                         // Borders
ring-ring                             // Focus rings
```

### Spacing
```typescript
// Common patterns
p-4      // 16px padding
gap-4    // 16px gap in flex/grid
space-y-4 // 16px vertical spacing between children
m-4      // 16px margin
```

### Typography
```typescript
// Headings
text-4xl font-bold                    // H1
text-3xl font-semibold                // H2
text-2xl font-semibold                // H3
text-xl font-medium                   // H4

// Body
text-base font-normal                 // Default
text-sm text-muted-foreground         // Helper text
font-mono                             // Code
```

### Borders & Shadows
```typescript
rounded-md         // 8px radius (default)
rounded-lg         // 10px radius
border             // 1px solid border
shadow-md          // Medium shadow
shadow-lg          // Large shadow
```

### Interactive States
```typescript
hover:bg-accent hover:text-accent-foreground
focus-visible:ring-2 focus-visible:ring-ring
active:scale-95
disabled:opacity-50 disabled:pointer-events-none
```

---

## 14. COMMON UI PATTERNS

### 14.1 Card Layout
```tsx
<div className="
  rounded-lg border border-border
  bg-card text-card-foreground
  shadow-sm
  p-6
  hover:shadow-md transition-shadow
">
  <h3 className="text-lg font-semibold mb-2">Card Title</h3>
  <p className="text-sm text-muted-foreground">Card content</p>
</div>
```

### 14.2 Input with Icon
```tsx
<div className="relative">
  <Search className="absolute left-3 top-1/2 -translate-y-1/2 h-4 w-4 text-muted-foreground" />
  <Input
    type="search"
    placeholder="Search..."
    className="pl-9"
  />
</div>
```

### 14.3 Action Menu
```tsx
<DropdownMenu>
  <DropdownMenuTrigger asChild>
    <Button variant="ghost" size="icon">
      <MoreVertical className="h-4 w-4" />
    </Button>
  </DropdownMenuTrigger>
  <DropdownMenuContent align="end" className="w-48">
    <DropdownMenuItem>
      <Edit className="mr-2 h-4 w-4" />
      <span>Edit</span>
      <DropdownMenuShortcut>⌘E</DropdownMenuShortcut>
    </DropdownMenuItem>
    <DropdownMenuSeparator />
    <DropdownMenuItem className="text-destructive">
      <Trash className="mr-2 h-4 w-4" />
      <span>Delete</span>
    </DropdownMenuItem>
  </DropdownMenuContent>
</DropdownMenu>
```

### 14.4 Loading State
```tsx
{isLoading ? (
  <div className="flex items-center justify-center p-8">
    <Loader2 className="h-6 w-6 animate-spin text-muted-foreground" />
  </div>
) : (
  <Content />
)}
```

### 14.5 Empty State
```tsx
<div className="flex flex-col items-center justify-center p-8 text-center">
  <SearchX className="h-12 w-12 text-muted-foreground mb-4" />
  <h3 className="text-lg font-semibold mb-2">No results found</h3>
  <p className="text-sm text-muted-foreground max-w-sm">
    Try adjusting your search query or filters
  </p>
</div>
```

---

## 15. PERFORMANCE OPTIMIZATION

### 15.1 Code Splitting
```tsx
// Lazy load heavy components
import dynamic from 'next/dynamic'

const ChatHistory = dynamic(() => import('@/components/chat-history'), {
  loading: () => <ChatHistorySkeleton />,
  ssr: false // Client-side only if needed
})
```

### 15.2 Image Optimization
```tsx
import Image from 'next/image'

<Image
  src="/logo.svg"
  alt="Morphic"
  width={32}
  height={32}
  priority // For above-the-fold images
/>
```

### 15.3 Memoization
```tsx
// Expensive markdown rendering
import { memo } from 'react'

const MemoizedReactMarkdown = memo(
  ReactMarkdown,
  (prev, next) => prev.children === next.children
)
```

### 15.4 Streaming
```typescript
// AI response streaming (100ms throttle)
experimental_throttle: 100
```

---

## 16. DEPLOYMENT CONSIDERATIONS

### 16.1 Environment Variables
```bash
# AI Providers
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
GOOGLE_GENERATIVE_AI_API_KEY=

# Search Providers
TAVILY_API_KEY=

# Database (optional)
POSTGRES_URL=

# Auth (optional)
SUPABASE_URL=
SUPABASE_ANON_KEY=
```

### 16.2 Build Configuration
```javascript
// next.config.js
module.exports = {
  reactStrictMode: true,
  images: {
    domains: ['yourdomain.com'],
  },
  experimental: {
    serverActions: true,
  },
}
```

---

## 17. RESOURCES & REFERENCES

### Documentation
- **Next.js:** https://nextjs.org/docs
- **Tailwind CSS:** https://tailwindcss.com/docs
- **shadcn/ui:** https://ui.shadcn.com
- **Radix UI:** https://www.radix-ui.com
- **Lucide Icons:** https://lucide.dev

### Tools
- **Figma to Code:** Use v0.dev or similar AI tools
- **Color Palette:** https://uicolors.app
- **Typography:** https://typescale.com
- **Accessibility:** https://www.a11yproject.com

### GitHub Repository
- **Source Code:** https://github.com/miurla/morphic
- **Issues & Discussions:** Check for latest updates

---

## 18. NOTES CHO DEVELOPERS

### 18.1 Getting Started
1. Clone repo hoặc setup project mới
2. Install dependencies: `npm install`
3. Copy `.env.local.example` to `.env.local`
4. Add API keys
5. Run dev server: `npm run dev`

### 18.2 Adding shadcn/ui Components
```bash
# CLI command
npx shadcn-ui@latest add button
npx shadcn-ui@latest add dialog
npx shadcn-ui@latest add dropdown-menu
# ... etc
```

### 18.3 Customization Tips
- Modify CSS variables in `globals.css` for colors
- Update `tailwind.config.ts` for spacing/sizing
- Create component variants using CVA
- Extend utility classes in Tailwind config

### 18.4 Common Pitfalls
- ❌ Don't mix client/server components incorrectly
- ❌ Don't forget "use client" for interactive components
- ❌ Don't hardcode colors (use CSS variables)
- ❌ Don't skip accessibility attributes
- ✅ Do use semantic HTML
- ✅ Do test responsive design
- ✅ Do follow naming conventions

---

## KẾT LUẬN

Tài liệu này cung cấp blueprint đầy đủ để clone UI của Morphic. Team developers cần:

1. **Hiểu rõ tech stack:** Next.js + TypeScript + Tailwind + shadcn/ui
2. **Follow design system:** Colors, typography, spacing từ section 2
3. **Implement components:** Từ cơ bản (Button, Input) đến phức tạp (Chat, Streaming)
4. **Ensure accessibility:** Keyboard nav, screen readers, WCAG compliance
5. **Optimize performance:** Code splitting, lazy loading, streaming
6. **Test thoroughly:** Responsive, dark mode, cross-browser

**Timeline ước tính:**
- Phase 1-2 (Setup + Design System): 1-2 ngày
- Phase 3-4 (Layout + UI Components): 3-5 ngày
- Phase 5 (Chat Interface): 5-7 ngày
- Phase 6-7 (Features + Testing): 3-5 ngày

**Total:** 12-19 ngày development (1 developer) hoặc 6-10 ngày (team 2-3 developers)

---

**Version:** 1.0
**Last Updated:** 2025-01-13
**Author:** Claude Code Analysis
**Based on:** Morphic v1.0.0 (miurla/morphic)
