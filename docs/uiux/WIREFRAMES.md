# Wireframes

**Status:** Proposal v0.1 — not approved. Design only; see `README.md`.

Low-fidelity layout only. Widths are characters, not pixels; the 360 px behaviour is described in `RESPONSIVE.md`. Annotations in `( )` are notes, not UI text.

## 1. Search — desktop

```text
┌────────────────────────────────────────────────────────────────┐
│ Demo only: all railway data and payments are fictional.        │
├────────────────────────────────────────────────────────────────┤
│ RailDemo      Search   My bookings                 Sign in     │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│   Book a fictional journey                                     │
│   One-way demo services. No real railway data.                 │
│                                                                │
│   ┌───────────────┬───────────────┬──────────────┬───────────┐ │
│   │ From          │ To            │ Travel date  │           │ │
│   │ Demo Central  │ Demo Port   ▾ │ 05 Dec 2026  │  Search   │ │
│   └───────────────┴───────────────┴──────────────┴───────────┘ │
│   (swap ⇄ between From and To, aligned to the field edge)      │
│                                                                │
│   Demo stations: Demo Central · Demo Junction · Demo Bridge ·  │
│   Demo Port                                                    │
└────────────────────────────────────────────────────────────────┘
```

## 2. Search — mobile (360 px)

```text
┌──────────────────────────┐
│ Demo only: fictional     │
│ data and payments.       │
├──────────────────────────┤
│ RailDemo          ☰      │
├──────────────────────────┤
│ Book a fictional journey │
│                          │
│ From                     │
│ ┌──────────────────────┐ │
│ │ Demo Central       ▾ │ │
│ └──────────────────────┘ │
│ To                       │
│ ┌──────────────────────┐ │
│ │ Demo Port          ▾ │ │
│ └──────────────────────┘ │
│ Travel date              │
│ ┌──────────────────────┐ │
│ │ 05 Dec 2026          │ │
│ └──────────────────────┘ │
│ ┌──────────────────────┐ │
│ │       Search         │ │
│ └──────────────────────┘ │
└──────────────────────────┘
```

## 3. Results

```text
┌────────────────────────────────────────────────────────────────┐
│ Demo only: all railway data and payments are fictional.        │
├────────────────────────────────────────────────────────────────┤
│ Demo Central → Demo Port · Fri 05 Dec        [Change search]   │
├────────────────────────────────────────────────────────────────┤
│ 3 services                              Class: (All) (Snigdha) │
│                                                                │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ 08:30 → 12:10   3h 40m        Demo Intercity 1 · T-104     │ │
│ │ Demo Central      Demo Port                                │ │
│ │                                                            │ │
│ │  Shovon  BDT 850   · 12 left    Snigdha  BDT 1,450 · 42 left│ │
│ │                                                  Open  →    │ │
│ └────────────────────────────────────────────────────────────┘ │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ 14:00 → 18:05   4h 05m        Demo Intercity 2 · T-108     │ │
│ │ ...                          Snigdha  BDT 1,450 · Sold out │ │
│ └────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────┘
```

## 4. Schedule detail and seat selection — desktop

```text
┌────────────────────────────────────────────────────────────────┐
│ Demo only: all railway data and payments are fictional.        │
├────────────────────────────────────────────────────────────────┤
│ ← Results    Demo Central → Demo Port · Fri 05 Dec 2026        │
├──────────────────────────────────────────┬─────────────────────┤
│ Demo Intercity 1 · T-104                 │ Your selection      │
│ 08:30 → 12:10 · 3h 40m                   │                     │
│ Availability confirmed only at payment.  │ Class    Snigdha    │
│ No seat is held during checkout.         │ Seats    C1-12A     │
│                                          │          C1-12B     │
│ (Shovon) (Snigdha) (AC Berth)            │ Fare     BDT 1,450  │
│  850      1,450     2,100                │ × 2                 │
│  12 left  42 left   6 left               │ ─────────────────── │
│                                          │ Total    BDT 2,900  │
│ Coach C1                                 │                     │
│  ┌────────────────────────────────────┐  │ ┌─────────────────┐ │
│  │ [1A] [1B]  ┆  [1C] [1D]            │  │ │    Continue     │ │
│  │ [2A] [2B]  ┆  [2C] [2D]            │  │ └─────────────────┘ │
│  │ ...                                │  │ 2 of 6 selected     │
│  └────────────────────────────────────┘  │                     │
│  ■ Available  ▣ Selected  ▨ Booked  –   │                     │
│                                          │                     │
│ Coach C2  (scrolls with the map)         │                     │
└──────────────────────────────────────────┴─────────────────────┘
```

