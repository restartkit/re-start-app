# re/start Client Portal — Master Redesign Blueprint
### Version 2.0 · April 2026

---

## Part 1: UI/UX Audit & Redesign Direction

### What's Wrong with V1

The current 7 sprints use the re/start brand colors and Montserrat correctly, but the execution reads as a "well-themed SaaS template" rather than a premium, opinionated product experience. Specific issues:

1. **Flat card syndrome** — Every surface is a white rectangle with a 1px border and subtle shadow. There's no depth hierarchy, no material contrast, no visual tension.

2. **Uniform spacing** — Everything breathes the same. Hero sections feel the same density as form fields. There's no dramatic contrast between "showcase moments" and "work areas."

3. **No brand storytelling** — The "/" slash motif appears in the logo but never extends into the interface. It should be a design system element: dividers, decorative cuts, background patterns, transition shapes.

4. **Missing atmosphere** — The Light Yellow (#F8F6EF) background is correct but used as a flat fill. The restartkit.io website uses layered gradients, soft grain textures, and depth-creating overlaps that make it feel alive.

5. **Generic component shapes** — Every button, input, card, and badge uses the same border-radius. Premium interfaces vary their radii intentionally: pill buttons, squared data tables, rounded avatars, sharp-cornered code blocks.

6. **No motion signature** — Animations exist but are all the same ease-out fade-up. A premium portal needs a motion identity: maybe the "/" slash diagonal as a reveal direction, or a signature spring curve.

---

### Design Direction: "Precision Warmth"

Inspired by the restartkit.io website and the brand guide, the new design language should feel like:

**Apple's spatial precision** meets **a warm, premium consultancy**

Think: the structure and polish of Linear or Vercel's dashboard, but with the warmth and personality of restartkit.io's cream backgrounds, bold Montserrat headlines, and the electric purple "/" slash.

#### Key Principles

- **Depth through layering** — Cards float on a warm canvas with subtle grain. Modals use backdrop blur. Sidebars have frosted glass. Dark sections create drama.
- **The slash as a motif** — The "/" appears as section dividers, decorative background elements, progress indicator shapes, and transition clipping paths.
- **Bold headlines, quiet details** — Large Montserrat Bold headlines (up to 48px) contrast with small, precise 12px metadata. The jump creates hierarchy.
- **Dark mode admin, light mode client** — Admin portal uses a dark theme (professional, dense data). Client portal uses the warm Light Yellow (welcoming, guided).
- **Micro-interactions with purpose** — Buttons have a signature "press" spring. Cards have a 3D tilt on hover. Toggles snap with weight. Progress fills have a satisfying easing.
- **Photography and brand imagery** — Use the mockup style from the brand guide (phone arrays, cup renders, t-shirt shots) as decorative elements in empty states and onboarding screens.

---

### Updated Design Tokens

```
COLORS
──────────────────────────────────────
Primary          #B038FA   Vivid Lavender
Primary Hover    #9A2DE0   Darker lavender
Primary Light    #F3EFFE   Tinted surface
Primary Glow     rgba(176, 56, 250, 0.12)

Dark             #141414   Near-black
Dark Surface     #1C1C1E   Elevated dark
Dark Elevated    #2C2C2E   Cards on dark
Dark Border      #3A3A3C   Borders on dark

Background       #F8F6EF   Warm cream (client portal)
Background Alt   #F3F0E8   Slightly deeper cream
Surface          #FFFFFF   Cards, modals
Surface Muted    #FAFAF8   Subtle card tint

Text Primary     #141414
Text Secondary   #58585A   (warmer than previous #6B6B6B)
Text Tertiary    #8E8E93   (iOS system grey)
Text On Dark     #FFFFFF
Text On Dark Muted  rgba(255,255,255,0.55)

Border           #E5E5EA   (iOS system grey 5)
Border Light     #F2F2F7   (iOS system grey 6)
Divider          rgba(0,0,0,0.06)

Success          #30D158   (iOS green)
Success Light    #E8FAF0
Warning          #FF9F0A   (iOS orange)
Warning Light    #FFF4E6
Error            #FF3B30   (iOS red)
Error Light      #FFF0EF
Info             #0A84FF   (iOS blue)
Info Light       #E8F4FF


TYPOGRAPHY
──────────────────────────────────────
Font Family      Montserrat (all weights 300-800)

Display          800 weight / 48px / -1.5px tracking / 1.08 line-height
H1               700 weight / 32px / -0.8px tracking / 1.15
H2               700 weight / 24px / -0.5px tracking / 1.2
H3               600 weight / 18px / -0.3px tracking / 1.3
Body Large       400 weight / 16px / 0 tracking / 1.6
Body             400 weight / 14px / 0 tracking / 1.55
Body Small       500 weight / 13px / 0 tracking / 1.5
Caption          600 weight / 11px / 0.04em tracking / 1.35
Overline         700 weight / 10px / 0.08em tracking / 1.2 (uppercase)
Button           600 weight / 14px / 0.01em tracking / 1.0
Mono             JetBrains Mono / 400 / 13px (code, API keys, OTP)


SPACING (4px base)
──────────────────────────────────────
2xs: 4px   xs: 8px   sm: 12px   md: 16px
lg: 24px   xl: 32px  2xl: 48px  3xl: 64px  4xl: 96px


RADII
──────────────────────────────────────
sharp: 4px       (badges, code blocks)
sm: 8px          (inputs, small buttons)
md: 12px         (cards, modals)
lg: 16px         (large cards, sections)
xl: 24px         (hero cards, overlays)
2xl: 32px        (page-level containers)
full: 9999px     (pills, avatars, FABs)


SHADOWS
──────────────────────────────────────
ring:     0 0 0 3px rgba(176,56,250,0.12)  (focus states)
xs:       0 1px 2px rgba(0,0,0,0.04)
sm:       0 2px 8px rgba(0,0,0,0.04)
md:       0 4px 16px rgba(0,0,0,0.06)
lg:       0 8px 32px rgba(0,0,0,0.08)
xl:       0 16px 48px rgba(0,0,0,0.1)
purple:   0 4px 20px rgba(176,56,250,0.18)
inner:    inset 0 1px 2px rgba(0,0,0,0.06)  (pressed states)
float:    0 8px 30px rgba(0,0,0,0.12)       (FABs, popovers)


MOTION
──────────────────────────────────────
duration-fast:     120ms  (hover states, toggles)
duration-normal:   200ms  (transitions, fades)
duration-slow:     350ms  (page transitions, modals)
duration-reveal:   600ms  (entrance animations)

ease-default:      cubic-bezier(0.4, 0, 0.2, 1)
ease-out:          cubic-bezier(0.16, 1, 0.3, 1)
ease-spring:       cubic-bezier(0.34, 1.56, 0.64, 1)
ease-bounce:       cubic-bezier(0.68, -0.55, 0.265, 1.55)

Signature motion:  Elements enter from a "/" diagonal (top-right to bottom-left)
Stagger delay:     50ms between siblings


EFFECTS
──────────────────────────────────────
Grain:           Background noise texture at 3% opacity (warm, organic)
Glass:           backdrop-filter: blur(20px) saturate(1.2)
Slash Pattern:   Repeating "/" characters at 2% opacity as background
Dark Gradient:   Linear gradient from #141414 to #1C1C1E at 135deg
Warm Glow:       Radial gradient of purple at 8% opacity for accent areas
```

---

## Part 2: Three Portals (Renamed Architecture)

The system is now split into 3 distinct portals with different themes:

| Portal | URL | Theme | Users |
|--------|-----|-------|-------|
| **Super Admin** | admin.restartkit.io | Dark theme (#141414 base) | System owners, founders |
| **Manager Portal** | manager.restartkit.io | Dark sidebar + light content | Team leads, designers, CRM specialists |
| **Client Portal** | app.restartkit.io | Warm light theme (#F8F6EF base) | Clients going through onboarding |

---

## Part 3: Complete Module List by Portal

### SUPER ADMIN PORTAL (admin.restartkit.io) — 12 pages

| # | Page | Route | Sprint |
|---|------|-------|--------|
| A1 | Admin Dashboard | /admin | S1 |
| A2 | Client List | /admin/clients | S1 |
| A3 | Add Client | /admin/clients/new | S1 |
| A4 | Client Detail (8 tabs) | /admin/clients/[id] | S1 |
| A5 | Admin Chat Inbox | /admin/chat | S2 |
| A6 | AI Config & Prompt Editor | /admin/ai-config | S2 |
| A7 | Team Management | /admin/team | S2 |
| A8 | Settings & Integrations | /admin/settings | S2 |
| A9 | Analytics & Reporting | /admin/analytics | S3 |
| A10 | Webhook Event Log | /admin/webhooks | S3 |
| A11 | Email Template Manager | /admin/emails | S3 |
| A12 | Audit Trail / System Log | /admin/logs | S3 |


### MANAGER PORTAL (manager.restartkit.io) — 8 pages

| # | Page | Route | Sprint |
|---|------|-------|--------|
| M1 | Manager Dashboard | /manager | S4 |
| M2 | My Clients (assigned) | /manager/clients | S4 |
| M3 | Client Workspace | /manager/clients/[id] | S4 |
| M4 | Task Board (Kanban) | /manager/tasks | S4 |
| M5 | Chat Inbox | /manager/chat | S5 |
| M6 | Deliverable Upload & Review | /manager/deliverables | S5 |
| M7 | Time Tracking | /manager/time | S5 |
| M8 | My Profile & Settings | /manager/settings | S5 |


### CLIENT PORTAL (app.restartkit.io) — 28 pages + 7 system components

#### Authentication (3 pages)
| # | Page | Route | Sprint |
|---|------|-------|--------|
| C1 | Login | /login | S6 |
| C2 | OTP Verify | /login/verify | S6 |
| C3 | Expired / Error | /login/expired | S6 |

#### Onboarding (10 pages)
| # | Page | Route | Sprint |
|---|------|-------|--------|
| C4 | Welcome | /onboarding/welcome | S6 |
| C5 | BDQ: Company | /onboarding/bdq/company | S7 |
| C6 | BDQ: Branding | /onboarding/bdq/branding | S7 |
| C7 | BDQ: Marketing | /onboarding/bdq/marketing | S7 |
| C8 | BDQ: Sales | /onboarding/bdq/sales | S7 |
| C9 | Tech Stack Config | /onboarding/tech-stack | S7 |
| C10 | Credentials & Access | /onboarding/credentials | S7 |
| C11 | Review & Submit | /onboarding/review | S7 |
| C12 | AI Processing (wait state) | /onboarding/processing | S8 |
| C13 | Onboarding Complete Confirmation | /onboarding/complete | S8 |

#### Recommendations (6 pages)
| # | Page | Route | Sprint |
|---|------|-------|--------|
| C14 | Recommendations Hub | /recommendations | S8 |
| C15 | Brand Style Selection | /recommendations/brand-style | S8 |
| C16 | Sitemap Selection | /recommendations/sitemap | S8 |
| C17 | UI/UX Template Selection | /recommendations/templates | S8 |
| C18 | HubSpot Workflow Selection | /recommendations/hubspot | S8 |
| C19 | Confirm All Selections | /recommendations/confirm | S8 |

#### Post-Onboarding (9 pages)
| # | Page | Route | Sprint |
|---|------|-------|--------|
| C20 | Project Dashboard | /dashboard | S9 |
| C21 | Task Detail / Review | /dashboard/tasks/[id] | S9 |
| C22 | Full Chat | /chat | S9 |
| C23 | File Gallery | /files | S9 |
| C24 | Notification Center | /notifications | S10 |
| C25 | Client Profile & Settings | /profile | S10 |
| C26 | Help / Knowledge Base | /help | S10 |
| C27 | Satisfaction Survey | /survey | S10 |
| C28 | Data Export (GDPR) | /profile/export | S10 |

#### System-Level Components (7 items)
| # | Component | Sprint |
|---|-----------|--------|
| S1 | Branded Email Templates (5 types) | S10 |
| S2 | Loading Skeletons | S10 |
| S3 | Empty State Illustrations | S10 |
| S4 | 404 / Error Pages | S10 |
| S5 | Session Timeout Warning Modal | S10 |
| S6 | Connection Lost Banner | S10 |
| S7 | First-Time Guided Tour Overlay | S10 |

---

## Part 4: Sprint Plan (10 Sprints)

### SUPER ADMIN (Sprints 1–3)

**Sprint 1: Admin Core** — 4 pages
- A1: Dashboard (metrics cards, activity feed, charts)
- A2: Client List (data table, filters, search, bulk actions, export)
- A3: Add Client (form with validation, invite trigger)
- A4: Client Detail (8-tab view with full data)

**Sprint 2: Admin Tools** — 4 pages
- A5: Chat Inbox (unified inbox, conversation list, quick reply)
- A6: AI Config (prompt editor per category, test panel, token usage, version history)
- A7: Team Management (member list, roles, client assignment matrix)
- A8: Settings (email templates, API keys with status, notifications, branding)

**Sprint 3: Admin Intelligence** — 4 pages
- A9: Analytics (onboarding completion times, drop-off analysis, AI acceptance rates, team workload, revenue by package)
- A10: Webhook Event Log (automation status, success/failed/retry, timestamps)
- A11: Email Template Manager (visual preview, edit, test send)
- A12: Audit Trail (filterable system log with IP, action, entity, user)


### MANAGER PORTAL (Sprints 4–5)

**Sprint 4: Manager Core** — 4 pages
- M1: Dashboard (my assigned clients, upcoming deadlines, workload overview)
- M2: My Clients (filtered view of assigned clients only)
- M3: Client Workspace (project view with phases, tasks, chat, files — all for one client)
- M4: Task Board (Kanban-style: To Do / In Progress / In Review / Done)

**Sprint 5: Manager Tools** — 4 pages
- M5: Chat Inbox (conversations with assigned clients)
- M6: Deliverable Upload & Review (upload assets, attach to tasks, track revision cycles)
- M7: Time Tracking (log hours per client per task, weekly summary)
- M8: Profile & Settings (personal info, notification prefs, theme toggle)


### CLIENT PORTAL (Sprints 6–10)

**Sprint 6: Auth & Welcome** — 4 pages
- C1: Login
- C2: OTP Verify
- C3: Expired / Error
- C4: Welcome (with guided tour overlay for first-time users)

**Sprint 7: Onboarding Core** — 7 pages
- C5–C8: BDQ all 4 sections (Company, Branding, Marketing, Sales)
- C9: Tech Stack Configuration
- C10: Credentials & Access
- C11: Review & Submit

**Sprint 8: AI & Recommendations** — 8 pages
- C12: AI Processing wait state
- C13: Onboarding Complete Confirmation
- C14–C18: Recommendations Hub + 4 category pages
- C19: Confirm Selections

**Sprint 9: Project Space** — 4 pages
- C20: Project Dashboard (redesigned with depth and motion)
- C21: Task Detail / Deliverable Review (comment thread, approve/revise, revision counter)
- C22: Full Chat (redesigned with threading, reactions, file previews)
- C23: File Gallery (organized by category, thumbnails, download)

**Sprint 10: Polish & System** — 5 pages + 7 components
- C24: Notification Center
- C25: Client Profile & Settings (with data export)
- C26: Help / Knowledge Base
- C27: Satisfaction Survey (NPS + open-ended)
- C28: Data Export (GDPR)
- S1–S7: All system components (emails, skeletons, empty states, 404, session timeout, connection lost, guided tour)

---

## Part 5: Build Sequence

```
WEEK 1–2    Sprint 1    Super Admin Core (4 pages)
WEEK 3      Sprint 2    Super Admin Tools (4 pages)
WEEK 4      Sprint 3    Super Admin Intelligence (4 pages)
WEEK 5–6    Sprint 4    Manager Core (4 pages)
WEEK 6      Sprint 5    Manager Tools (4 pages)
WEEK 7      Sprint 6    Client Auth & Welcome (4 pages)
WEEK 8–9    Sprint 7    Client Onboarding (7 pages)
WEEK 9–10   Sprint 8    Client AI & Recs (8 pages)
WEEK 10–11  Sprint 9    Client Project Space (4 pages)
WEEK 11–12  Sprint 10   Client Polish & System (12 items)
```

**Total: 55 pages + 7 system components across 10 sprints**

---

## Part 6: What Changed from V1 to V2

| Aspect | V1 (Sprints 1–7) | V2 (Sprints 1–10) |
|--------|-------------------|---------------------|
| Portals | 1 (combined admin + client) | 3 (Super Admin, Manager, Client) |
| Total pages | 28 | 48 pages + 7 system components |
| Admin pages | 8 (basic) | 12 (with analytics, webhooks, audit) |
| Manager pages | 0 (didn't exist) | 8 (entirely new role) |
| Client pages | 20 | 28 (added profile, files, help, survey, notifications, task detail) |
| System components | 0 | 7 (emails, skeletons, empty states, 404, etc.) |
| Admin theme | Light (same as client) | Dark theme (distinct identity) |
| Client theme | Flat white cards on cream | Layered, textured, with grain and "/" motif |
| Motion | Generic fade-up | Signature "/" diagonal reveals, spring physics |
| Typography | Montserrat only, uniform sizes | Montserrat with dramatic scale contrast + JetBrains Mono for code |
| Colors | Brand palette only | Expanded with iOS-inspired system colors |
| Components | Basic cards and inputs | Material hierarchy with depth, glass, grain, shadows |
| Slash motif | Logo only | Extended to dividers, backgrounds, transitions, decorative elements |

---

*This document is the source of truth for the V2 redesign. Every sprint prototype should reference this for tokens, patterns, and page assignments.*

**re/start** · Built for growth.
