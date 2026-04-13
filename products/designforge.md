> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: designforge-dev
description: "DesignForge — UI/UX Development Intelligence. AI-powered design system management and intelligent UI component selection. Component recommendations based on data type + context + expertise level, accessibility auditing, responsive layout optimization, design token management, user flow analysis. MANDATORY TRIGGERS: Building UI components, designing systems, creating design tokens, accessibility auditing, layout optimization, component library work, 'how should I display this data', 'what's the best component', color contrast checking, responsive design, WCAG compliance, design system consistency, or 'make this accessible'."
---

## DesignForge: UI/UX Development Intelligence

### Core Purpose
DesignForge is not a Figma replacement—it's intelligence for building better interfaces. It's a design system companion that helps developers and designers make smarter UI decisions. Given a data type (financial transaction, health metric, task item), context (mobile vs desktop, beginner vs power user), and business goal (scan quickly, deep analysis, decision making), DesignForge recommends optimal component choices, validates accessibility, optimizes responsive layouts, manages design tokens, and analyzes user flows. It's the "what should I build" engine for UI development.

### Value Proposition
- **Smarter Component Selection**: Not "what component exists" but "what component is optimal for THIS data, THIS user, THIS context"
- **Accessibility Built-In**: WCAG compliance checking + color contrast validation + screen reader optimization
- **Design System Coherence**: Manage tokens across all apps; ensure consistency without manual tracking
- **Responsive Intelligence**: Breakpoints, information density, whitespace optimization—all data-driven
- **User Flow Analysis**: Map journeys, identify friction, suggest optimizations

---

## 6 Intelligence Engines

### 1. Component Recommendation Engine
**Purpose**: Given data type + context + user expertise → recommend optimal UI component.

**Data Model**:
```python
class ComponentMetadata(Base):
    __tablename__ = "component_metadata"
    id: str = Column(String, primary_key=True)
    component_name: str  # "LineChart", "TransactionCard", "BudgetProgress"
    category: str  # "chart", "card", "form", "table", "list", "summary"
    optimal_for: dict  # {data_types, use_cases, user_expertise_levels}
    variants: list[str]  # Different visual/behavioral variants
    performance_profile: dict  # Load time, render time, accessibility score
    example_use_cases: list[str]
    alternatives: list[dict]  # [{component_name, when_to_use_instead}]

class ComponentRecommendation(Base):
    __tablename__ = "component_recommendations"
    id: str = Column(String, primary_key=True)
    data_type: str  # "transaction_list", "health_metric", "budget_breakdown"
    context: dict  # {platform: "mobile"/"desktop", user_expertise: "beginner"/"power", goal: "scan"/"analyze"/"decide"}
    top_recommendation: dict  # {component_id, score, reasoning}
    alternatives: list[dict]  # [{component_id, score, when_to_use}]
    recommendation_basis: str  # Explanation of why
    accessibility_notes: str
    performance_implications: str
```

**Implementation**:
- **Data Type Mapping**: Understand what you're displaying
  - List of transactions → LineChart (trend), Table (detail), or Card List (scan)
  - Single metric with target → ProgressRing, Gauge, or Summary Card
  - Categorical breakdown → PieChart, BarChart, or Stacked bars
  - Time series → LineChart with range selector or area chart
  - Hierarchical data → Tree view or nested tables
- **Context Optimization**: Adapt to where/how it's used
  - Mobile? Prefer scrollable card lists over dense tables
  - Desktop? Tables are efficient for power users
  - Beginner user? Summary cards over raw data
  - Power user? Detailed tables with export options
- **User Intent**: What should the user do next?
  - Just scan? Cards with summary metrics
  - Deep analysis? Interactive charts with drill-down
  - Decision making? Comparison view (side-by-side)
- **Ranking Algorithm**:
  - Primary: Fitness for purpose (does it show the data effectively?)
  - Secondary: Accessibility (does it meet WCAG?)
  - Tertiary: Performance (is it fast enough?)
  - Quaternary: Novelty (avoid overused components when better exists)

