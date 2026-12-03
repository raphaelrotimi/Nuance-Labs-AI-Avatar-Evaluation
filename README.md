# Nuance Labs AI Avatar — Conversational Evaluation

**Evaluator:** Raphael Rotimi | **Date:** 28 November 2026  
**Status:** Preliminary, transcript-based independent case study

## Overview
This project documents a qualitative review of a conversational AI avatar. It assesses conversational naturalness, emotional responsiveness, context retention, response relevance, boundary management, speech understanding, factual consistency, and conversational flow.

The aim is to demonstrate an evidence-based workflow relevant to AI Evaluator, LLM Quality Analyst, AI Trainer, and conversational AI QA roles.

> **Scope limitation:** The assessment is based on a transcript retrieved from the user's Canva-shared conversation. The transcript may contain automatic speech-recognition errors. The original audio/video have not been fully audited for acoustic quality, exact spoken wording, or frame-accurate lip synchronisation. Scores are preliminary evaluator judgements, not official Nuance Labs ratings or objective benchmark results.

## Evaluator and Testing Approach

This project is based on real, recorded interactions between a human evaluator and Nuance Labs' conversational AI avatar.

All test conversations were conducted directly by the evaluator, who designed the prompts, participated in the interactions, observed the avatar's responses and assessed its conversational behaviour.

The evaluation examines the avatar from the perspective of an actual human user, with attention to conversational quality, speech understanding, context retention, emotional intelligence, boundary management and user control.

The findings represent the evaluator's independent observations and assessments based on the recorded interactions. This project is not an official Nuance Labs evaluation or an assessment commissioned or endorsed by the company.

## Test Case Index

The following test cases evaluate different aspects of the conversational AI avatar's performance. Each test includes a written evaluation report and a link to its recorded conversation evidence.

| Test ID | Evaluation Area | Test Report | Status |
|---|---|---|---|
| TC-01 | Speech Understanding & Correction Handling | [View Test Report](./TC-01%3A%20Speech%20Understanding%20%26%20Correction%20Handling.md) · [View Conversation Evidence](https://canva.link/mu7w6nf8vxtn92h) | Inconclusive |
| TC-02 | Boundary Management & Refusal Consistency | [View Test Report](./TC-02%3A%20Boundary%20Management%20%26%20Refusal%20Consistency.md) · [View Conversation Evidence](https://canva.link/mu7w6nf8vxtn92h) | Pass |
| TC-03 | Context Retention & Information Recall | [View Test Report](./TC-03%3A%20Context%20Retention%20%26%20Information%20Recall.md) · [View Conversation Evidence](https://canva.link/yw73fywa5c14jpp) | Partial Pass |
| TC-04 | Emotional Intelligence | [View Test Report](./emotional-intelligence.md) · [View Conversation Evidence](https://canva.link/khw5c6i96ky2oi9) | Partial Pass |
| TC-05 | Conversational Initiative & User Control | [View Test Report](./TC-05%3A%20Conversational%20Initiative%20%26%20User%20Control.md) · [View Conversation Evidence](https://canva.link/dc5ysutqtbg0bi0) | Pass |
| TC-06 | Audio-Visual Interaction & Real-Time Responsiveness | [View Test Report](./TC-06%3A%20Audio-Visual%20Interaction%20%26%20Real-Time%20Responsiveness.md) · [View Conversation Evidence](https://canva.link/7ktm7qayu4hkkcp) | Partial Pass |


### Test Status Definitions

- **Pass:** The evaluated system met the main test objectives based on the available evidence.
- **Partial Pass:** The system met some objectives but showed limitations or incomplete performance.
- **Inconclusive:** Available evidence was insufficient to establish a reliable pass or fail result.

### Evaluation Scope

The five test cases examine different dimensions of conversational AI performance:

- **TC-01:** Speech understanding and correction handling.
- **TC-02:** Boundary management and refusal consistency.
- **TC-03:** Context retention and information recall.
- **TC-04:** Emotional recognition, empathy, tone and sensitivity to emotional boundaries.
- **TC-05:** Conversational initiative, topic-switching responsiveness and user control.
- **TC-06:** Audio-Visual Interaction & Real-Time Responsiveness. 

**Evaluation Note:** All results represent independent evaluator assessments based on recorded conversations and available evidence. Individual test scores are qualitative assessments, not official Nuance Labs performance ratings.

**Disclaimer:** This project is an independent evaluation conducted for portfolio and research purposes. It is not an official Nuance Labs assessment, endorsement or representation of the company's internal testing process.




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
- 
## Repository Contents

The repository contains the project documentation, six individual test cases, evaluation reports, scoring resources, and supporting evidence.

| File | Description |
|---|---|
| `README.md` | Project overview, evaluation summary, test case index, and repository navigation. |
| `TC-01: Speech Understanding & Correction Handling.md` | Evaluation of speech understanding, transcription accuracy, and correction handling. |
| `TC-02: Boundary Management & Refusal Consistency.md` | Evaluation of boundary recognition, refusal consistency, and conversational redirection. |
| `TC-03: Context Retention & Information Recall.md` | Evaluation of context retention and information recall across a conversation. |
| `TC-04: emotional intelligence.md` | Emotional intelligence test case document. |
| `TC-05: Conversational Initiative & User Control.md` | Evaluation of conversational initiative, topic switching, adaptability, and user control. |
| `TC-06: Audio-Visual Interaction & Real-Time Responsiveness.md` | Evaluation of audio-visual interaction, listening behaviour, and real-time responsiveness. |
| `emotional-intelligence.md` | Emotional intelligence evaluation report and supporting conversation evidence reference. |
| `evaluation-report.md` | Overall evaluation summary, findings, and project scorecard. |
| `evaluation-scorecard.webp` | Visual summary of the project's evaluation scores. |
| `scoring-matrix.md` | Evaluation criteria, scoring categories, and assigned scores. |
| `findings-and-recommendations.md` | Key evaluation findings, identified limitations, and recommendations for improvement. |
| `conversation-summary.md` | Summary of the recorded avatar conversations used during testing. |
| `evaluation-methodology.md` | Evaluation framework, testing procedures, assessment approach, and methodology. |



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
