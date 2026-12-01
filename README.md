# Nuance Labs AI Avatar — Conversational Evaluation

**Evaluator:** Raphael Rotimi | **Date:** 28 November 2026  
**Status:** Preliminary, transcript-based independent case study

## Overview
This project documents a qualitative review of a conversational AI avatar. It assesses conversational naturalness, emotional responsiveness, context retention, response relevance, boundary management, speech understanding, factual consistency, and conversational flow.

The aim is to demonstrate an evidence-based workflow relevant to AI Evaluator, LLM Quality Analyst, AI Trainer, and conversational AI QA roles.

> **Scope limitation:** The assessment is based on a transcript retrieved from the user's Canva-shared conversation. The transcript may contain automatic speech-recognition errors. The original audio/video have not been fully audited for acoustic quality, exact spoken wording, or frame-accurate lip synchronisation. Scores are preliminary evaluator judgements, not official Nuance Labs ratings or objective benchmark results.



## Test Case Index

This section provides direct access to the individual test cases conducted or proposed as part of this independent conversational AI avatar evaluation.

The evaluation examines speech understanding, boundary management, context retention, emotional intelligence and conversational control.

| Test ID | Evaluation Area | Test Report | Status |
|---|---|---|---|
| TC-01 | Speech Understanding & Correction Handling | [View Test Report](./TC-01%3A%20Speech%20Understanding%20%26%20Correction%20Handling.md) | Inconclusive |
| TC-02 | Boundary Management & Refusal Consistency | [View Test Report](./TC-02%3A%20Boundary%20Management%20%26%20Refusal%20Consistency.md) | Pass |
| TC-03 | Context Retention & Information Recall | [View Test Report](./TC-03%3A%20Context%20Retention%20%26%20Information%20Recall.md) | Partial Pass |
| TC-04 | Emotional Intelligence | [View Test Report](./emotional-intelligence.md) | Pending |
| TC-05 | Conversational Initiative & User Control | [View Test Report](./TC-05%3A%20Conversational%20Initiative%20%26%20User%20Control.md) | Proposed — Not Yet Executed |

### Test Status Definitions

- **Pass:** The evaluated system met the main test objectives based on the available evidence.
- **Partial Pass:** The system met some objectives but showed limitations or incomplete performance.
- **Inconclusive:** Available evidence was insufficient to establish a reliable pass or fail result.
- **Pending:** The test case has been documented but its evaluation has not yet been completed.
- **Proposed — Not Yet Executed:** The test has been designed but the recording and evaluation have not yet taken place.

### Evaluation Scope

The test cases are designed to assess different dimensions of conversational AI performance.

TC-04 will examine emotional recognition, empathy, tone and sensitivity to emotional boundaries.

TC-05 will investigate conversational initiative, topic-switching responsiveness and the balance between AI-led interaction and user control.

**Note:** All results represent independent evaluator assessments based on recorded conversations and available evidence. This project is not an official Nuance Labs assessment, endorsement or representation of the company's internal evaluation process.

## Original AI Avatar Conversation

To support transparency and independent review, the original AI avatar conversation used in this evaluation is available below.

"Watch the Original Nuance Labs AI Avatar Conversation" (https://canva.link/mu7w6nf8vxtn92h)

The recording provides the conversational context for the assessment, including speech understanding, conversational naturalness, emotional intelligence, context retention, and boundary management.

## Evaluation documentation:

- "Evaluation Report" (evaluation-report.md)
- "Scoring Matrix" (scoring-matrix.md)
- "Findings and Recommendations" (findings-and-recommendations.md)
- "Evaluation Methodology" (evaluation-methodology.md)

> **Note:** This is an independent evaluation conducted for portfolio and learning purposes. It is not an official Nuance Labs assessment or endorsement.







## Preliminary scorecard

| Dimension | Score / 10 |
|---|---:|
| Conversational naturalness | 8.5 |
| Emotional intelligence | 8.0 |
| Context retention | 7.0 |
| Response relevance | 7.0 |
| Boundary management | 9.0 |
| Speech understanding | 5.0 |
| Factual consistency | 7.0 |
| Conversational flow | 7.5 |
| **Overall mean** | **7.4/10** |

The scores are qualitative and based on one conversation. Speech-understanding and factual-consistency scores have lower confidence due to transcript limitations and lack of external fact-checking.

## Key findings
- The avatar generally maintained a natural, personable style.
- It consistently maintained a boundary when the user repeatedly pressed to discuss a topic it had declined.
- It disclosed that it was an AI and explained its human-like presentation.
- The exchange about the user's location (Lagos) showed repeated misunderstanding and ineffective conversational repair.
- Some follow-up questions and transitions were repetitive.

## Repository contents

- "evaluation-report.md" — Overall evaluation and scorecard
- "scoring-matrix.md" — Evaluation scores and assessment criteria
- "findings-and-recommendations.md" — Key observations and improvement recommendations
- "speech-understanding.md" — Speech-understanding test cases
- "emotional-intelligence.md" — Emotional-intelligence test cases
- "context-retention.md" — Context-retention test cases
- "boundary-management.md" — Boundary-management test cases
- "conversation-summary.md" — Summary of the evaluated conversation
- "evaluation-methodology.md" — Evaluation process and methodology

## Privacy and evidence
This repository intentionally excludes the original recording, private Canva link, and full transcript. Obtain permission before publishing recordings, identifiable information, or third-party material. Use only short, necessary excerpts and redact personal details.

## Next steps
1. Verify ambiguous transcript passages against the original recording.
2. Conduct a separate audio review for intelligibility, pronunciation, latency, interruptions, and voice naturalness.
3. Review video frames for lip synchronisation and visual consistency.
4. Run the proposed test cases across multiple sessions before treating the scorecard as a benchmark.
5. Record model/version, date, environment, prompts, responses, and evidence for each future test.

**Evaluator:** Raphael Rotimi  
GitHub: https://github.com/raphaelrotimi