## 5. Seat map close-up

```text
                 Coach C1
   ┌─────────────────────────────────────┐
   │  [1A] [1B]   ┆   [1C] [1D]          │
   │  [2A] [2B]   ┆   [2C] [2D]          │
   │  [3A] [3B]   ┆   [3C] [3D]          │
   │  [4A] [4B]✓  ┆   [4C] [4D]✓         │   ✓ selected
   │  [5A] [5B]✕  ┆   [5C] [5D]          │   ✕ booked
   │  [6A] [6B]–  ┆   [6C] [6D]          │   – unavailable
   │  [7A] [7B]✕  ┆   [7C] [7D]          │
   │  [8A] [8B]   ┆   [8C] [8D]          │
   └─────────────────────────────────────┘
   ■ Available   ▣ Selected   ▨ Booked   – Unavailable
   (each seat is a button with aria-pressed; the aisle is not a control)
```

## 6. Passenger details

```text
┌────────────────────────────────────────────────────────────────┐
│ RailDemo                                        Sign out       │
├────────────────────────────────────────────────────────────────┤
│ (1 Seats) ─── (2 Passengers) ─── (3 Payment)   Expires 27:31   │
├──────────────────────────────────────────┬─────────────────────┤
│ Who is travelling?                       │ Demo Intercity 1    │
│ One name and age per seat.               │ Fri 05 Dec · 08:30  │
│                                          │ Snigdha · C1        │
│ ┌──────────────────────────────────────┐ │ C1-12A, C1-12B      │
│ │ Seat C1-12A · window · Coach C1      │ │ ─────────────────── │
│ │ Name                                 │ │ Total  BDT 2,900    │
│ │ ┌──────────────────────────────────┐ │ │                     │
│ │ │ Demo Passenger A                 │ │ │ [Continue to        │
│ │ └──────────────────────────────────┘ │ │  payment]           │
│ │ Age                                  │ │                     │
│ │ ┌──────────────────────────────────┐ │ │ [Back to seats]     │
│ │ │ 34                               │ │ │                     │
│ │ └──────────────────────────────────┘ │ │                     │
│ └──────────────────────────────────────┘ │                     │
│ ┌──────────────────────────────────────┐ │                     │
│ │ Seat C1-12B · aisle · Coach C1       │ │                     │
│ │ ...                                  │ │                     │
│ └──────────────────────────────────────┘ │                     │
└──────────────────────────────────────────┴─────────────────────┘
```

## 7. Payment

```text
┌────────────────────────────────────────────────────────────────┐
│ (1 Seats) ─── (2 Passengers) ─── (3 Payment)   Expires 26:04   │
├──────────────────────────────────────────┬─────────────────────┤
│ Review                                   │ Total  BDT 2,900.00 │
│ Demo Intercity 1 · Fri 05 Dec · 08:30    │ Snigdha · 2 seats   │
│ Demo Central → Demo Port                 │                     │
│ C1-12A  Demo Passenger A (34)            │ [Pay BDT 2,900]     │
│ C1-12B  Demo Passenger B (29)            │ [Simulate a decline]│
│                                          │                     │
│ ┌──────────────────────────────────────┐ │                     │
│ │ ⓘ Simulated payment. No card is      │ │                     │
│ │   requested and no money moves.      │ │                     │
│ │                                      │ │                     │
│ │ Amount due        BDT 2,900.00      │ │                     │
│ │                                      │ │                     │
│ │ [ Pay BDT 2,900 ]                    │ │                     │
│ │ [ Simulate a decline ]               │ │                     │
│ └──────────────────────────────────────┘ │                     │
└──────────────────────────────────────────┴─────────────────────┘
```

## 8. Payment conflict (replaces the payment panel)

```text
┌──────────────────────────────────────────────────────────────┐
│ ⚠ Seats no longer available                                  │
│                                                              │
│ Seat C1-12B was booked by another passenger before your      │
│ payment completed. Nothing was charged and no booking was    │
│ created. Your passenger details are saved.                   │
│                                                              │
│ [ Choose different seats ]   [ Abandon checkout ]            │
└──────────────────────────────────────────────────────────────┘
```

## 9. Confirmation