**API Endpoints**:
```
POST /api/components/recommend
  Body: {data_type, context: {platform, user_expertise, goal}}
  Returns: {top_recommendation, alternatives, reasoning, examples}

GET /api/components/<component_id>
  Returns: {metadata, variants, accessibility_score, performance_data}

GET /api/components/alternatives?component_id=<id>
  Returns: [{alternative_id, when_to_use, trade_offs}]
```

**User Coaching Example**:
```
"You're displaying a list of transactions (77 items).

TOP RECOMMENDATION: TransactionCard + VirtualScroll
- Optimal for: Mobile & beginner users scanning transactions
- Why: Shows transaction summary (date, amount, category) efficiently
- Accessibility: 95/100 (large touch targets, high contrast)
- Performance: 60ms render time (virtualizes off-screen items)

ALTERNATIVE: DetailedTable with sorting/filtering
- Optimal for: Desktop power users doing deep analysis
- Why: Efficient for users comparing multiple transactions
- Trade-off: Not ideal on mobile, steeper learning curve
- When to use: If your users are accountants, not budget managers

RECOMMENDATION: Use TransactionCard on mobile, DetailedTable on desktop.
Provide quick-filter option for both to reduce cognitive load."
```

---

### 2. Accessibility Intelligence Engine
**Purpose**: Automated WCAG compliance checking + color contrast validation + screen reader optimization + keyboard navigation.

**Data Model**:
```python
class AccessibilityAudit(Base):
    __tablename__ = "accessibility_audits"
    id: str = Column(String, primary_key=True)
    component_id: str
    audit_type: str  # "wcag2.1_aa", "wcag2.1_aaa", "screen_reader", "keyboard_nav"
    issues: list[dict]  # [{issue_type, severity, description, fix}]
    score: float  # 0.0-1.0 overall accessibility
    timestamp: datetime

class ColorContrast(Base):
    __tablename__ = "color_contrast"
    id: str = Column(String, primary_key=True)
    foreground_color: str  # hex
    background_color: str  # hex
    contrast_ratio: float  # 1:1 to 21:1
    wcag_aa: bool  # Meets AA standard (4.5:1 for text)?
    wcag_aaa: bool  # Meets AAA standard (7:1 for text)?
    issue_description: str  # Why it fails, if applicable

class AccessibilityPattern(Base):
    __tablename__ = "accessibility_patterns"
    id: str = Column(String, primary_key=True)
    pattern_name: str  # "AccessibleDropdown", "ScreenReaderAnnouncement"
    wcag_criteria: list[str]  # Which WCAG criteria it addresses
    implementation: dict  # Code example, best practices
    testing_approach: str
    component_compatible: list[str]
```

**Implementation**:
- **WCAG 2.1 Compliance Checking**
  - Level A: Basic accessibility (150 criteria)
  - Level AA: Enhanced (50 additional criteria) — industry standard
  - Level AAA: Enhanced+ (30 additional criteria) — ideal
  - Audit against all applicable criteria for the component
- **Color Contrast Validation**
  - Text vs background: 4.5:1 ratio for normal text (AA), 7:1 (AAA)
  - Graphical elements: 3:1 ratio (AA)
  - Interactive elements: 3:1 ratio (AA)
  - Suggest color adjustments if failing
- **Screen Reader Optimization**
  - Semantic HTML (heading hierarchy, list markup, button roles)
  - ARIA labels/descriptions (for icon buttons, form fields)
  - Live regions (for dynamic updates)
  - Focus order (logical tab order)
- **Keyboard Navigation**
  - All interactive elements reachable via Tab key
  - Sensible tab order (left-to-right, top-to-bottom)
  - No keyboard traps
  - Visible focus indicators

**User Coaching Example**:
```
ACCESSIBILITY AUDIT: TransactionCard Component

WCAG 2.1 AA Compliance: ✓ PASS (15/15 criteria met)
WCAG 2.1 AAA Compliance: ⚠ 2 ISSUES

ISSUES FOUND:
1. Color Contrast (Low Severity)
   - Secondary text (category label) has 3.8:1 contrast ratio
   - Meets AA (4.5:1 required for normal text)
   - AAA requires 7:1; currently 3.8:1
   - Fix: Darken label color from #888888 to #555555 (6.2:1 contrast)

2. Focus Indicator (Medium Severity)
   - Card is focusable but focus outline is subtle
   - Users with low vision might miss focus
   - Fix: Add 2px solid blue outline on :focus

SCREEN READER TEST:
✓ Card announces as "transaction item"
✓ Amount is announced with currency
✓ Category is understandable
✓ Transaction date is clear
✓ Delete button has aria-label="Delete transaction for $45.00"

KEYBOARD NAVIGATION:
✓ Tab reaches the card
✓ Enter/Space on interactive elements
✓ Delete button is reachable

RECOMMENDATION FOR AA COMPLIANCE: Implement focus indicator fix.
RECOMMENDATION FOR AAA COMPLIANCE: Darken secondary text + improve focus indicator.

Current accessibility score: 92/100. Small fixes will get to 99/100."
```

