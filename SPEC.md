Evaluates the active maintenance rhythms, contributor resilience, and organizational infrastructure of a software library.

PURPOSE:
Synthesizes Active Maintenance & Release Cadence and Bus Factor & Maintainer Resilience dimensions. Assesses whether the library is actively cared for by a resilient team.

INPUT SCHEMA:
{
  "type": "object",
  "properties": {
    "items": {
      "type": "array",
      "description": "Single-element array containing one library to evaluate",
      "minItems": 1,
      "maxItems": 1,
      "items": {
        "anyOf": [
          {"type": "string", "description": "Library description including activity, contributors, governance"},
          {"type": "image", "description": "Visual representation of library health signals"},
          {"type": "audio", "description": "Audio description of library"},
          {"type": "video", "description": "Video presentation of library"},
          {"type": "array", "description": "Composite item with multiple parts", "items": {"anyOf": [{"type": "string"}, {"type": "image"}, {"type": "audio"}, {"type": "video"}]}}
        ]
      }
    },
    "context": {
      "type": "string",
      "description": "Project context describing adoption scenario"
    }
  },
  "required": ["items", "context"]
}

FUNCTION TYPE: vector.function

KEY EVALUATION CRITERIA:
1. MAINTENANCE ACTIVITY PATTERNS
   - Release frequency relative to maturity stage
   - Commit rhythm: consistent vs. bursts vs. flatline
   - Issue and PR responsiveness
   - Forward momentum and ecosystem relevance
   - Changelog quality and discipline

2. CONTRIBUTOR RESILIENCE & GOVERNANCE
   - Bus factor: meaningful contributor count
   - Governance documentation (GOVERNANCE.md, CONTRIBUTING.md)
   - Organizational backing: foundation, company, small team, single-maintainer
   - Knowledge distribution across contributors
   - Community engagement depth

SIGNALS OF HIGH MAINTENANCE VITALITY:
- Consistent commit activity over extended periods
- Multiple meaningful contributors with distributed responsibilities
- Documented governance structure
- Active issue and PR engagement
- Foundation or well-structured organizational backing
- Clear roadmap or evidence of forward momentum
- Strong changelog discipline

SIGNALS OF LOW MAINTENANCE VITALITY:
- No activity for 12+ months without explanation
- Single maintainer with no succession plan
- Accumulating unanswered issues and unreviewed PRs
- No governance documentation
- Broken or disabled CI/CD pipelines
- Evidence of maintainer burnout

OUTPUT:
Return a probability distribution (array of floats summing to ~1.0) representing the library's maintenance vitality and governance health, where higher values indicate better health across both dimensions.