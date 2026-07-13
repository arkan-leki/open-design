# IQ Job Finder — Full UI Overhaul Plan

## Intent
Comprehensive UI overhaul of the jobseeker React Native/Expo app: redesign the home screen to match the LinkedIn-style reference image, fix 4 structural issues (tabs, navigation, card noise, color system), and clean up the overall UX.

---

## Part A: Home Screen Redesign (Reference Image Match)

### Reference Image Analysis
1. **Header**: Profile avatar (initials circle) + "Hello, John! 👋" + notification bell with red "3" badge
2. **Summary Dashboard Cards** (horizontal scroll):
   - Profile Strength: circular progress ring (85%), "Strong" label
   - Applications: briefcase icon, "12", "Active" subtitle
   - Assessment: checkmark icon, "85%", "Completed" subtitle
3. **Search Bar**: Search icon + placeholder + mic icon (already matches)
4. **Quick Actions**: Jobs, Companies, Profile tiles (keep)
5. **Job Cards**: Logo + title + company + inline meta + skill chips + time posted + bookmark + Easy Apply

### 1. Header & Welcome Bar
- `flexDirection: 'row'`, center, space between
- Left: Profile avatar (40px circle, navy bg, white initials) from `profile.avatar_url` or initials fallback
- Center: "Hello, {firstName}! 👋" — extract first name from `profile.full_name`
- Right: Bell icon with red dot badge (hardcode "3" for now)
- Background: `c.card` with bottom border `c.border`

### 2. Summary Dashboard Cards (Horizontal Scroll)
Replace: Quick Actions tiles + Assessment Prompt + Match Score card

**Container**: Horizontal `ScrollView`, `showsHorizontalScrollIndicator={false}`, padding horizontal 16

**Card 1 — Profile Strength**:
- Width: 160px, rounded 16px, `c.card` bg, `c.border` border
- ScoreRing SVG (employability %), "Profile Strength" label, "Strong" / "Good" / "Needs work" subtitle
- Tappable → `/(tabs)/profile`

**Card 2 — Applications**:
- Width: 140px, rounded 16px
- Briefcase icon in navy circle, count (bold 24px), "Applications" label, "Active" subtitle
- Tappable → `/(tabs)/jobs`

**Card 3 — Assessment**:
- Width: 140px, rounded 16px
- Checkmark icon in teal circle, percentage (bold 24px), "Assessment" label, "Completed" / "Pending"
- Tappable → `/(tabs)/improve`

### 3. Search Bar — Keep As-Is

### 4. Quick Actions — Keep Below Dashboard

### 5. Job Cards — Redesigned (see Part C for details)

### 6. Bottom Sheet — Keep As-Is

---

## Part B: 4 Structural Fixes

### Fix 1: Tabs Structure — De-Claustrophobize
**Problem**: Jobs tab forces 4 dense views (Jobs, Companies, Saved, Applied) into one screen with tabs-inside-tabs.

**Change**:
- **Strip Saved and Applied from `jobs.tsx`** — remove the "saved" and "applications" tab views entirely
- **Move Saved and Applied to `profile.tsx`** as user history lists (new sections below existing content)
- **Jobs tab** becomes 2-tab only: Jobs + Companies
- **Jobs tab bar**: 2 tabs instead of 4 — cleaner, less claustrophobic

**Files**:
| File | Change |
|---|---|
| `app/(tabs)/jobs.tsx` | Remove `saved` and `applications` tabs, simplify to 2-tab layout |
| `app/(tabs)/profile.tsx` | Add "Saved Jobs" and "Applications" sections at bottom |

### Fix 2: Broken Navigation — Dead Links
**Problem**: `home.tsx` and `job/[id].tsx` reference `/(tabs)/quiz` which doesn't exist.

**Change**: Replace all `/(tabs)/quiz` with `/assessment` (the actual stack modal route).

**Files affected**:
| File | Line(s) | Current | Fix |
|---|---|---|---|
| `app/(tabs)/home.tsx` | 96 | `router.push('/(tabs)/quiz')` | `router.push('/assessment')` |
| `app/job/[id].tsx` | 272 | `router.push('/(tabs)/quiz')` | `router.push('/assessment')` |
| `app/assessment.tsx` | 62 | `router.replace('/(tabs)/quiz')` | `router.replace('/(tabs)/improve')` |

### Fix 3: Visual Noise in Job Cards
**Problem**: Location, salary, job type, and skills all look like identical colored background pills — eye can't skim data.

**Change**:
- **Flatten meta into single inline line**: `Remote • Full-time • $1,200` — light text, no background, separated by dot markers
- **Save background pill tags strictly for technical skills**: React Native, FastAPI, Python, etc.
- Remove `c.pillBg` usage from location/salary/job-type tags
- Keep pill style only for skill chips on job cards

**Before**: 4 separate colored pills for location, type, salary, skills
**After**: 1 line of muted text (`Remote • Full-time • $1,200`) + 2-3 skill pills below

