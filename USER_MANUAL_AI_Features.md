# 📘 User Manual — Error Insights & AI Deadline Tracker

> **Who is this for?** Operations team members using the Culture Holidays internal portal.
> This guide explains how to use these two AI-powered tools — no technical knowledge needed.

---

## 📋 Table of Contents

1. [Error Insights — What It Is](#1-error-insights)
2. [Error Insights — How to Use It](#2-how-to-use-error-insights)
3. [Error Insights — Types of Errors & Why They Appear](#3-error-types--reasons)
4. [AI Deadline Tracker — What It Is](#4-ai-deadline-tracker)
5. [AI Deadline Tracker — How to Use It](#5-how-to-use-ai-deadline-tracker)
6. [AI Deadline Tracker — Types of Deadlines & Why They Appear](#6-deadline-types--reasons)
7. [Common Questions (FAQ)](#7-faq)

---

## 1. Error Insights

### 🔍 What Is It?

**Error Insights** is an AI-powered cross-checking tool that automatically compares:

- ✅ Tour **Itinerary** (what was promised to the client)
- ✅ **Supplier Confirmation emails** (what the hotel/transport/guide confirmed)
- ✅ **Vouchers** (what was issued to the client)
- ✅ **Payment information** (what was paid)

When the AI finds a **mismatch or missing item** between these documents, it logs it as an **error** so your ops team can fix it before the tour departs.

> 🕐 **Automatic Runs:** The AI runs a full check automatically **every day at 10:00 AM and 3:00 PM** for all tours departing within the next 40 days.

---

## 2. How to Use Error Insights

### 📍 Where to Find It
Go to: **Operations Portal → Error Insights** (URL: `/AICheck/Dashboard`)

---

### 🖥️ What You See on the Dashboard

#### 🔢 Summary Cards (Top Row)
Six boxes show a quick overview:

| Card | What It Means |
|------|---------------|
| **Total Errors** | All errors ever detected (including resolved) |
| **Open Errors** | Errors still waiting to be fixed |
| **Voucher Errors** | Problems found in issued vouchers |
| **35-Day Missing** | Supplier confirmations not received before the 35-day deadline |
| **High Severity** | Critical issues that need **immediate** attention |
| **Resolved** | Errors your team has already fixed and marked done |

---

#### 📊 Charts (Middle Section)

1. **Ops Person Performance** *(Bar Chart)*
   Shows how many errors each ops person has on their tours — both total errors and high-severity ones. Use this to see who needs support.

2. **Error Category Breakdown** *(Doughnut Chart)*
   Splits errors by type (voucher, hotel, date, etc.) so you can see which category has the most issues.

---

#### 🔎 Manual AI Check

You can run an **on-demand check** for a specific tour without waiting for the scheduled run:

1. Enter the **Tour ID**
2. Enter the **Tour Date**
3. Enter the **Package ID (Pkg ID)**
4. Click **"Run AI Check"**

The AI will instantly scan that tour and show you any new errors found.

---

#### 📋 Error Log Table

This is the main list of all detected errors. You can filter it by:

- 📅 **Date Range** — select a start and end date
- 🏷️ **Error Type** — e.g., show only Voucher Errors or Hotel Mismatches
- 🔘 **Status** — Open errors only, or Resolved, or All
- 🔢 **Tour ID** — search for a specific tour

**For each error, you can:**
- See the **Tour ID**, **date**, **error type**, **severity** (High / Medium / Low), and **description**
- Click **"Resolve"** once your team has fixed the issue — this marks it as done

---

#### ⏱️ Scheduler Status Bar

At the top of the page, you'll see a status bar showing:

- Whether the scheduler is currently **Running** or **Idle**
- **Last Run** time
- **Next Scheduled Run** time
- How many tours were checked and errors found in the last run

You can also click **"Run Now"** to trigger an immediate full scan of all upcoming tours.

---

## 3. Error Types & Reasons

These are the **6 types of errors** the AI can detect and **why** each one appears:

---

### 🔴 1. Voucher Error
**What it means:** The voucher issued to the client contains information that **doesn't match** what was booked or confirmed.

**Why it appears:**
- Hotel name on voucher is different from what was confirmed
- Room type on voucher doesn't match booking
- Voucher dates are wrong compared to the itinerary
- Meal plan on voucher doesn't match what was included

**What to do:** Review the voucher against the original booking and reissue the corrected voucher to the client.

---

### 🟠 2. Inclusion Mismatch
**What it means:** Meals, activities, or services listed in the **itinerary** are **not reflected** in the voucher or supplier confirmation.

**Why it appears:**
- Breakfast is included in the itinerary but the hotel confirmation says "Room Only"
- A sightseeing tour is on the itinerary but no confirmation was received from the local operator
- An airport transfer is listed but no transport voucher exists

**What to do:** Contact the supplier to confirm the inclusion, or update the itinerary to reflect what was actually booked.

---

### 🟡 3. Hotel Mismatch
**What it means:** There is a **discrepancy between the hotel** in the itinerary and the hotel confirmation email.

**Why it appears:**
- Hotel name is different (e.g., "Marriott City Centre" vs "Marriott Downtown")
- Check-in or check-out dates don't match
- Number of rooms or room type differs
- Different hotel was confirmed than what was booked

**What to do:** Check the confirmation email vs the itinerary. Either update the booking or contact the hotel to correct their confirmation.

---

### 🔵 4. Confirmation Mismatch
**What it means:** The **supplier confirmed different details** than what was originally booked.

**Why it appears:**
- Supplier confirmed a different date or service
- Transfer pickup time in confirmation doesn't match the itinerary
- Tour timings in the guide's confirmation differ from what the client was told
- Meal type or service level in the confirmation is different

**What to do:** Speak with the supplier to align on the correct details. Update either the confirmation or the itinerary to match.

---

### ⚪ 5. Date Mismatch
**What it means:** Dates mentioned in a supplier email **do not match** the dates in the system.

**Why it appears:**
- Hotel check-in date in email is different from the tour date in the system
- Flight confirmation shows different travel dates
- A service date in a confirmation email is one day off (could be time-zone issue)

**What to do:** Verify the correct dates and update the booking or contact the supplier to reconfirm with the right dates.

---

### 🚨 6. 35-Day Missing (Most Common High Severity)
**What it means:** A supplier confirmation has **not been received** within the 35-day window before the tour departure.

**Why it appears:**
- The supplier never replied to the booking request
- Confirmation email was sent to a different email address
- Supplier confirmed verbally but didn't send a written confirmation
- Email was received but not linked to the tour in the system

**Severity depends on time remaining:**
- **10 days or fewer before departure** → 🔴 **High Severity**
- **11–35 days before departure** → 🟡 **Medium Severity**

**What to do:** Immediately follow up with the supplier by phone or email and request written confirmation.

---

## 4. AI Deadline Tracker

### 📅 What Is It?

The **AI Deadline Tracker** scans your inbox emails from suppliers and vendors and **automatically extracts action deadlines** — things like:

- Payment due dates
- Option expiry dates
- Confirmation deadlines
- Cancellation cut-off dates
- Rooming list submission deadlines

Instead of manually reading every email to find these deadlines, the AI reads them for you and shows them in one organised dashboard.

> 🕐 **Automatic Scans:** The AI scans recent inbox emails **twice a day** (along with the Error Insights scheduler at 10:00 AM and 3:00 PM), extracting any new deadlines it finds.

---

## 5. How to Use AI Deadline Tracker

### 📍 Where to Find It
Go to: **Operations Portal → AI Deadline Tracker** (URL: `/Deadline/DueInFiveDays`)

---

### 🖥️ What You See on the Dashboard

#### 🔢 Summary Cards (Top Row)

| Card | What It Means |
|------|---------------|
| **Due Today** | Deadlines that expire **today** — act immediately |
| **Due Tomorrow** | Deadlines expiring **tomorrow** — act before end of day |
| **In 2–5 Days** | Deadlines coming up this week — plan ahead |
| **Overdue** | Deadlines that have **already passed** and were not marked done |

> ⚠️ Overdue cards are highlighted with a **pulsing animation** to catch your attention.

---

#### 🔍 Filters

You can filter the deadline list using:

1. **Day Range** — Show deadlines for the next 5, 10, 15, or 20 days (or "All")
2. **Deadline Type** — Filter by category:
   - 💳 **Payment** — invoice, deposit, balance due
   - ⏳ **Option** — option expiration, hold expiry
   - ✅ **Confirm** — confirmation deadlines, approval by dates
   - ❌ **Cancel** — cancellation cut-off dates
3. **Search** — Type part of the email subject to find a specific email

---

#### 📋 Deadline Table

Each row shows one extracted deadline:

| Column | What It Shows |
|--------|---------------|
| **Email Subject** | The subject line of the email where the deadline was found |
| **Action** | What needs to be done (e.g., "Payment Due", "Option Expires") |
| **Deadline Date** | The actual date by which action is needed, plus the day of week |
| **Urgency** | A colour-coded badge showing how many days are left |
| **Actions** | 📧 Open the email · ✅ Mark as Done |

---

#### ✅ Marking a Deadline as Done

Once you've taken action on a deadline:

1. Click the **"Mark Done"** button on that row
2. The deadline disappears from the active list
3. A green confirmation message appears at the bottom of the screen

This helps your team track what has been actioned and what still needs attention.

---

#### 🔄 Manual Scan

If you've just received an important email and don't want to wait for the next automatic scan:

1. Click the **"Scan Now"** button
2. The AI will scan the most recent emails in the inbox
3. A message will appear: *"Scanned N email(s). Found M deadline(s)"*

---

#### 📄 Rows Per Page

At the bottom of the table, you can choose how many rows to show at once: **10, 25, or 50**.

---

## 6. Deadline Types & Reasons

Here are the **types of deadlines** the AI extracts and **why** they appear in the tracker:

---

### 💳 Payment
**Why it appears:** A supplier email contains a phrase like "payment due by", "balance due", "invoice due", or "deposit required before".

**Examples:**
- "Please arrange payment of £3,200 by **15 June**"
- "Final balance due **30 days before departure**"
- "Deposit of 20% required by **20 May**"

**What to do:** Arrange the payment before the deadline to avoid cancellation or penalties.

---

### ⏳ Option / Hold Expiry
**Why it appears:** A hotel or supplier has placed a booking **on option** (temporary hold) and given a deadline to confirm or release.

**Examples:**
- "Option held until **18 May 2026** — please confirm by then"
- "Hold expires **Friday 22 May**"
- "We can hold these rooms until **end of business Thursday**"

**What to do:** Either confirm the booking before the deadline or inform the supplier you do not need the hold.

---

### ✅ Confirmation Deadline
**Why it appears:** A supplier or partner is asking you to **confirm** something by a specific date.

**Examples:**
- "Please confirm final numbers by **10 June**"
- "We need your confirmation no later than **2 weeks before arrival**"
- "Kindly approve the rooming list by **25 May**"

**What to do:** Send the required confirmation to the supplier before the deadline.

---

### ❌ Cancellation Cut-off
**Why it appears:** A booking has a **free cancellation window** expiring soon, after which penalties apply.

**Examples:**
- "Free cancellation until **14 days before check-in**"
- "Cancellation deadline: **1 June 2026**"
- "Cancel before **31 May** to avoid charges"

**What to do:** If the tour is cancelled or modified, make sure to notify the supplier before this date to avoid charges.

---

### 🛏️ Rooming List
**Why it appears:** The hotel or ground operator needs your **rooming list** (guest names, room assignments) by a specific date.

**Examples:**
- "Please send rooming list by **7 days before arrival**"
- "We require names and room allocation by **20 June**"

**What to do:** Prepare and send the rooming list to the supplier before the stated deadline.

---

### 📝 Booking / Reservation Deadline
**Why it appears:** A supplier needs you to **finalise a reservation** by a certain date.

**Examples:**
- "Last date to book: **30 May 2026**"
- "Reservation must be confirmed by **next Friday**"

**What to do:** Complete the booking or reservation before the deadline.

---

## 7. FAQ

---

**Q: Why didn't the AI find a deadline I know is in an email?**

> The AI looks for clear deadline phrases in the email text. If the deadline was mentioned in an image, PDF attachment, or written in an unusual way, the AI may have missed it. In that case, note the deadline manually or forward the email with the deadline highlighted so it can be reviewed.

---

**Q: The AI found a wrong date — what should I do?**

> Occasionally the AI may extract an incorrect date (e.g., a travel date instead of a payment deadline). Simply use **"Mark Done"** to remove it, and handle the actual deadline separately. If this happens often for a particular type of email, let your manager know so the system can be improved.

---

**Q: An error in Error Insights is wrong — the hotel confirmation was fine. What do I do?**

> If the AI flagged an error that you've checked and it's actually correct, click **"Resolve"** on that error with a note. Resolving doesn't mean ignoring — it means your team has reviewed it and confirmed it's fine.

---

**Q: How often does the AI scan / run automatically?**

> Both tools run automatically **twice a day: 10:00 AM and 3:00 PM**. You can also trigger a manual run anytime using the **"Run Now"** or **"Scan Now"** buttons.

---

**Q: What does "High Severity" mean in Error Insights?**

> High Severity means the issue is **critical and time-sensitive** — usually because the tour is departing very soon and the problem hasn't been fixed. These should be addressed **the same day** they appear.

---

**Q: I resolved an error but it appeared again. Why?**

> If the underlying issue hasn't been fixed in the system (e.g., the voucher still has wrong details), the AI will detect it again on the next run. Make sure to fix the actual booking/voucher/confirmation first, then mark it resolved.

---

**Q: Can I search for errors or deadlines for a specific tour?**

> **Error Insights:** Yes — use the Tour ID filter in the Error Log table.
> **Deadline Tracker:** Yes — use the Search box to type keywords from the email subject.

---

*Last updated: May 2026 | Culture Holidays Operations Team*
