# Clicka – Coworking Management System

מערכת מקיפה לניהול מתחמי עבודה משותפים (Coworking Spaces), המאפשרת למנהלים ולמשתמשים לנהל חדרי ישיבות, סביבות עבודה ולאונג'ים, כולל תמחור דינמי, הזמנות ותשלומים בסביבה מאובטחת וסקלאבילית.

**English Summary:** Clicka is a comprehensive management platform for coworking spaces, allowing administrators and users to manage meeting rooms, work areas, lounges, dynamic pricing, bookings, and payments in a secure and scalable environment.

---

## Features
* **ניהול לוחות זמנים והזמנות** – מערכת המאפשרת הזמנה וביטול חדרים בקלות ובזמן אמת.
* **ניהול משאבים וחללי עבודה** – יצירה, עדכון וניהול של חדרים, עמדות עבודה ולאונג'ים.
* **מודול תמחור דינמי** – ניהול מחירונים משתנים ושכבות מחיר בהתאם לסוג המשאב וזמן השימוש.
* **דוחות וניהול תשלומים** – מעקב אחר היסטוריית תשלומים, סטטוס הזמנה ונתונים לחיוב וניהול חשבונאי.
* **מערכת הרשאות (RBAC)** – שליטה מלאה בגישה למערכת והפרדה בין הרשאות מנהל (Admin) למשתמש קצה.

---

## Tech Stack
| שכבה | טכנולוגיות |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Axios, Tailwind CSS |
| **Backend** | Node.js, Express, TypeScript |
| **Shared** | Shared Types Library (Type Safety & Code Reuse) |
| **Environment** | Monorepo Structure (NPM Workspaces) |

---

## Project Structure
המערכת מבוססת על ארכיטקטורת **Monorepo** המאפשרת שיתוף קוד וטיפוסים בין חלקי המערכת:
* **Client (Frontend):** תיקיית `packages/frontend` – ממשק משתמש מתקדם ב-React.
* **Server (Backend):** תיקיית `packages/backend` – שרת API ב-Node.js המנהל את הלוגיקה העסקית.
* **Shared Types:** תיקיית `packages/shared-types` – ספריית טיפוסים משותפת המבטיחה סנכרון מלא (Type Safety) בין הלקוח לשרת.

---

## Installation & Setup

```bash
# 1. שיבוט הפרויקט וכניסה לתיקייה
git clone [https://github.com/pninaHoltzman/Clicka-Coworking-Management.git](https://github.com/pninaHoltzman/Clicka-Coworking-Management.git)
cd Clicka-Coworking-Management

# 2. התקנת תלויות (מתיקיית השורש)
npm install --legacy-peer-deps

# 3. בניית ספריית הטיפוסים המשותפת (שלב חובה)
cd packages/shared-types
npm run build
cd ../..

# 4. הרצת המערכת (בטרמינלים נפרדים)
# עבור ה-Backend: cd packages/backend && npm run dev
# עבור ה-Frontend: cd packages/frontend && npm start