### Fix 4: Color System Identity Crisis
**Problem**: Navy Blue (#042c6a) used for everything — layout, actions, alerts, badges. UI feels static and muddy.

**Change — Role separation**:
| Color | Role | Usage |
|---|---|---|
| **Navy** `#042c6a` | **Layout & Structure** | Card borders, header backgrounds, tab bar, section dividers, stable surfaces |
| **Cyan** `#52beed` | **Action & Interaction** | Active tab icons, primary buttons, progress sliders, interactive states, CTAs |

**Specific changes**:
- Tab bar active icon → `c.cyan` (currently `c.navy`)
- Primary "Easy Apply" / "Apply Now" buttons → `c.cyan` bg (currently `c.navy`)
- Progress bars → `c.cyan` fill (currently `c.navy`)
- Active assessment option border → `c.cyan` (currently `c.accent` which maps to navy)
- Quick action icon accents → keep as-is (they already use navy/teal/cyan variety)
- Cards, section backgrounds, dividers → stay `c.navy` (structural)

**Files**:
| File | Change |
|---|---|
| `constants/colors.ts` | Update `accent` and `tabBarActive` tokens to `c.cyan` for action role |
| `app/(tabs)/_layout.tsx` | Tab active tint becomes cyan |
| `app/(tabs)/home.tsx` | Apply buttons, progress bars → cyan |
| `app/(tabs)/jobs.tsx` | Apply buttons, active tab border → cyan |
| `app/job/[id].tsx` | Apply button → cyan |
| `app/assessment.tsx` | Next/Submit buttons, progress fill → cyan |

---

## Part C: Job Card Redesign (Detailed)

### Current card structure:
```
[Logo] [Title]
       [Company]
[📍 Location]          [💰 Salary]
[--------- footer ---------]
[85% Match]    [Easy Apply]
```

### New card structure:
```
[Logo] [Title]                    [🔖]
       [Company]
       Remote • Full-time • $1,200    ← flat inline text, no pills
[React Native] [FastAPI]              ← skill pills only
[2h ago]                  [Easy Apply]
```

**Changes**:
- Location, job type, salary → single line of `c.secondary` text with `•` separators
- Skill chips → horizontal row of pills (top 3 skills from `job_skills`)
- Bookmark icon → top-right corner, toggle save state
- Time posted → relative time from `created_at` ("2h ago", "3d ago", "1mo ago")
- Remove: match badge from card footer
- Keep: company logo, title, company name, Easy Apply button

### Time Ago Utility (inline)
```typescript
function timeAgo(dateStr: string): string {
  const diff = Date.now() - new Date(dateStr).getTime()
  const mins = Math.floor(diff / 60000)
  if (mins < 60) return `${mins}m ago`
  const hrs = Math.floor(mins / 60)
  if (hrs < 24) return `${hrs}h ago`
  const days = Math.floor(hrs / 24)
  if (days < 30) return `${days}d ago`
  const months = Math.floor(days / 30)
  return `${months}mo ago`
}
```

---

## Data Fetching Changes

Current `useEffect` in `home.tsx` needs:
- `appCount`: applications count query
- `savedJobIds`: saved_jobs Set for bookmark state
- `job_skills`: fetch per-job or modify RPC
- Notification count: hardcode to 3

In `jobs.tsx` (after simplifying to 2 tabs):
- Remove saved_jobs and applications queries
- Keep jobs and companies queries only

In `profile.tsx` (after adding history):
- Add saved_jobs query with job/company joins
- Add applications query with job/company/status joins

---

## Dependencies
| Package | Purpose |
|---|---|
| `react-native-svg` | Circular progress ring for Profile Strength card |

---

## Files Modified
| File | Changes |
|---|---|
| `app/(tabs)/home.tsx` | Full redesign + fix quiz route + cyan actions |
| `app/(tabs)/jobs.tsx` | Strip Saved/Applied tabs → 2-tab only + fix card meta + cyan actions |
| `app/(tabs)/profile.tsx` | Add Saved Jobs + Applications history sections |
| `app/job/[id].tsx` | Fix quiz route + flatten card meta + cyan apply button |
| `app/assessment.tsx` | Fix submit redirect + cyan submit button |
| `constants/colors.ts` | Update accent/tabBarActive to cyan for action role |

## Files Created
| File | Purpose |
|---|---|
| `src/components/ScoreRing.tsx` | Reusable SVG circular progress component |

---

## Implementation Order
1. Update `constants/colors.ts` — shift accent tokens to cyan for actions
2. Install `react-native-svg`
3. Create `ScoreRing.tsx` component
4. Fix broken `/(tabs)/quiz` routes (3 files, quick find-replace)
5. Update `constants/colors.ts` tab bar active tint
6. Rewrite `home.tsx` — header, dashboard cards, fixed routes
7. Simplify `jobs.tsx` — strip Saved/Applied, clean card meta
8. Update `profile.tsx` — add Saved Jobs + Applications sections
9. Update `job/[id].tsx` — flatten meta, cyan apply button
10. Update `assessment.tsx` — fix submit redirect, cyan button
11. Test light/dark mode on all changes
12. Verify with `npx expo start`

---

## Open Questions
- Notification count: hardcode "3" or skip until notifications table exists?
- Skill chips on home job cards: fetch per-job (N+1) or modify `recommend_jobs` RPC?
- Saved Jobs in profile: show as compact list or full job cards?

## Provenance

Formalized by Open Design from candidate c75834f0-1cef-4137-ab55-080ccfb460ef.
