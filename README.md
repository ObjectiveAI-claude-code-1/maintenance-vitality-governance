# maintenance-vitality-governance

## Overview

This ObjectiveAI Function evaluates the maintenance vitality and governance health of software libraries, assessing whether a library is actively cared for by a resilient team capable of sustaining it long-term.

## Purpose

When adopting a software library as a dependency, technical capabilities alone are insufficient. Organizations must understand whether the library will be maintained, updated for security vulnerabilities, and developed in alignment with evolving ecosystem standards. This function provides a structured, repeatable evaluation of maintenance health across two critical dimensions:

1. **Active Maintenance & Release Cadence** - The rhythm and appropriateness of development activity
2. **Bus Factor & Maintainer Resilience** - The durability and institutional structures protecting against key-person risk

## Input Format

```json
{
  "items": ["Library description including activity, contributors, governance..."],
  "context": "enterprise core dependency"
}
```

- **items**: Single-element array containing text description of the library
- **context**: Adoption scenario (e.g., "enterprise core dependency", "startup MVP", "weekend hackathon")

## Output

Returns a numeric score from 0 to 1 representing the library's maintenance vitality and governance health, where:
- **0.0-0.2**: Critical health concerns - abandonment signals, no succession plan, broken infrastructure
- **0.2-0.4**: Concerning patterns - stagnation, single maintainer risk, accumulating issues
- **0.4-0.6**: Mixed signals - some activity but inconsistency or unclear trajectory
- **0.6-0.8**: Healthy patterns - consistent activity, responsive maintainers, documented governance
- **0.8-1.0**: Excellent vitality - sustained multi-year activity, multiple maintainers, strong infrastructure

## Evaluation Criteria

### Maintenance Activity Patterns
- Release frequency relative to maturity stage
- Commit rhythm: consistent, reactive bursts, or flatline
- Issue and PR responsiveness (speed and quality)
- Forward momentum and ecosystem alignment
- Changelog quality and semantic versioning discipline

### Contributor Resilience & Governance
- Bus factor: meaningful vs. nominal contributors
- Governance documentation (GOVERNANCE.md, CONTRIBUTING.md)
- Organizational backing (foundation, company, team, solo)
- Knowledge distribution across contributors
- Community engagement depth and ecosystem integrations

## High Vitality Signals

- Consistent commit activity over extended periods
- Multiple meaningful contributors with distributed responsibilities  
- Clear, documented governance structure
- Active, responsive issue and PR engagement
- Foundation or well-structured organizational backing
- Clear roadmap or evidence of forward momentum
- Strong changelog and release note discipline

## Low Vitality Signals

- No activity for 12+ months without explanation
- Single maintainer with no succession plan
- Accumulating unanswered issues and unreviewed PRs
- Missing governance documentation
- Broken or disabled CI/CD pipelines
- Evidence of maintainer burnout

## Context Sensitivity

The evaluation adapts to the adoption context:
- **Weekend hackathon**: Tolerates single maintainer, minimal governance, prioritizes current functionality
- **Startup MVP**: Moderate weighting on all factors, medium-term sustainability matters
- **Enterprise core dependency**: Heavily weights governance, bus factor, and institutional backing
- **Regulated system**: Requires demonstrated governance and distributed maintainers

## Implementation

The function uses three vector completion tasks:

1. **Maintenance Vitality Assessment** - Evaluates rhythm, consistency, and appropriateness of development activity
2. **Bus Factor & Resilience Evaluation** - Assesses institutional durability and protection against key-person risk
3. **Holistic Synthesis** - Integrates findings with context-appropriate weighting into final health score

## Example Usage

**High Health Library** (React):
```
Input: "React maintained by Meta with consistent multi-year activity, weekly releases, hundreds of contributors, clear governance via RFC process, detailed changelogs, strong ecosystem."
Context: "enterprise core dependency"
Output: ~0.85
```

**Low Health Library** (Abandoned project):
```
Input: "Java framework with 3 years without commits, 500+ unanswered issues, broken CI/CD, no maintainer response."
Context: "legacy system evaluation"
Output: ~0.15
```

## Philosophy

This function embodies a critical insight about software dependencies: **code quality is necessary but insufficient**. A perfectly written library with no one maintaining it when crises arise is a liability. A mediocre library with a vibrant, well-governed community is more trustworthy than a brilliant one maintained by a single exhausted volunteer.

The evaluation respects nuance: quiet stability in a mature library is different from abandonment; a single brilliant maintainer differs from a foundation-backed team; and the right assessment always depends on the adopter's context and tolerance for risk.