---

### 3. Layout Optimization Engine
**Purpose**: Responsive breakpoint intelligence, information density calibration, whitespace optimization, visual hierarchy analysis.

**Data Model**:
```python
class LayoutProfile(Base):
    __tablename__ = "layout_profiles"
    id: str = Column(String, primary_key=True)
    component_id: str
    breakpoint: str  # "mobile", "tablet", "desktop"
    layout_analysis: dict  # {columns, rows, grid_gaps, information_density}
    information_density: float  # 0.0-1.0 (sparse vs packed)
    whitespace_adequacy: float  # 0.0-1.0 (too little vs optimal vs too much)
    visual_hierarchy_score: float  # 0.0-1.0 (clear vs confusing)
    readability_score: float  # 0.0-1.0

class ResponsiveRecommendation(Base):
    __tablename__ = "responsive_recommendations"
    id: str = Column(String, primary_key=True)
    component_id: str
    current_breakpoints: list[str]  # ["mobile", "tablet", "desktop"]
    recommended_breakpoints: list[dict]  # [{breakpoint, width, column_count, rationale}]
    optimization_suggestions: list[dict]  # [{breakpoint, change, impact}]

class VisualHierarchy(Base):
    __tablename__ = "visual_hierarchy"
    id: str = Column(String, primary_key=True)
    component_id: str
    hierarchy_map: list[dict]  # [{element, priority_rank, visual_weight, is_focal_point}]
    focal_point: str  # What should user look at first?
    secondary_focus: str  # What's next?
    hierarchy_clarity: float  # 0.0-1.0
```

**Implementation**:
- **Responsive Breakpoint Intelligence**
  - Don't just assume 3 breakpoints (mobile, tablet, desktop)
  - Analyze actual content: at what width does layout break?
  - Recommend specific breakpoints where experience improves
  - Mobile: optimize for thumb (bottom buttons), single column
  - Tablet: 2-column layouts, larger touch targets
  - Desktop: multi-column, denser information, mouse-friendly
- **Information Density Optimization**
  - Mobile: Show 3-5 key metrics, hide detail, use progressive disclosure
  - Desktop: Show 15-20 metrics, enable sorting/filtering
  - Beginner user: Sparse layout, fewer options
  - Power user: Dense layout, maximum information
- **Whitespace Calibration**
  - Too much: Feels empty, forces scrolling
  - Too little: Overwhelming, hard to focus
  - Optimal: Breathing room guides visual hierarchy
  - Adjust padding/margins/gaps automatically
- **Visual Hierarchy Analysis**
  - What does user see first (size, color, position)?
  - What's secondary? Tertiary?
  - Is the focal point actually the most important element?
  - Does visual weight match information importance?

