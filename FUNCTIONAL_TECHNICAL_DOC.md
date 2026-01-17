# 📱 Group Expense & Flat Management App
# Production-Ready Functional & Technical Document

## 1. Project Overview
**Project Name (Working):** FlatShare / RoomMate Expense Manager

**Purpose:**  
An app for people sharing a flat/room/group who want to:
- Track expenses
- Maintain grocery/to-do lists
- Clearly see who owes whom and how much  
This replaces manual notebooks/notes entirely.

---

## 2. User Roles
### 👤 Normal User
- Create account (Mobile / Email)
- Join or create multiple groups
- Add expenses and lists

### 👑 Group Admin
- Create/delete group
- Approve/remove members
- (Optional rule) Edit/delete expenses

---

## 3. Authentication System
- Login via:
  - Mobile number + OTP
  - Email + Password / OTP
- Unique User ID for each user
- Secure token-based authentication (JWT)

---

## 4. Group Management Module
### Features
- Create group (Flat, Trip, Office, etc.)
- Invite/Join requests
- Admin approval system
- One user can be in multiple groups

### Group Fields
- GroupID
- GroupName
- CreatedBy
- CreatedDate
- Status

---

## 5. Expense Management Module
### Expense Add Fields
- ExpenseID
- GroupID
- PaidBy (UserID)
- Amount
- SplitType (Equal / Custom)
- Description
- Category
- Date & Time (Auto)
- Photo (Optional)

### Rules
- Notify all group members when an expense is added
- Maintain expense edit history

---

## 6. Grocery / To-Do List Module
### Features
- Add grocery/to-do items
- Edit/delete items
- Checkbox for completed/pending
- Track who added and who completed an item

### Fields
- ItemID
- GroupID
- ItemName
- AddedBy
- Status
- DateTime

---

## 7. Settlement & Balance Engine (MOST IMPORTANT)
### Logic
1. Calculate total group expense
2. Derive per-person share
3. Compute individual contribution minus share
4. Generate final balance

### Output
- “You will get ₹X”
- “You need to pay ₹Y”

### Settlement View
- User A → User B → ₹Amount
- Minimum transactions algorithm

### Extra
- Mark as paid
- Partial payment support
- History maintained

---

## 8. Notifications Module
### Push Notifications
- Group join request
- Expense added
- Grocery item completed
- Settlement reminder

### Technology
- Firebase Cloud Messaging (FCM)

---

## 9. Reports & Summary
- Group summary
- Individual summary
- Monthly/date-wise filter
- Export PDF/Excel (optional)

---

## 10. Database Design (High Level)
### Tables
- Users
- Groups
- GroupMembers
- Expenses
- ExpenseSplits
- GroceryItems
- Settlements
- Notifications

---

## 11. Technology Stack
### Mobile App
- Flutter (Android + iOS)

### Backend
- Node.js / .NET Core Web API

### Database
- PostgreSQL / SQL Server / Firebase

### Hosting
- AWS / Azure / Firebase

---

## 12. Security & Performance
- Role-based access
- Data isolation per group
- Encrypted passwords
- API rate limiting

---

## 13. Future Enhancements
- UPI payment integration
- QR code settlement
- Multi-language (Hindi / English)
- Dark mode
- Web dashboard

---

## 14. Development Phases
### Phase 1
- Auth + Group + Expense

### Phase 2
- Settlement + Notifications

### Phase 3
- Reports + UI polish

---

## 15. Final Outcome
A production-ready, scalable app that is:
- 100% real-life usable
- A Splitwise + Grocery + To-Do combo

---

## 16. Technology Use
- Notification: Firebase
- Database: Supabase
- Frontend & logic: .NET MAUI Blazor
