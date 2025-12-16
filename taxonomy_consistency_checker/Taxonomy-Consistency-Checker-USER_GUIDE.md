# Taxonomy Consistency Checker - User Guide

A Google Sheets sidebar tool that helps maintain clean, consistent taxonomy data across the category sheets.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Understanding the Sidebar](#understanding-the-sidebar)
3. [Category Checks](#category-checks)
4. [Domain Checks](#domain-checks)
5. [Actions - Fixing Issues](#actions---fixing-issues)
6. [Settings & Tools](#settings--tools)
7. [The Concerns Sheet](#the-concerns-sheet)
8. [Common Workflows](#common-workflows)
9. [Tips & Best Practices](#tips--best-practices)

---

## Getting Started

### Opening the Tool

1. Open your Google Sheet containing taxonomy data
2. Go to **Extensions** → **Taxonomy Checker** → **Open Sidebar**
3. The sidebar will appear on the right side of your screen

### Quick Overview

```
┌─────────────────────────────────────┐
│  🏠 Taxonomy Checker                │
├─────────────────────────────────────┤
│  [▶ Run All Checks]                 │  ← Quick action button
├─────────────────────────────────────┤
│  ▼ Category Checks     [Within]     │  ← Check within each sheet
│  ▶ Domain Checks       [Cross]      │  ← Check across sheets
│  ▶ Settings                         │  ← Additional tools
│  ▶ Actions             [3]          │  ← Apply fixes
│  ▶ History                          │  ← Past runs
└─────────────────────────────────────┘
```

---

## Understanding the Sidebar

The sidebar has **5 main sections**, each with a specific purpose:

| Section | Badge | Purpose |
|---------|-------|---------|
| **Category Checks** | `Within` | Find issues within a single category sheet |
| **Domain Checks** | `Cross` | Find inconsistencies across related categories |
| **Settings** | — | Additional tools (token length, links, dash casing) |
| **Actions** | `Number` | Review and apply fixes from the Concerns sheet |
| **History** | — | View past check runs |

Click any section header to **expand** or **collapse** it.

---

## Category Checks

### What It Does

Scans individual category sheets for internal inconsistencies:

```
┌──────────────────────────────────────────────────────────┐
│                    CATEGORY CHECK                        │
│                                                          │
│    ┌─────────────┐                                       │
│    │   Tops      │  ← Scans this sheet alone             │
│    │   Sheet     │                                       │
│    └─────────────┘                                       │
│           │                                              │
│           ▼                                              │
│    Finds issues like:                                    │
│    • Same display → different tokens                     │
│    • Same token → different displays                     │
│    • Duplicate value pairs across attributes             │
│    • Separator variants (-, _, space)                    │
│    • Missing dependency values                           │
└──────────────────────────────────────────────────────────┘
```

### How to Use

1. **Expand** the Category Checks section
2. **Select categories** you want to check:
   - Use the search box to filter
   - Click individual checkboxes
   - Or use "Select all" / "Clear all"
3. (Optional) Check **"Highlight issues in source sheets"** to color-code problems
4. Click **"Run Check"**

### What Gets Flagged

| Issue Type | Severity | Example |
|------------|----------|---------|
| **Duplicate display, different tokens** | 🔴 Critical | "V-Neck" has tokens `v_neck` AND `vneck` |
| **Same token, multiple displays** | 🔴 Critical | Token `crew` shows as "Crew" AND "Crew Neck" |
| **Duplicate pair across attributes** | 🟡 Warning | "Cotton" appears in both Fabric AND Material |
| **Separator variants** | 🟡 Warning | `v_neck` vs `v-neck` vs `vneck` |
| **Missing dependency** | 🟡 Warning | "Lining Style" requires "Type = Blazers" but it's missing |

---

## Domain Checks

### What It Does

Compares categories that belong to the same domain to ensure consistency:

```
┌──────────────────────────────────────────────────────────┐
│                     DOMAIN CHECK                         │
│                                                          │
│    Domain: "Apparel"                                     │
│    ┌─────────┐  ┌─────────┐  ┌─────────┐                 │
│    │  Tops   │  │ Dresses │  │  Pants  │                 │
│    └────┬────┘  └────┬────┘  └────┬────┘                 │
│         │            │            │                      │
│         └────────────┼────────────┘                      │
│                      │                                   │
│                      ▼                                   │
│              Compares across all three:                  │
│              • Token conflicts                           │
│              • Case inconsistencies                      │
│              • Missing values                            │
└──────────────────────────────────────────────────────────┘
```

### How to Use

1. **Expand** the Domain Checks section
2. **Configure your domains** (if not already done):
   - Enter a domain name (e.g., "Apparel")
   - List categories that belong together (e.g., "Tops, Dresses, Pants")
   - Optionally specify attributes to focus on
3. **Check the boxes** next to domains you want to scan
4. Click **"Run Domain Checks"**

### Adding a New Domain

```
Domain name:     [Apparel                    ]
Categories:      [Tops, Dresses, Pants       ]
Attributes:      [Neckline, Sleeve Style     ]  ← Optional
                 [Add Domain]
```

### What Gets Flagged

| Issue Type | Severity | Example |
|------------|----------|---------|
| **Cross-category token conflict** | 🔴 Critical | "V-Neck" → `v_neck` in Tops, `vneck` in Dresses |
| **Cross-category display conflict** | 🟡 Warning | Token `crew` shows as "Crew" in Tops, "Crew Neck" in Dresses |
| **Cross-category case inconsistency** | 🟡 Warning | "V-Neck" in Tops vs "V-neck" in Dresses |
| **Value missing in some categories** | 🟡 Warning | "Halter" exists in Tops but not in Dresses |

---

## Actions - Fixing Issues

### Overview

After running checks, you can **fix issues directly** from the Actions section. The tool reads your selections from the Concerns sheet and lets you apply them.

```
┌──────────────────────────────────────────────────────────┐
│                    ACTIONS WORKFLOW                      │
│                                                          │
│   1. Run Checks                                          │
│         │                                                │
│         ▼                                                │
│   2. Review Concerns Sheet                               │
│         │                                                │
│         ├──→ Check ☑ boxes for values to migrate         │
│         │                                                │
│         └──→ Select from ▾ dropdowns for case fixes      │
│         │                                                │
│         ▼                                                │
│   3. Open Actions Section in Sidebar                     │
│         │                                                │
│         ▼                                                │
│   4. Select which actions to apply                       │
│         │                                                │
│         ▼                                                │
│   5. Click "Migrate Selected" or "Apply Selected"        │
│         │                                                │
│         ▼                                                │
│   6. Changes logged in "Migration Log" sheet             │
└──────────────────────────────────────────────────────────┘
```

### Migrate Missing Values

For issues like "Value missing in some categories":

1. In **Concerns sheet**: Check the ☑ checkbox in the Action column
2. In **Sidebar Actions**: The pending migrations appear grouped by domain/category
3. **Select** which ones to apply using checkboxes
4. Click **"Migrate Selected"**

**Result:** Values are copied from source categories to target categories.

### Standardize Case

For issues like "Cross-category case inconsistency":

1. In **Concerns sheet**: Select your preferred casing from the ▾ dropdown
2. In **Sidebar Actions**: The pending case fixes appear grouped
3. **Select** which ones to apply
4. Click **"Apply Selected"**

**Result:** All categories are updated to use the selected casing.

### The Selection Interface

```
┌─────────────────────────────────────┐
│ Migrate Missing Values          [3] │
├─────────────────────────────────────┤
│ ☑ Domain: Apparel               [2] │  ← Group header (select all)
│   ☑ pattern: Heathered, Cable Knit  │
│     2 value(s) to migrate           │
│   ☑ neckline: Halter                │
│     1 value(s) to migrate           │
│ ☐ Domain: Footwear              [1] │
│   ☐ material: Suede                 │
├─────────────────────────────────────┤
│ Selected: 2 actions                 │
│ [Migrate Selected]                  │
└─────────────────────────────────────┘
```

---

## Settings & Tools

### Check Attribute Token Lengths

Finds attribute headers in row 6 where the token name is too long.

- **Max length:** Default is 30 characters
- Only checks headers like `{token_name}`, not data values
- Example: `{extremely_long_attribute_name_here}` would be flagged if >30 chars

### Remove Hyperlinks

Removes hyperlinks from cells while keeping the text.

1. Select categories in the Category Checks section
2. Click **"Find Links"** to preview
3. Click **"Remove Links"** to clean them

### Standardize Dash Casing

Fixes inconsistent capitalization after dashes in display names:

| Before | After |
|--------|-------|
| Semi-Sheer | Semi-sheer |
| All-Day Hold | All-day Hold |
| Hair-Like Detail | Hair-like Detail |

1. Select categories
2. Click **"Find Issues"** to preview
3. Click **"Standardize"** to apply

**All changes are logged** in the Migration Log sheet.

---

## The Concerns Sheet

### Understanding the Layout

When you run checks, issues are written to the **Concerns** sheet:

```
┌────┬──────────┬────────┬──────────┬─────────────────────────────────┬───────────┬────────┬────────┬────────┬─────────────────────┬────────┬────────┐
│ ID │ Severity │ Scope  │ Category │ Issue                           │ Attribute │ Value  │ Token  │ Source │ Details             │ Status │ Action │
├────┼──────────┼────────┼──────────┼─────────────────────────────────┼───────────┼────────┼────────┼────────┼─────────────────────┼────────┼────────┤
│ 1  │ Critical │ Domain │ Tops     │ Cross-category token conflict   │ neckline  │ V-Neck │ vneck  │ [Link] │ Different tokens... │ Open   │        │
│ 2  │ Warning  │ Domain │ Dresses  │ Value missing in some categories│ pattern   │ Floral │        │ [Link] │ Missing in: Tops    │ Open   │ ☑      │
│ 3  │ Warning  │ Domain │ Apparel  │ Cross-category case inconsist...│ neckline  │ V-Neck │ v_neck │ [Link] │ Select preferred... │ Open   │ ▾      │
└────┴──────────┴────────┴──────────┴─────────────────────────────────┴───────────┴────────┴────────┴────────┴─────────────────────┴────────┴────────┘
```

### Column Descriptions

| Column | Description |
|--------|-------------|
| **ID** | Unique identifier for the issue |
| **Severity** | 🔴 Critical, 🟡 Warning, or 🔵 Info |
| **Scope** | "Category" (within-sheet) or "Domain" (cross-sheet) |
| **Category** | Which category sheet(s) are affected |
| **Issue** | Type of problem found |
| **Attribute** | The attribute column where the issue exists |
| **Value** | The display value involved |
| **Token** | The token value involved |
| **Source** | Clickable link to the cell in the source sheet |
| **Details** | Additional context about the issue |
| **Status** | Open, In Progress, Resolved, Won't Fix, or Reopened |
| **Action** | ☑ Checkbox (for migrations) or ▾ Dropdown (for case fixes) |

### Status Workflow

```
     ┌──────┐
     │ Open │ ←──────────────────────────────┐
     └──┬───┘                                │
        │                                    │
        ▼                                    │
  ┌─────────────┐                            │
  │ In Progress │                            │ (Issue reappears)
  └──────┬──────┘                            │
         │                                   │
    ┌────┴────┐                              │
    ▼         ▼                              │
┌──────────┐  ┌───────────┐           ┌──────────┐
│ Resolved │  │ Won't Fix │           │ Reopened │
└──────────┘  └───────────┘           └──────────┘
```

If you mark an issue as "Resolved" but it reappears in a future check, it will be marked as "Reopened".

---

## Common Workflows

### Workflow 1: Weekly Taxonomy Audit

```
1. Open sidebar
         │
         ▼
2. Click "Run All Checks"
         │
         ▼
3. Review Concerns sheet
   - Sort by Severity (Critical first)
   - Click Source links to see issues
         │
         ▼
4. For case inconsistencies:
   - Select preferred casing from dropdown
   - Go to Actions → Apply Selected
         │
         ▼
5. For missing values:
   - Check boxes for values to migrate
   - Go to Actions → Migrate Selected
         │
         ▼
6. Update status to "Resolved" or "Won't Fix"
         │
         ▼
7. Review Migration Log for audit trail
```

### Workflow 2: Adding a New Category

```
1. Create new category sheet with proper structure
         │
         ▼
2. Add category to relevant domain in sidebar
         │
         ▼
3. Run Domain Checks for that domain
         │
         ▼
4. Review "Value missing in some categories" issues
   - These show values that exist in peer categories
         │
         ▼
5. Check boxes for values you want to add
         │
         ▼
6. Go to Actions → Migrate Selected
         │
         ▼
7. Values are automatically copied to your new category
```

### Workflow 3: Fixing Case Inconsistencies

```
1. Run Domain Checks
         │
         ▼
2. Look for "Cross-category case inconsistency" issues
   Example: "V-Neck" in Tops vs "V-neck" in Dresses
         │
         ▼
3. In Concerns sheet:
   - Find the row
   - Click the Action dropdown
   - Select preferred casing (e.g., "V-neck")
         │
         ▼
4. Open Actions section in sidebar
         │
         ▼
5. Select the case fix
         │
         ▼
6. Click "Apply Selected"
         │
         ▼
7. All categories now use "V-neck" consistently
```

---

## Tips & Best Practices

### For Team Collaboration

- **Don't apply actions immediately** - Review them first, especially when multiple team members are working
- **Use the Actions section** to see pending changes before applying
- **Check the Status column** - Skip issues already being handled by teammates
- **Communicate** - Mark issues as "In Progress" when you're working on them

### For Best Results

- **Run Category Checks first**, then Domain Checks
- **Start with Critical issues** - They indicate data integrity problems
- **Use the Source links** - Click them to jump directly to problem cells
- **Review Migration Logs** - All changes are tracked for audit purposes

### Understanding Severity

| Severity | Meaning | Action Needed |
|----------|---------|---------------|
| 🔴 **Critical** | Data integrity issue - same value maps to different things | Fix immediately |
| 🟡 **Warning** | Inconsistency that may cause confusion | Review and fix if needed |
| 🔵 **Info** | Informational only | Optional cleanup |

### Keyboard Shortcuts

- **Stop running check:** Click the ⏹ stop button in the header
- **Clear all issues:** Click the 🗑 trash icon in the header

---

## Troubleshooting

### "No categories found"
- Make sure your sheets follow the expected structure
- Row 6 should contain attribute headers
- Token columns should have `{curly_braces}` format

### Issues keep reappearing
- Check if you're fixing the root cause vs. symptoms
- Some issues may require manual editing in the source sheets

### Actions not showing up
- Click "Refresh" in the Actions section
- Make sure you've selected checkboxes/dropdowns in the Concerns sheet
- Check that Status is not "Resolved"

---

## Need Help?

If you encounter issues or have questions:
1. Check this guide first
2. Look at the Migration Log for details on past actions
3. Contact your team lead or the tool administrator

---

*Last updated: December 2025 - 16th*