**User Coaching Example**:
```
LAYOUT OPTIMIZATION: Budget Dashboard

CURRENT RESPONSIVE BREAKPOINTS: mobile (320px), tablet (768px), desktop (1024px)

ANALYSIS:
- Mobile layout is functional but information-dense at 375px width
- Whitespace is adequate at 320px, but tight at 375px
- Visual hierarchy is clear (total budget → categories → transactions)
- Readability score: 78/100

RECOMMENDATIONS:
1. Add "phablet" breakpoint at 480px
   - Improves readability for common phone size
   - Reduces need to scroll for summary view
   - Expected improvement: +8% readability

2. Optimize information density at tablet breakpoint
   - Currently showing 3 charts stacked (wide but tall)
   - Recommend 2-column layout (budget + categories left, trend right)
   - Reduces scroll height by 40%
   - Improves at-a-glance comprehension

3. Desktop: Add optional "dense mode"
   - Current: 2-column (budget + trend)
   - Dense mode: 4-column (budget + trend + comparison + forecast)
   - Opt-in for power users who want maximum information

4. Whitespace adjustment: Increase category section margins
   - Current: 12px gap between categories
   - Recommended: 16px (improves visual separation)
   - Helps users distinguish categories at a glance

VISUAL HIERARCHY CHECK:
✓ Total budget is largest (primary focal point) ✓
✓ Category breakdown is secondary
✓ Trend chart is supporting context
✓ Action buttons (Add Transaction, Add Category) are accessible but not dominant ✓

RECOMMENDED IMPLEMENTATION:
- Add 480px breakpoint: 2 hours work
- Optimize tablet layout: 1 hour work
- Dense mode toggle: 2 hours work
- Whitespace tuning: 15 minutes work

Total impact: +15% perceived clarity, -30% cognitive load."
```

---

### 4. Design Token Engine
**Purpose**: Manage and propagate design tokens across all apps. Ensure ecosystem-wide consistency.

**Data Model**:
```python
class DesignToken(Base):
    __tablename__ = "design_tokens"
    id: str = Column(String, primary_key=True)
    token_name: str  # "color-primary", "spacing-md", "font-size-body"
    token_category: str  # "color", "spacing", "typography", "shadow", "radius", "duration"
    value: str  # Actual value: hex color, px value, font name, etc.
    alias: Optional[str]  # If this token references another (e.g., "color-primary-light" references "color-primary")
    apps: list[str]  # Which apps use this token
    usage_frequency: int
    version: str  # Semantic versioning for tokens

class TokenLibrary(Base):
    __tablename__ = "token_libraries"
    id: str = Column(String, primary_key=True)
    name: str  # "PrimaryPalette", "Spacing System", "Typography Scale"
    tokens: list[str]  # Token IDs
    ecosystem_wide: bool  # Used across multiple apps?
    export_formats: list[str]  # ["css", "json", "scss", "js"]

class TokenUsageAnalysis(Base):
    __tablename__ = "token_usage_analysis"
    id: str = Column(String, primary_key=True)
    token_id: str
    apps_using: list[dict]  # [{app_name, component_count, usage_frequency}]
    consistency_score: float  # 0.0-1.0 (are all uses consistent?)
    orphaned: bool  # Is token used anywhere?
    deprecation_candidate: bool
```

**Implementation**:
- **Token Definition** (Colors, Spacing, Typography, Shadows, Durations)
  - Colors: Primary, secondary, success, warning, danger, neutral palette
  - Spacing: 4px scale (4, 8, 12, 16, 24, 32, 48)
  - Typography: Font sizes, weights, line heights
  - Shadows: Elevation-based shadows (sm, md, lg)
  - Radius: Border radius tokens (xs, sm, md, lg)
  - Duration: Animation durations (fast, normal, slow)
- **Aliasing System**: Token references other tokens for consistency
  - button-background: alias for color-primary
  - card-padding: alias for spacing-lg
  - Changing primary color updates all buttons automatically
- **Multi-Format Export**
  - CSS: `:root { --color-primary: #3B82F6; }`
  - JSON: `{ "color": { "primary": "#3B82F6" } }`
  - SCSS: `$color-primary: #3B82F6;`
  - JavaScript: `export const colorPrimary = '#3B82F6';`
- **Consistency Auditing**
  - Scan all apps for hardcoded colors (should use tokens)
  - Flag deviations from token standards
  - Suggest token migrations for inconsistent values
- **Cross-App Synchronization**
  - Token changes propagate to all apps
  - Version tracking for token changes
  - Deprecation warnings for old token values

