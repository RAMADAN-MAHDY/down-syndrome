# منصة مركز متلازمة داون | Down Syndrome Center Platform

منصة ويب كاملة لمركز يخدم أطفال متلازمة داون وأسرهم: موقع تعريفي وتعليمي للزوار، ولوحة تحكم إدارية لإدارة المحتوى والحجوزات.

A complete web platform for a Down syndrome center: a public educational site for families and visitors, plus an admin dashboard for content and booking management.

---

## المشكلة والحل بالأرقام | Problem & Solution in Numbers

**المشكلة:** المركز كان محتاج حضور رقمي منظم: محتوى توعوي موثوق، أخبار وفعاليات محدثة، ونظام حجوزات، بدل التشتت على صفحات التواصل.

**الحل:** منصة واحدة فيها:

- **واجهة زوار** بها أقسام محتوى تعليمي، أخبار مصنفة، فعاليات، بحث وفلترة، وصفحات إجابات منظمة (8 أقسام أسئلة).
- **لوحة تحكم Admin** لإدارة كل شيء: إضافة محتوى وأخبار وفعاليات، ومتابعة الحجوزات من صفحة واحدة.
- **خرائط تفاعلية** (Leaflet) لموقع المركز، ودعم كامل للعربية.

**Problem:** the center needed an organized digital presence: trusted educational content, up-to-date news and events, and a booking system, instead of scattered social pages.

**Solution:** one platform with a visitor-facing site (educational content, categorized news, events, search and filtering, 8 organized Q&A sections) and an admin dashboard managing content, news, events, and bookings from one place, with interactive Leaflet maps and full Arabic support.

---

## التقنيات | Tech Stack

- **React 19 + Vite 7** with **Tailwind CSS 4**
- **TanStack Query** for server state, **Zustand** for client state
- **React Router 7**, **React Hook Form** patterns, **React Markdown**
- **Leaflet / react-leaflet** maps, **Lottie** animations, **Framer Motion**
- **Axios** API layer connected to a dedicated Node.js backend

## التشغيل محليًا | Run Locally

```bash
npm install
npm run dev
```

---

> الجزء الخلفي (API) والشات بوت الخاصين بالمشروع في مستودعات منفصلة.
> The backend API and AI chat bot live in separate repositories.
