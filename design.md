# FaultLine - Design Document

## Overview

FaultLine is an AI-powered evaluation engine that performs critical analysis of presentations, proposals, and solution ideas. Unlike traditional feedback tools that focus on surface-level improvements, FaultLine stress-tests the underlying reasoning, feasibility, and viability of ideas to expose weaknesses before they become failures.

## Core Philosophy

**Skeptical Evaluation Over Optimization**

FaultLine simulates the perspective of a critical evaluator - combining the skepticism of an experienced investor, the rigor of a technical architect, and the pragmatism of a market analyst. The goal is not to make ideas sound better, but to make them more resilient by identifying where they might break.

## Architecture

### System Components

```
┌─────────────────┐
│   PPTX Input    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  PPTX Parser    │  Extract text content from slides
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Evaluator     │  Critical analysis via OpenAI
│   (OpenAI API)  │  - Novelty assessment
└────────┬────────┘  - AI necessity check
         │           - Feasibility analysis
         │           - Assumption detection
         │           - Flaw identification
         │           - Viability testing
         ▼
┌─────────────────┐
│ Report Generator│  Structured markdown output
└─────────────────┘
```

### Module Breakdown

#### 1. PPTX Parser (`pptx_parser.py`)
- Extracts text content from PowerPoint presentations
- Preserves slide structure and numbering
- Filters empty slides
- Returns structured data for evaluation

**Input:** `.pptx` file path
**Output:** List of slide objects with content

#### 2. Evaluator (`evaluator.py`)
- Interfaces with OpenAI API
- Implements critical evaluation prompts
- Structures analysis across 6 key criteria
- Returns detailed assessment

**Key Prompt Strategy:**
- System prompt establishes skeptical evaluator persona
- User prompt provides structured analysis framework
- Temperature set to 0.7 for balanced creativity/consistency

#### 3. Report Generator (`report_generator.py`)
- Formats evaluation results into readable reports
- Adds metadata (timestamp, file analyzed)
- Supports both file output and console display
- Markdown format for portability

#### 4. Configuration (`config.py`)
- Centralized settings management
- Environment variable loading
- Evaluation criteria definitions
- Model selection

#### 5. Main CLI (`main.py`)
- Command-line interface
- File validation
- Progress feedback
- Error handling

## Evaluation Framework

### Six Critical Dimensions

#### 1. Novelty
**Question:** Is this truly innovative or derivative?

**What We Look For:**
- Genuine innovation vs. incremental improvement
- Differentiation from existing solutions
- Unique insights or approaches
- Overstatement of originality

**Red Flags:**
- "Revolutionary" claims without evidence
- Repackaging existing solutions
- Ignoring prior art

#### 2. AI Necessity
**Question:** Does this actually need AI?

**What We Look For:**
- Clear justification for AI usage
- Problems that require ML/AI capabilities
- Appropriate tool for the problem

**Red Flags:**
- AI as buzzword without substance
- Simple rule-based problems labeled as "AI"
- Complexity added without value

#### 3. Feasibility
**Question:** Can this realistically be built and deployed?

**What We Look For:**
- Technical viability
- Resource requirements
- Timeline realism
- Dependency risks

**Red Flags:**
- Underestimated complexity
- Unrealistic timelines
- Missing critical components
- Unproven technology dependencies

#### 4. Hidden Assumptions
**Question:** What unstated assumptions could break this?

**What We Look For:**
- Implicit dependencies
- Assumed user behaviors
- Market assumptions
- Technical assumptions

**Red Flags:**
- "Users will obviously..."
- "The market clearly needs..."
- Unvalidated hypotheses treated as facts

#### 5. Structural Flaws
**Question:** What logical or architectural weaknesses exist?

**What We Look For:**
- Logical inconsistencies
- Architectural bottlenecks
- Scalability issues
- Security vulnerabilities

**Red Flags:**
- Contradictory statements
- Single points of failure
- Unaddressed edge cases

