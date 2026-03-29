# Execution Templates

## 1. New Feature
### Goal
Ship a new capability with scoped planning, implementation ownership, review, and release hygiene.

### Flow
1. Clarify brief
2. Scout current codebase
3. Split workstreams
4. Assign execution ownership
5. Run review and tests
6. Prepare release handoff

## 2. Bugfix
### Goal
Find root cause first, then ship the minimum safe fix.

### Flow
1. Reproduce
2. Generate hypotheses
3. Collect evidence
4. Identify root cause
5. Implement minimum fix
6. Run regression checks

## 3. Refactor
### Goal
Improve maintainability without breaking current behavior.

### Flow
1. Audit current structure
2. Define boundaries and non-goals
3. Refactor in phases
4. Verify behavior after each phase
5. Ship incrementally

## 4. PR Review
### Goal
Evaluate change quality independently from the implementer.

### Flow
1. Read scope and intent
2. Review correctness
3. Review risks and regressions
4. Review test adequacy
5. Produce a severity-rated summary

## 5. Security Audit
### Goal
Review sensitive code paths with trust-boundary awareness.

### Flow
1. Map sensitive surfaces
2. Check input validation and authorization
3. Review secrets and unsafe defaults
4. List abuse cases
5. Produce findings and mitigation actions
