# ESSAY_TASKS.md: maintenance-vitality-governance

This document describes the three key tasks that the **maintenance-vitality-governance** function must perform to fulfill the quality, value, and sentiment evaluations defined in ESSAY.md.

## Task 1: Active Maintenance & Release Vitality Assessment

**Purpose:** Evaluate the rhythm and quality of maintenance activity to determine if the library exhibits patterns of sustained, appropriate care.

**What this task evaluates:**

This task examines the temporal patterns of development activity and their appropriateness for the library's maturity stage and domain. It must distinguish between:
- Consistent, sustainable stewardship vs. reactive bursts or abandonment
- Appropriate quietness (mature, stable library) vs. neglectful dormancy
- Active forward momentum vs. falling behind ecosystem evolution

**Specific signals and qualities assessed:**

1. **Release frequency relative to maturity** - Does the release cadence match the library's lifecycle stage? Young libraries should show frequent iteration; mature libraries may release quarterly or less. The evaluator must interpret silence contextually: a two-year-old cryptographic library with no changes may be stable and correct, while a two-year-old web framework with no changes is likely abandoned.

2. **Commit rhythm and consistency** - Examine the temporal pattern of commits over months and years. Consistent, steady activity suggests sustainability. Bursts followed by silence suggest reactive maintenance. Complete flatlines with accumulating issues suggest abandonment.

3. **Issue and PR responsiveness** - Evaluate both response speed and engagement quality. How quickly are issues triaged? Do PRs receive thoughtful review or languish? Are security issues prioritized? Quality of engagement (thoughtful explanations even when declining features) matters as much as speed.

4. **Forward momentum and ecosystem relevance** - Is the library keeping pace with its ecosystem? Does it support current platform versions, language standards, and best practices? A library frozen in time while its ecosystem evolves represents growing risk.

5. **Changelog quality and communication discipline** - Evaluate changelog completeness, semantic versioning adherence, categorization of changes (breaking/features/fixes), migration guides, and deprecation notices. This signals respect for downstream consumers and institutional discipline.

**Context sensitivity:** This task must weigh these factors differently based on the `context` field. A weekend hackathon project can tolerate irregular maintenance; a regulated healthcare system cannot.

**Output contribution:** This task contributes to the overall probability distribution by assessing the "rhythm of care" dimension. Strong, consistent signals produce high scores; warning signs (12+ months of silence, accumulating unanswered issues, broken CI/CD) produce low scores.

---

## Task 2: Bus Factor & Maintainer Resilience Evaluation

**Purpose:** Evaluate the durability and institutional resilience of the maintenance structure to determine if the library can survive the departure of any individual contributor.

**What this task evaluates:**

This task examines the human and organizational structures sustaining the project, asking: "If the primary maintainer disappears tomorrow, what happens?" It must distinguish between:
- Nominal contributors vs. meaningful, deeply-invested maintainers
- Single points of failure vs. distributed knowledge and responsibility
- Personal projects vs. institutionally-backed initiatives

**Specific signals and qualities assessed:**

1. **Bus factor and meaningful contributor depth** - Count not just commits but meaningful contributions: people who have touched core modules, reviewed significant PRs, participated in architectural decisions, and demonstrated deep codebase understanding. A project with twenty typo-fix contributors but one person who understands the architecture has a bus factor of one.

2. **Governance documentation and institutional scaffolding** - Presence and quality of GOVERNANCE.md, CONTRIBUTING.md, CODE_OF_CONDUCT.md, and similar documents. These represent the organizational scaffolding that allows a project to survive any individual's departure. Clear governance enables maintainer onboarding; governance that lives only in one person's head does not.

3. **Organizational backing spectrum** - Assess the type and strength of organizational support along a nuanced spectrum: solo volunteer (highest key-person risk), single-company backing (corporate priority risk), multi-company consortium, independent foundation, or major open-source foundation (Apache, Linux Foundation, CNCF). Each carries different resilience profiles.