```text
┌────────────────────────────────────────────────────────────────┐
│ Demo only: all railway data and payments are fictional.        │
├────────────────────────────────────────────────────────────────┤
│                        ✓                                       │
│                 Booking confirmed                              │
│                                                                │
│   ┌────────────────────────────────────────────────────────┐   │
│   │ Booking reference                                      │   │
│   │ RT-7K2M9Q                                      [Copy]  │   │
│   │                                                        │   │
│   │ Demo Intercity 1 · T-104       Fri 05 Dec 2026         │   │
│   │ Demo Central 08:30  →  Demo Port 12:10                 │   │
│   │ Snigdha · Coach C1 · Seats C1-12A, C1-12B              │   │
│   │ Demo Passenger A, Demo Passenger B                     │   │
│   │ Total BDT 2,900.00 · Paid with simulated payment       │   │
│   └────────────────────────────────────────────────────────┘   │
│                                                                │
│   [ View ticket ]   [ My bookings ]   [ Print ticket ]         │
│   Free cancellation until departure.                           │
└────────────────────────────────────────────────────────────────┘
```

## 10. Ticket (screen and print)

```text
┌────────────────────────────────────────────────────────────────┐
│ Demo ticket · not valid for travel                             │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ RailDemo demo ticket                  RT-7K2M9Q            │ │
│ │ ────────────────────────────────────────────────────────── │ │
│ │ Demo Intercity 1 · T-104              Fri 05 Dec 2026      │ │
│ │ Demo Central  08:30   →   Demo Port  12:10                 │ │
│ │ Snigdha · Coach C1                                         │ │
│ │                                                            │ │
│ │ Seat C1-12A   Demo Passenger A   34                        │ │
│ │ Seat C1-12B   Demo Passenger B   29                        │ │
│ │                                                            │ │
│ │ Total BDT 2,900.00 · Simulated payment                     │ │
│ │ All data is fictional. No real railway or payment service. │ │
│ └────────────────────────────────────────────────────────────┘ │
│ [ Print ]                                                      │
└────────────────────────────────────────────────────────────────┘
```

## 11. Bookings list

```text
┌────────────────────────────────────────────────────────────────┐
│ My bookings                                                    │
│ (All) (Awaiting payment) (Confirmed) (Cancelled) (Expired)     │
│                                                                │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ ● Confirmed                     RT-7K2M9Q                  │ │
│ │ Demo Central → Demo Port · Fri 05 Dec · 08:30              │ │
│ │ 2 seats · BDT 2,900.00                  View ticket  →     │ │
│ └────────────────────────────────────────────────────────────┘ │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ ◐ Awaiting payment              No reference yet           │ │
│ │ Demo Junction → Demo Port · Sat 06 Dec · 09:00             │ │
│ │ 1 seat · BDT 800.00            Resume checkout  →          │ │
│ └────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────┘
```

## 12. Admin schedules — list and editor

```text
┌────────────┬───────────────────────────────────────────────────┐
│ ADMIN      │ Schedules                          [+ New]       │
│            │ Date [05 Dec] Route [All] Status [Active]        │
│ Schedules  │ ┌───────────────────────────────────────────────┐ │
│ Bookings   │ │ Date    Dep   Train  Route    Status  Bkg  ⋯ │ │
│            │ │ 05 Dec  08:30 T-104  DHK-CTG  Active   12  ⋯ │ │
│ Exit admin │ │ 05 Dec  14:00 T-108  DHK-CTG  Active    3  ⋯ │ │
│            │ └───────────────────────────────────────────────┘ │
└────────────┴───────────────────────────────────────────────────┘

Editor
┌────────────────────────────────────────────────────────────────┐
│ ← Schedules      Edit schedule · 05 Dec 2026                   │
│ Train [Demo Intercity 1 ▾]   Route [Demo Central–Port ▾]       │
│ Departure [08:30]  Arrival 12:10 (derived)                     │
│ ⓘ Time and route are locked while pending or confirmed         │
│   bookings exist.                                              │
│ Fares                        Class      Fare (BDT)             │
│                              Shovon     850.00                 │
│                              Snigdha    1,450.00               │
│ Inventory  2 coaches · 120 seats         [Manage seats]        │
│ [Save changes]   [Archive]                                     │
└────────────────────────────────────────────────────────────────┘
```

## 13. Admin booking detail

```text
┌────────────┬───────────────────────────────────────────────────┐
│ ADMIN      │ ← Bookings            RT-7K2M9Q     ● Confirmed   │
│            │ Demo Passenger A · created 04 Dec 2026 18:22      │
│ Schedules  │ ─────────────────────────────────────────────────  │
│ Bookings   │ Journey   Demo Central 08:30 → Demo Port 12:10    │
│            │ Seats     C1-12A / C1-12B · Snigdha · BDT 2,900   │
│ Exit admin │ Payments  SUCCEEDED  2,900.00  simulated           │
│            │ Refunds   none                                    │
│            │ Audit     checkout → confirmed → ticket issued     │
│            │ (read-only: no refund or capture controls)         │
└────────────┴───────────────────────────────────────────────────┘
```
