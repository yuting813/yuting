# Hi, I'm Tina Hu 👋

### Frontend Engineer | System Architecture & Defensive Design

[繁體中文版向下捲動👇](#繁體中文版-traditional-chinese-version)

I build maintainable frontend systems with React and TypeScript. Transitioning to software engineering after **6 years in procurement and supply chain management**, I bring a unique blend of **risk assessment, delivery discipline, and systematic reasoning** to frontend architectures.

My focus goes beyond feature quantity. I care deeply about **architecture clarity, state predictability, and bulletproof user experiences** even in extreme edge cases. I treat code as a series of optimized processes where logic rigor and UI stability are paramount.

---

## What I Focus On

- **Defensive Design & Edge Cases**: Designing fallback UI, 5-layer guard chains, and stale result cancellation to ensure the app survives unstable APIs and race conditions.
- **State Predictability**: Establishing explicit Single Source of Truth (SSOT). Using **Guarded Initialization** to eliminate UI flickering (FOUC) and isolating state authorities (e.g., Client State vs. Server State).
- **Systematic Architecture**: Keeping components pure and stateless. Encapsulating complex asynchronous side effects and access controls within custom hooks or modular services.
- **UX & Accessibility**: Implementing high-fidelity interactions (e.g., silk-like scroll lock) and ensuring A11y compliance (focus traps, ESC behavior, ARIA).

---

## Featured Projects

### 1. [TMDB Streaming Architecture](https://github.com/yuting813/TMDB-Streaming-Architecture) | [Live Demo](https://stream.tinahu.dev/)

**Tech Stack**: Next.js, TypeScript, Recoil, Firebase, Stripe

- **5-Layer Defensive Guard Chain**: Guaranteed zero-leak security and UI stability by implementing a strict early-return waterfall to synchronize Auth, Stripe Subscription, and UI rendering, eliminating complex race conditions.
- **Guarded Initialization**: Drastically improved rendering stability and eliminated the Flash of Unauthenticated Content (FOUC) by implementing an explicit timing lock for Firebase Auth delays.
- **Custom Fetch & Stale Cancellation**: Engineered a robust `tmdbFetch` utility with built-in request deduplication, timeouts, and stale cancellation to prevent UI corruption from rapid user interactions.

### 2. [Course Management System](https://github.com/yuting813/course-management-system) | [Live Demo](https://course.tinahu.dev/)

**Tech Stack**: React 18, Vite 6, Node.js, Express, MongoDB, Joi

- **Adapter Pattern for API Contracts**: Improved system maintainability by engineering an adapter layer (`PermissionService`) to normalize unstable backend responses, shielding the UI from data schema changes and fragile optional chaining.
- **App-Level State & JWT Defense**: Implemented a lightweight Single Source of Truth (SSOT) with a dual-layer JWT interceptor to proactively drop expired requests, reducing redundant network overhead.
- **Global Fault Tolerance**: Applied strategic React Error Boundaries and Suspense limits to ensure partial asynchronous failures are localized, completely preventing the White Screen of Death (WSOD).

### 3. Pikmin Collector Hub | [Live Demo](https://pikmin.tinahu.dev/) | [Architecture Case Study](#) _(Private Repo)_

**Tech Stack**: Next.js, Zustand, TanStack Query, Supabase, Tailwind CSS

- **Dual-Track State Management**: Achieved optimal rendering performance by architecting a clear boundary between client-owned state (Zustand persist) and server-owned state (TanStack Query), minimizing redundant API calls.
- **Guest-to-Login Data Migration**: Engineered a robust "union merge" strategy to handle complex user session transitions, ensuring zero data loss during offline-to-online state synchronization.
- **Silk-Like Smooth Scroll**: Bypassed native `overflow: hidden` limitations on mobile by implementing a counter-based Zustand scroll lock, eliminating background scroll bleed and delivering a native-app-like UX.

---

## Connect with me

- **Website**: [tinahu.dev](https://www.tinahu.dev/)
- **Email**: [tinahuu321@gmail.com](mailto:tinahuu321@gmail.com)

<br/>
<hr/>
<br/>

# 繁體中文版 (Traditional Chinese Version)

# Hi, I'm Tina Hu 👋

### 前端工程師 Frontend Engineer | 專注系統架構與防禦性設計

我專注於使用 React 與 TypeScript 打造高維護性的前端系統。在轉職為前端工程師前，我有 **6 年採購與供應鏈管理經驗**。這段經歷讓我將「**風險控管、交付紀律與系統化思維**」深刻帶入軟體開發中。

我追求的不僅是功能的堆疊，而是**架構的清晰度、狀態的可預測性，以及無懈可擊的使用者體驗**。我將每一行程式碼視為流程優化，堅持邏輯的嚴謹性與 UI 的絕對穩定。

---

## 核心工程理念

- **防禦性設計 (Defensive Design)**：針對極端邊界情境，設計五層渲染守衛 (Guard Chain)、中斷過期請求 (Stale Cancellation) 與優雅降級 (Graceful Degradation)，確保系統在網路不穩或 API 異常時仍具備強韌性。
- **狀態可預測性 (Predictable State)**：堅持單一事實來源 (SSOT)。實作**初始化時間鎖 (Guarded Initialization)** 徹底根除畫面閃爍 (FOUC) 與競態條件。
- **系統化架構 (Systematic Architecture)**：維持元件的純粹與無狀態，將複雜的非同步副作用與權限控制，完美封裝於 Custom Hooks 與 Adapter Services 中。
- **高保真體驗與 A11y**：實作底層計數器模式的捲動鎖定 (Scroll Lock) 以保留絲滑體驗，並嚴格落實無障礙設計 (核心 Focus Trap、ESC 退出機制與 ARIA 標籤)。

---

## 精選專案架構

### 1. [TMDB Streaming Architecture](https://github.com/yuting813/TMDB-Streaming-Architecture) | [Live Demo](https://stream.tinahu.dev/)

**技術棧**: Next.js, TypeScript, Recoil, Firebase, Stripe

- **五層防禦性渲染守衛 (5-Layer Guard Chain)**：以 Early Return 瀑布流處理 Auth、Stripe 訂閱與 DB 讀取等複雜非同步依賴，**有效防止 Race Conditions 並確保路由安全**。
- **初始化時間鎖 (Guarded Initialization)**：妥善處理 Firebase Auth 初次驗證的空窗期，**消除未授權畫面閃動 (FOUC) 並優化首屏體驗**。
- **API 請求極限防禦 (Stale Cancellation)**：親自實作底層 `tmdbFetch` 發送器，內建「請求去重、Timeout 與中斷聚合」三道防線，**防止快速操作導致的 UI 狀態污染**。

### 2. [Course Management System](https://github.com/yuting813/course-management-system) | [Live Demo](https://course.tinahu.dev/)

**技術棧**: React 18, Vite 6, Node.js, Express, MongoDB, Joi

- **Adapter 轉接器模式 (API Isolation)**：實作單一資料正規化入口，隔離後端 API 結構的不穩定性，**降低 UI 視圖層對 Optional Chaining (`?.`) 的依賴與維護成本**。
- **輕量化 SSOT 與 JWT 雙層防禦**：以 App-level 狀態取代臃腫的全局狀態管理器，並實作雙層 JWT 攔截器，**主動阻斷無效網路往返，節省伺服器資源**。
- **全域縱深容錯機制 (Fault Tolerance)**：佈局 React Error Boundaries 與 Suspense 雙層保護，將非同步崩潰限縮於局部元件，**杜絕整站白畫面 (WSOD) 風險**。

### 3. Pikmin Collector Hub | [Live Demo](https://pikmin.tinahu.dev/) | [架構技術總結](#) _(Private Repo)_

**技術棧**: Next.js, Zustand, TanStack Query, Supabase, Tailwind CSS

- **雙軌狀態管理 (Dual-Track State)**：明確劃分「狀態權威來源」，將 Client-Owned (Zustand 持久層) 與 Server-Owned (TanStack Query) 依職責分離，**減少不必要的 API 請求並提升整體效能**。
- **無損數據遷移 (Guest-to-Login Merge)**：實踐「聯集且不刪除」的資料合併策略，**保證離線訪客資料在跨 Session 登入轉換時達到零遺失的數據一致性**。
- **跨裝置無缺陷捲動 (Smooth Scroll)**：摒棄原生 `overflow: hidden`，利用 Zustand 實作多層彈窗計數器捲動鎖，**解決行動端各種穿透 Bug，提供類 Native App 的絲滑體驗**。

---

## 聯絡我

- **Website**: [tinahu.dev](https://www.tinahu.dev/)
- **Email**: [tinahuu321@gmail.com](mailto:tinahuu321@gmail.com)