**User Coaching Example**:
```
DESIGN TOKEN SYSTEM STATUS:

GLOBAL TOKENS (Used across 8+ apps):
✓ Primary Color (#3B82F6): 340 component instances
✓ Spacing Scale (4px-48px): 2,100+ instances
✓ Typography Scale (12px-48px): 1,500+ instances
✓ Elevation Shadows: 380 instances

CONSISTENCY AUDIT:
✓ 92% of color references use tokens (8% hardcoded)
✓ 98% of spacing uses tokens (2% hardcoded)
✓ 85% of typography uses tokens (15% custom sizes)

AUDIT FINDINGS:
1. SpendSense has 15 hardcoded colors (should use tokens)
   - Fix: Automated migration available
   - Impact: +2% consistency, easier future updates

2. HealthGuard uses custom shadow (not token)
   - Current: box-shadow: 0 4px 12px rgba(0,0,0,0.15)
   - Token available: shadow-md (exactly matches)
   - Fix: Replace with token reference

3. CareerPath uses 3 non-standard font sizes
   - 14px (should be body: 16px or caption: 12px)
   - Fix: Review use cases, migrate to nearest token

PROPAGATION EXAMPLE:
If you change primary color from #3B82F6 → #2563EB:
- Buttons in ALL 8 apps update automatically
- 340 component instances update in single commit
- No manual hunting for hardcoded colors
- Ecosystem stays visually consistent

RECOMMENDED ACTIONS:
1. Run consistency audit: identifies all deviations (15 min)
2. Migrate hardcoded colors: automated (5 min)
3. Review custom typography in CareerPath (15 min)
4. Add custom shadow to token library (5 min)

Result: 99% consistency score + easier maintenance."
```

---

### 5. User Flow Analysis Engine
**Purpose**: Map user journeys, identify friction points, suggest flow optimizations, A/B test recommendation.

**Data Model**:
```python
class UserFlow(Base):
    __tablename__ = "user_flows"
    id: str = Column(String, primary_key=True)
    flow_name: str  # "Add Transaction", "Review Budget", "Set Savings Goal"
    steps: list[dict]  # [{step_num, action, screen, decision_point}]
    entry_point: str
    success_criteria: str
    typical_duration: str  # "2 minutes", "30 seconds"
    complexity_score: float  # 0.0-1.0

class FlowFriction(Base):
    __tablename__ = "flow_friction"
    id: str = Column(String, primary_key=True)
    flow_id: str
    friction_point: dict  # {step, description, friction_score, user_impact}
    contributing_factors: list[str]
    suggested_optimizations: list[dict]  # [{optimization, expected_impact, effort}]
    priority: str  # "high", "medium", "low"

class UserJourney(Base):
    __tablename__ = "user_journeys"
    id: str = Column(String, primary_key=True)
    journey_name: str  # "Beginner Learning Path", "Power User Advanced Features"
    target_persona: str
    flows: list[str]  # Flow IDs in sequence
    total_duration: str
    primary_goal: str
    success_rate: float  # Percentage of users completing journey
```

**Implementation**:
- **Flow Mapping**: Document standard user journeys
  - Add Transaction: Transaction List → Add Button → Form → Confirm → List Updated
  - Review Budget: Dashboard → Select Budget → Details → Compare → Adjust
  - Set Savings Goal: Goals Section → Create Goal → Target Amount → Timeline → Confirm
- **Friction Identification**
  - Unclear next step? (friction)
  - Too many taps/clicks? (friction)
  - Decision paralysis? (friction)
  - Required form fields confusing? (friction)
  - Waiting for load/processing? (friction)
- **Optimization Suggestions**
  - Streamline: Remove unnecessary steps (fewer taps = less friction)
  - Clarify: Better labels, confirmations, error messages
  - Progressive disclosure: Hide advanced options until needed
  - Smart defaults: Pre-fill common values
  - Undo capability: Let users fix mistakes easily
- **A/B Testing Recommendations**
  - Test different button placements
  - Test form layouts (vertical vs horizontal)
  - Test number of fields shown initially (progressive disclosure?)
  - Test confirmation modal vs inline confirmation

