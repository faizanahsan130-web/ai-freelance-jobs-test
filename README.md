# AI Freelance Jobs Test

A test workflow that classifies freelance job postings and scores them, so only clear, worthwhile jobs are pursued and vague or risky jobs are filtered out.

> No secrets are stored in this repository. Keep API keys, passwords, and tokens in a secure secret manager or environment variables, never in source files.

## How It Works

1. **Intake** - Take a freelance job posting with its title, description, budget, and deadline.
2. **Classify** - Classify the job by type and category (for example data entry, automation, CRM, or web work) and by how clearly the work is defined.
3. **Score** - Score the job on clarity of scope, deliverable definition, budget fit, deadline realism, and client signals.
4. **Verdict** - Jobs that meet the threshold pass and are worth applying to; jobs below the threshold fail and are skipped or flagged for clarification.

## Test Cases

| Case | Job type | Expected score | Expected verdict |
| --- | --- | --- | --- |
| Clear data-entry job with a defined deliverable, budget, and deadline | Data entry | **100** | **Pass** |
| Vague job with an unclear scope and missing details | Unclear / vague | **50** | **Fail** |

- The clear data-entry job scores **100 and passes**: the scope is specific, the deliverable is defined, and the budget and deadline are stated.
- The vague job scores **50 and fails**: the scope is unclear, key details are missing, and applying would risk wasted time, revisions, or a dispute.

## Scoring Signals

Positive signals:

- Specific title and detailed description.
- Clear deliverable and acceptance criteria.
- Stated budget that fits the scope.
- Realistic deadline.

Negative signals:

- Vague scope ("help with tasks", "need expert urgently") with no deliverable.
- Missing or unrealistic budget or deadline.
- Contradictions between title, description, and requirements.

## Output Format

```text
Job: <title>
Classification: <category / type>
Score: <0-100>
Verdict: Pass / Fail
Reasons: <main positive and negative signals>
```
