# Hi, I'm Tina 👋

[English](#hi-im-tina-) · [繁體中文](#你好我是-tina-)

---

Frontend engineer focused on the **React / TypeScript** ecosystem. Previously 6 years in procurement, where the core discipline was making defensible decisions under incomplete information. That mindset translates directly into my code — you can see the concrete results in the three projects below.

---

## Featured Projects

### TMDB Streaming Architecture

> Async state dependency chain management across Firebase Auth, Stripe subscriptions, and TMDB static data.

- Guarded Render Chain: Designed a 5-layer defensive rendering chain (loading → auth → error → subscription → content) to prevent FOUC during auth and subscription state transitions.
- API Defense Layer: Encapsulated fetch requests with custom `mergeAbortSignals`, aggregating timeout and unmount signals to prevent memory leaks.
- Dual-Track State Architecture: Decoupled data strategies — Next.js ISR for static data caching, Firestore `onSnapshot` for real-time user state sync.

**Stack:** Next.js · TypeScript · Firebase · Recoil · Stripe · Tailwind CSS  
[Live Demo](https://stream.tinahu.dev) · [GitHub](https://github.com/yuting813/TMDB-Streaming-Architecture)

---

### Course Management System

> Full-stack MERN platform with role-based access control for students and instructors.

- Dual-Layer Token Interception: Request Interceptor pre-checks JWT expiry with 10s buffer; Response Interceptor catches server-side 401 as fallback.
- Cross-Tab Logout Sync: Lightweight tab synchronization via `window.storage` event — no WebSocket dependency.
- DX Modernization: CRA → Vite 6 migration reducing HMR from 30s to 2s.

**Stack:** React 18 · Node.js · Express · MongoDB · JWT · Joi · Vite  
[Live Demo](https://course.tinahu.dev) · [GitHub](https://github.com/yuting813/course-management-system)

---

### 🍄 Pikmin Bloom Journey

> Collection tracker with a non-destructive Guest → Login data merge and defensive Auth lifecycle.

- Dual-Track State Architecture: Zustand persist for client-owned state, TanStack Query for server-owned state — each tool managing only what it's designed for.
- Counter-based Scroll Lock: Resolves iOS Safari scroll bleed across nested modals — counter pattern ensures locks aren't released while any modal remains open.
- Schema-Level Privacy Protection: Zod `.refine()` preventing OAuth email from being stored as public display name — enforced at the data layer, not per-component.

**Stack:** Next.js App Router · TypeScript · Zustand · TanStack Query · Supabase · Zod · Vitest · Playwright  
[Live Demo](https://pikmin.tinahu.dev) · Private repo · [Case Study on Medium](#)

---

## Technical Toolkit

| Core Frontend                | State & Data                      | Tooling & BaaS             |
| ---------------------------- | --------------------------------- | -------------------------- |
| Next.js (Pages & App Router) | Zustand                           | Vite · Vercel              |
| React 18                     | TanStack Query                    | ESLint · Prettier · Husky  |
| TypeScript                   | Recoil · React Context            | Supabase · Firebase        |
| Tailwind CSS                 | Zod · Joi (isomorphic validation) | Jest · Vitest · Playwright |

---

## Contact

📧 tinahuu321@gmail.com  
🌐 [tinahu.dev](https://tinahu.dev)

---

# 你好，我是 Tina 👋

專注於 **React / TypeScript** 生態系的前端工程師。轉職前有 6 年採購管理經驗——採購的核心是在資訊不完整的情況下做出可被檢驗的決策，這套思維直接反映在我的程式設計上。你可以在下面三個專案裡看到這件事的具體樣貌。

---

## 精選專案

### TMDB 串流平台

> 跨 Firebase Auth、Stripe 訂閱、TMDB 靜態資料三條非同步資料流的狀態協調架構。

- Guarded Render Chain（防禦性渲染鏈）：設計五層守衛（loading → auth → error → subscription → content），防止 auth／subscription 狀態轉換過程中的 FOUC
- API Defense Layer（請求防禦層）：自訂 `mergeAbortSignals` 聚合 timeout 與 unmount signal，防止 memory leak
- Dual-Track State Architecture（雙軌狀態架構）：ISR + Firestore `onSnapshot` 雙軌資料流——共用資料走靜態快取，用戶資料走即時推送，兩軌完全解耦

**技術棧：** Next.js · TypeScript · Firebase · Recoil · Stripe · Tailwind CSS  
[線上 Demo](https://stream.tinahu.dev) · [GitHub](https://github.com/yuting813/TMDB-Streaming-Architecture)

---

### 課程管理系統

> 支援學生選課與老師課程管理的全端 MERN 系統，含角色權限控管。

- Dual-Layer Token Interception（雙層驗證攔截）：Request Interceptor 加 10 秒 buffer 預檢；Response Interceptor 兜底 server 端 401
- Cross-Tab Logout Sync（跨頁籤登出同步）：以 `window.storage` event 實作輕量級跨頁籤登出同步，不依賴 WebSocket
- DX Modernization（開發體驗優化）：CRA 遷移至 Vite 6，HMR 耗時從 30s 降至 2s

**技術棧：** React 18 · Node.js · Express · MongoDB · JWT · Joi · Vite  
[線上 Demo](https://course.tinahu.dev) · [GitHub](https://github.com/yuting813/course-management-system)

---

### 🍄 Pikmin 圖鑑收集網站

> 支援訪客 → 登入的不覆蓋式資料合併，含防禦性 Auth 生命週期設計的收集追蹤系統。

- Dual-Track State Architecture（雙軌狀態架構）：Zustand persist 管 Client-owned 狀態，TanStack Query 管 Server-owned 狀態，每種工具只做它擅長的事
- Counter-based Scroll Lock（計數器捲動鎖）：計數器模式解決 iOS Safari 多層 Modal 滾動穿透——計數器歸零才真正解鎖，不會因關閉內層 Modal 意外解鎖
- Schema-Level Privacy Protection（Schema 層隱私防護）：Zod `.refine()` 防止 OAuth email 誤存為公開顯示名稱，防線在資料層，不依賴每個元件自己記得檢查

**技術棧：** Next.js App Router · TypeScript · Zustand · TanStack Query · Supabase · Zod · Vitest · Playwright  
[線上 Demo](https://pikmin.tinahu.dev) · Private repo · [技術文章 Medium](#)

---

## 技術能力

| 核心前端                     | 狀態與資料             | 工具鏈與 BaaS              |
| ---------------------------- | ---------------------- | -------------------------- |
| Next.js (Pages & App Router) | Zustand                | Vite · Vercel              |
| React 18                     | TanStack Query         | ESLint · Prettier · Husky  |
| TypeScript                   | Recoil · React Context | Supabase · Firebase        |
| Tailwind CSS                 | Zod · Joi（同構驗證）  | Jest · Vitest · Playwright |

---

## 聯絡方式

📧 tinahuu321@gmail.com  
🌐 [tinahu.dev](https://tinahu.dev)