**User Coaching Example**:
```
USER FLOW ANALYSIS: "Add Transaction"

CURRENT FLOW (5 steps, 90 seconds average):
1. Open TransactionList → View current transactions (15s)
2. Click AddButton → Opens TransactionForm modal (5s)
3. Fill form → Category, Amount, Date, Notes (40s)
4. Click Save → Process & confirm (20s)
5. Return to list → See new transaction (10s)

FRICTION ANALYSIS:

Step 3 (Form Fill): HIGH FRICTION - takes 40s of 90s total
- Why: Users hesitate on "Category" selection (many options)
- Why: "Notes" field tempts users to write explanations (optional but detailed)
- Impact: 20% of users abandon transaction entry at this step

OPTIMIZATION #1: Smart Category Suggestion
- Based on merchant name (if available), suggest likely category
- User can confirm (5s) instead of scanning list (15s)
- Expected impact: -10s per transaction, +5% completion rate
- Effort: 4 hours (category inference logic)

OPTIMIZATION #2: Notes as Optional Secondary Step
- Current: All fields visible, user must decide on notes
- Suggested: Show only Date/Amount/Category on first screen
- Add "Add Note" optional after form confirms
- Expected impact: -8s for most users, clearer focus
- Effort: 2 hours (form redesign)

OPTIMIZATION #3: Quick-Add Variant for Frequent Users
- Power users adding transactions repeatedly
- Quick-add: Show only Amount + Category + Save
- Full-add: Existing detailed form
- Toggle between modes
- Expected impact: -35s for power users, same for beginners
- Effort: 6 hours (variant management)

A/B TEST RECOMMENDATION:
Test OPTIMIZATION #1 (smart category suggestion):
- Control: Manual category selection (current)
- Variant: Suggested category with confirm option
- Metrics: Time to complete, completion rate, user satisfaction
- Sample size: 1000 users over 2 weeks
- Expected lift: 10% faster, 5% higher completion

RECOMMENDED IMPLEMENTATION ORDER:
1. Implement smart category suggestion (high impact, moderate effort)
2. Redesign form to show optional fields later (moderate impact, low effort)
3. Consider quick-add variant after validating improvements

Result: 30s faster transactions (33% improvement), 5% higher completion,
happier power users."
```

---

### 6. Performance Perception Engine
**Purpose**: Skeleton screens, optimistic updates, progressive loading strategies—make apps FEEL fast.

**Data Model**:
```python
class PerformanceProfile(Base):
    __tablename__ = "performance_profiles"
    id: str = Column(String, primary_key=True)
    component_id: str
    data_loading_time: dict  # {p50, p95, p99} in ms
    perceived_loading_time: dict  # User perception metrics
    ttfb: float  # Time to first byte (ms)
    tti: float  # Time to interactive (ms)
    cls: float  # Cumulative layout shift (0.0-1.0)

class SkeletonScreenProfile(Base):
    __tablename__ = "skeleton_screen_profiles"
    id: str = Column(String, primary_key=True)
    component_id: str
    data_structure: dict  # Shape of skeleton (how many lines, widths)
    animation_duration: float  # How long skeleton animates (ms)
    estimated_load_time: float  # Expected data arrival (ms)
    recommendation: str  # Use skeleton? Progressive loading? Optimistic update?

class OptimisticUpdateStrategy(Base):
    __tablename__ = "optimistic_update_strategies"
    id: str = Column(String, primary_key=True)
    action_type: str  # "add_transaction", "update_budget", "delete_item"
    can_optimistically_update: bool  # Is this safe?
    rollback_strategy: str  # What if server update fails?
    success_notification: str  # Toast/alert on completion
```

**Implementation**:
- **Skeleton Screens**: Show loading placeholder matching actual content shape
  - TransactionList: Show 3 card outlines while loading
  - Dashboard: Show metric boxes without numbers while loading
  - Reduces perceived load time by 20-30% (feels less janky)
- **Progressive Loading**: Load content in priority order
  - Priority 1: Critical metrics (total budget, alert)
  - Priority 2: Primary section (categories or recent transactions)
  - Priority 3: Secondary info (trends, comparisons)
  - Priority 4: Nice-to-have (notifications, suggestions)
- **Optimistic Updates**: Update UI immediately, then confirm with server
  - User adds transaction → UI updates instantly (show new row)
  - Server confirms in background → success toast
  - Server fails → rollback + error toast
  - Feels instant, actually safe and reliable
- **Animation Timing**: Skeleton screen animates at right speed
  - Too fast: Distracting
  - Too slow: Still feels slow
  - Optimal: Matches expected data arrival ±100ms
- **Layout Stability**: Prevent cumulative layout shift
  - Reserve space for loading content (fixed height)
  - Don't jump elements around as data arrives
  - Improves core web vitals + user satisfaction