4. **Knowledge distribution patterns** - Even with multiple contributors, knowledge can be dangerously concentrated. Does one person handle all releases? One person understand the build system? One person review security code? Healthy projects deliberately distribute knowledge through pair programming, rotating responsibilities, comprehensive documentation, and mentorship.

5. **Community engagement depth and ecosystem investment** - Evaluate the breadth and depth of community beyond code contributions: active discussions, user documentation, third-party tutorials, conference talks, Stack Overflow presence, ecosystem integrations. Deep community engagement creates a resilience reservoir that sustains projects through difficult periods.

**Context sensitivity:** Bus factor criticality varies dramatically by context. A weekend project can tolerate single-maintainer risk; a core enterprise dependency for a decade-long deployment cannot.

**Output contribution:** This task contributes the "durability of care" dimension to the probability distribution. Strong governance, multiple meaningful maintainers, and foundation backing produce high scores; single-maintainer projects without succession plans produce low scores.

---

## Task 3: Holistic Synthesis & Context-Weighted Assessment

**Purpose:** Synthesize the maintenance vitality and resilience evaluations into a unified probability distribution that reflects the library's overall health in the context of the specific adoption scenario.

**What this task evaluates:**

This task integrates the findings from Tasks 1 and 2, weighing them appropriately for the stated adoption context, and produces a probability distribution that captures both the expected health level and the uncertainty/confidence in that assessment.

**Specific synthesis operations:**

1. **Cross-dimensional pattern recognition** - Identify and interpret patterns that emerge from combining both dimensions:
   - Excellent activity but single maintainer = fragile vitality
   - Strong governance but declining commit activity = concerning trajectory
   - Multiple maintainers with inconsistent engagement = uncertain resilience
   - Foundation backing with active community = robust health

2. **Context-based weighting** - Adjust the relative importance of different signals based on the adoption context:
   - Weekend hackathon: heavily weight current functionality, lightly weight governance
   - Startup MVP: balance speed against medium-term sustainability
   - Enterprise core dependency: heavily weight governance, bus factor, and institutional backing
   - Regulated healthcare/finance: require foundation backing, multiple maintainers, documented governance

3. **Signal disambiguation** - Resolve ambiguous or contradictory signals using contextual reasoning:
   - No activity for 18 months + no open issues + mature domain = likely stable and complete
   - No activity for 18 months + accumulating issues + no response = clearly abandoned
   - Single maintainer + corporate backing + active community = moderate risk (corporate priorities can shift)
   - Single maintainer + foundation backing + succession plan = lower risk (institutional continuity)

4. **Uncertainty representation in distribution shape** - Shape the probability distribution to reflect confidence:
   - Clear, unambiguous signals → concentrated distribution at the appropriate end
   - Mixed signals or uncertainty → spread distribution reflecting genuine ambiguity
   - Missing critical information → wider distribution with mass toward lower scores (caution)

5. **Burnout and human signals** - Synthesize human indicators across both dimensions: increasingly terse responses, delays followed by frustrated bursts, public statements of overwhelm, shifting attention to other projects. These require interpretation with both accuracy and compassion.

**Context sensitivity:** This is the primary task for context interpretation. The same library might score highly for a side project but poorly for enterprise infrastructure.

**Output contribution:** This task produces the final probability distribution output. It represents the holistic assessment: "Given this library's maintenance rhythm, institutional resilience, and the adopter's specific context, what is the distribution of beliefs about its overall health and sustainability?"

---

## Integration Notes

These three tasks work together to provide a comprehensive, nuanced evaluation:

- **Task 1** reads the vital signs of ongoing maintenance activity
- **Task 2** evaluates the structural resilience that protects against key-person risk
- **Task 3** synthesizes these into a context-appropriate, uncertainty-aware final assessment

The output is not a simple score but a probability distribution that captures the evaluator's holistic belief about the library's health. This allows downstream consumers to understand not just "is this library healthy?" but "how confident are we, and what are the specific strengths and vulnerabilities?"