#### 6. Real-World Viability
**Question:** Will this survive contact with actual users/markets?

**What We Look For:**
- Market fit evidence
- User adoption barriers
- Competitive positioning
- Business model sustainability

**Red Flags:**
- "Build it and they will come"
- Ignoring competition
- Unclear value proposition
- Unsustainable economics

## Scoring System

Each criterion receives a score from 1-10:

- **1-3:** Critical failure - fundamental issues that invalidate the approach
- **4-6:** Significant concerns - major weaknesses that need addressing
- **7-8:** Moderate issues - areas for improvement but viable
- **9-10:** Strong - well-reasoned and defensible

## Output Format

### Report Structure

```markdown
# FaultLine Evaluation Report

**File Analyzed:** [filename]
**Analysis Date:** [timestamp]

---

## Critical Evaluation

[For each criterion:]

### [CRITERION NAME]
**Score:** X/10

**Issues Identified:**
- [Specific issue with slide reference]
- [Why this matters]
- [Potential failure mode]

**Evidence:**
[Quotes or references from slides]

---

## Summary

[Overall assessment]
[Key risks]
[Recommendations]
```

## Technical Decisions

### Why Python?
- Rich ecosystem for document processing (`python-pptx`)
- Excellent OpenAI SDK
- Simple deployment and scripting
- Rapid prototyping

### Why OpenAI API?
- State-of-the-art reasoning capabilities
- Consistent structured output
- Reliable API with good documentation
- GPT-4 excels at critical analysis

### Why PPTX Input?
- Standard format for presentations
- Easy to extract structured content
- Widely used in business contexts
- Contains the actual pitch/proposal content

### Why Markdown Output?
- Human-readable
- Version control friendly
- Easy to convert to other formats
- Portable across platforms

## Usage Patterns

### Typical Workflow

1. **Pre-pitch Review**
   - Team prepares pitch deck
   - Run FaultLine before investor meetings
   - Address identified weaknesses
   - Strengthen positioning

2. **Proposal Validation**
   - Technical proposal created
   - FaultLine identifies assumptions
   - Team validates or adjusts
   - Reduces project risk

3. **Competitive Analysis**
   - Analyze competitor presentations
   - Identify their weaknesses
   - Inform positioning strategy

4. **Internal Review**
   - Before executive presentations
   - Catch logical flaws early
   - Improve clarity and rigor

## Future Enhancements

### Potential Extensions

1. **Multi-format Support**
   - PDF parsing
   - Google Slides integration
   - Markdown input

2. **Comparative Analysis**
   - Compare multiple proposals
   - Benchmark against standards
   - Track improvements over time

3. **Custom Evaluation Criteria**
   - Domain-specific checks
   - Company-specific standards
   - Configurable scoring weights

4. **Interactive Mode**
   - Web interface
   - Real-time feedback
   - Collaborative editing

5. **Integration Capabilities**
   - CI/CD pipeline integration
   - Slack/Teams notifications
   - API endpoints

## Security & Privacy

- API keys stored in environment variables
- No data persistence by default
- Local processing of documents
- User controls data sent to OpenAI

## Performance Considerations

- API latency: ~5-15 seconds per evaluation
- Cost: ~$0.01-0.05 per presentation (GPT-4)
- Scalability: Limited by OpenAI rate limits
- Optimization: Batch processing for multiple files

## Limitations

1. **Context Window:** Very large presentations may exceed token limits
2. **Visual Content:** Cannot analyze images, charts, or design
3. **Domain Knowledge:** Limited by model's training data
4. **Subjectivity:** Evaluation reflects model biases
5. **Language:** Primarily English-focused

## Success Metrics

FaultLine is successful when it:
- Identifies issues that teams missed
- Prevents failures before they happen
- Improves proposal quality measurably
- Saves time in review processes
- Builds team confidence in their ideas

---

**Version:** 1.0
**Last Updated:** 2026-02-15