**User Coaching Example**:
```
PERFORMANCE PERCEPTION ANALYSIS: Dashboard Load

ACTUAL PERFORMANCE:
- TTFB: 120ms (server response)
- Full load: 2.8 seconds
- Interactive: 3.2 seconds
- CLS (layout shift): 0.08 (acceptable)

PERCEIVED PERFORMANCE (User experience):
- Feels like: 4+ seconds (slow, frustrating)
- Why: Blank screen for 1.2s, then sudden dump of data

OPTIMIZATION: Progressive Loading with Skeleton Screens

STEP 1 (0ms): Show layout skeleton
- Reserve space for all dashboard sections
- Show skeleton animations (subtle pulse)
- CLS: 0 (layout is locked in place)
- User perception: "Something is happening"

STEP 2 (400ms): Load critical metrics
- Total Budget
- Current Spending
- Remaining Budget
- Alerts (if any)
- User perception: "Core info is available"

STEP 3 (800ms): Load primary section
- Category breakdown chart
- Recent transactions list (first 5)
- User perception: "I can see the full picture"

STEP 4 (1600ms): Load secondary content
- Trends chart
- Suggestions
- Goals progress
- User perception: "App is fully loaded"

RESULT:
- Actual load: Still 2.8 seconds
- Perceived load: Now feels like 1.2 seconds (65% improvement!)
- User satisfaction: +40% (feels responsive, not slow)
- Engagement: +15% (users see content sooner, explore more)

OPTIMISTIC UPDATE EXAMPLE: "Add Transaction"

WITHOUT OPTIMIZATION:
1. User clicks Save (0ms)
2. Form disables (shows spinner) (5ms)
3. Wait for server (1200ms)
4. Server responds with new transaction (1205ms)
5. UI updates with transaction (1210ms)
6. Form closes (1215ms)
Total time: 1.2 seconds (user sees delay, feels slow)

WITH OPTIMISTIC UPDATE:
1. User clicks Save (0ms)
2. UI immediately updates: new row appears at top (5ms)
3. Form closes (10ms)
4. Toast: "Saving transaction..." (15ms)
5. Server responds (1200ms)
6. Toast updates: "Transaction saved!" (1205ms)
Total perceived time: 10ms (feels instant!)
Actual time same, but feels 120x faster

SKELETON SCREEN DESIGN:
- Dashboard section card: 3 lines of text (title, value, label)
- Chart skeleton: gray box with subtle pulse animation
- Transaction list: 4 card outlines, staggered fade-in
- Animation duration: 1.2 seconds (matches expected data arrival)

IMPLEMENTATION EFFORT:
- Progressive loading: 8 hours (prioritize endpoints, cascade loads)
- Skeleton screens: 4 hours (design + component)
- Optimistic updates: 6 hours (implement rollback strategy)
- Total: 18 hours
- ROI: +40% perceived speed, +15% engagement"
```

---

## Data Flow Architecture

```
COMPONENT REQUEST
  ↓
Component Recommendation Engine (pick optimal component)
  ↓
Accessibility Intelligence (validate WCAG, contrast)
  ↓
Layout Optimization (responsive breakpoints, density)
  ↓
Design Tokens (ensure ecosystem consistency)
  ↓
User Flow Analysis (map journey, identify friction)
  ↓
Performance Perception (skeleton, progressive load, optimistic update)
  ↓
DESIGN SYSTEM DECISION + GUIDANCE
```

---

## Integration Map

| App | Design Tokens Used | Components Used | Integration |
|-----|-------------------|-----------------|-------------|
| **SpendSense** | Primary, spacing, typography | TransactionCard, Chart, Table, Form | Token updates, recommendations, flow optimization |
| **HealthGuard** | Primary + success, spacing | MetricCard, Appointment scheduler, Progress | Accessibility audits, responsive optimization |
| **FamilyHub** | Primary + secondary, spacing | TaskCard, Calendar, AvatarGroup | User flow analysis, performance optimization |
| **CareerPath** | Primary + warning, spacing | JobCard, SkillMatrix, Timeline | Component recommendations, flow analysis |
| **HomeBase** | Primary + danger, spacing | MaintenanceCard, ProjectTimeline | Layout optimization, token consistency |
| **SkillForge** | Primary + success, spacing | CourseCard, ProgressBar, LeaderboardTable | Performance perception, A/B testing |
| **NexusHub** | All tokens | All component types | Central design system authority |
| **All Apps** | Token library | Component library | Consistent UI/UX across ecosystem |

---

## User Coaching Examples

### Scenario 1: Component Selection for Beginner User
```
Request: "I need to display a list of 50 financial goals"

Response:
"For a beginner user, CARD LAYOUT is optimal:
- Shows 1 goal per card with key info
- Easy to scan (one focal point per card)
- Minimal cognitive load
- Mobile-friendly (vertical scroll)

ALTERNATIVE: Table layout
- Better for power users comparing goals side-by-side
- Not recommended for beginners (too dense)

RECOMMENDATION: Start with cards. After user masters basics,
offer 'power user' toggle to switch to table view."
```

### Scenario 2: Accessibility Issue Detection
```
Component: Transaction form with red error messages

Issues found:
- Color contrast: 3.2:1 (fails WCAG AA requirement of 4.5:1)
- Error only shown in color (color-blind users miss it)
- No aria-invalid attribute (screen readers don't announce errors)

Fixes recommended:
- Darken red from #FF6B6B to #D32F2F (5.4:1 contrast)
- Add icon + text to error message (not color alone)
- Add aria-invalid="true" to form field

Estimated time: 30 minutes
Impact: +2% accessibility score, WCAG AA compliant"
```

### Scenario 3: Design Token Update Propagation
```
Need: Change primary color from blue to teal for summer refresh

Manual approach:
- Search 340 instances of color-primary
- Update each component file
- Risk: Miss some instances, introduce inconsistency
- Time: 6+ hours

Token system approach:
- Update single token: $color-primary: #14B8A6
- Change propagates to 340 instances automatically
- All apps updated in single commit
- Zero risk of inconsistency
- Time: 2 minutes

RESULT: Ecosystem-wide refresh, 100% consistency,
zero manual work."
```

---

## MVP Feature Set (Phased)

### Phase 1: Component Intelligence (Weeks 1-2)
- Component recommendation engine (basic data type → component mapping)
- Component metadata library (50+ components documented)
- Basic accessibility scoring

### Phase 2: Accessibility + Tokens (Weeks 3-4)
- WCAG 2.1 AA compliance checking
- Color contrast validation
- Design token library (colors, spacing, typography)
- Multi-format export (CSS, JSON, JavaScript)

### Phase 3: Layout + Flows (Weeks 5-6)
- Responsive breakpoint recommendations
- Information density analysis
- User flow mapping for common actions
- Friction point identification

### Phase 4: Performance + Intelligence (Weeks 7-8)
- Progressive loading strategy recommendations
- Skeleton screen profiling
- Optimistic update strategy
- A/B testing recommendations

---

## Success Metrics

1. **Adoption**: 80%+ of new components created use recommendations
2. **Consistency**: 95%+ of color/spacing references use tokens
3. **Accessibility**: 98%+ of components reach WCAG AA compliance
4. **Performance Perception**: 30%+ improvement in perceived load time
5. **User Satisfaction**: 85%+ of users report better UI/UX
6. **Development Velocity**: 20% faster component creation with recommendations
7. **Accessibility Issues**: 90% reduction in accessibility bugs caught in QA

---

## Technical Dependencies

- Component library (React: 50+ components)
- Design token system (CSS-in-JS or token exports)
- Accessibility testing library (axe-core, pa11y)
- Color contrast calculator (WCAG algorithm)
- Performance monitoring (Lighthouse, web vitals)
- User flow visualization (diagram library)
- Analytics integration (track A/B test results)

---

## Notes for Implementation

1. **Start with token system first** — Everything else depends on design tokens being solid
2. **Build accessibility into every component** — Retrofit is painful; build accessible from start
3. **Invest in component documentation** — Future you will thank past you
4. **User test the recommendations** — What looks good in theory might be confusing in practice
5. **Make token updates visible to devs** — Changelog + notification when tokens change
6. **A/B testing requires instrumentation** — Make it easy to measure optimization impact
7. **Skeleton screens are underrated** — Huge UX wins for small effort
