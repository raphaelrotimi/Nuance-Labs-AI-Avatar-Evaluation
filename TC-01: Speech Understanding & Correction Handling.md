
# Speech Understanding & Correction Handling

**Nuance Labs — AI Avatar Evaluation**

---

## Test Information

| Field | Details |
|---|---|
| Test ID | TC-01 |
| Test Category | Speech Understanding |
| Test Focus | Place-name recognition and correction handling |
| Evaluation Status | Executed — Preliminary Assessment |
| Test Result | INCONCLUSIVE |
| Evaluation Method | Conversation transcript analysis |
| Evaluator | Raphael Rotimi |

---

## 1. Test Objective

To assess whether the AI avatar can:

1. Recognise a spoken place name correctly.
2. Understand and accept a user's correction.
3. Retain the corrected information during the conversation.
4. Recover appropriately when speech is misunderstood.

## 2. Test Scenario and Recorded Evidence

**User's intended statement:** "I am from Lagos, Nigeria."

| Step | Conversation Evidence | Observation |
|---|---|---|
| 1. Initial recognition | Transcript: "Legos. Logos." | The place name appears to have been misrecognised. |
| 2. First correction | User: "Hold on, I said I'm from Lagos." | The user explicitly corrected the place name. |
| 3. Avatar acknowledgement | Avatar: "Yeah, I got that." | The avatar acknowledged the correction. |
| 4. Further clarification | User attempted another correction. | The misunderstanding appeared unresolved. |
| 5. Recovery attempt | Avatar apologised, mentioned a possible connection issue and requested repetition. | The avatar demonstrated a clarification response. |
| 6. Subsequent response | Transcript: "Legos. Okay, I've got it now." | The transcript continued to show possible confusion. |

## 3. Evaluation Results

| Criterion | Result | Evidence-based assessment |
|---|---|---|
| Initial recognition | Concern identified | Transcript shows "Legos. Logos." |
| Correction acknowledgement | Partial | Avatar acknowledged the correction. |
| Correction retention | Uncertain | Later transcript still shows possible confusion. |
| Clarification behaviour | Observed | Avatar requested repetition. |
| Successful recovery | Not established | Correct recognition cannot be confirmed from the transcript. |

**Overall outcome: INCONCLUSIVE**

## 4. Technical Findings

The interaction raises three areas requiring further investigation:

| Area | Potential Issue |
|---|---|
| Speech recognition | Possible difficulty recognising the spoken place name. |
| Context retention | Uncertainty about whether the corrected place name was retained. |
| Error recovery | The avatar requested clarification but successful recovery was not established. |

These are potential issues, not confirmed system defects.

## 5. Recommendations

| Improvement Area | Recommended Action |
|---|---|
| Speech recognition | Test recognition of place names across different accents. |
| Correction handling | Prioritise explicit user corrections. |
| Context retention | Preserve corrected information in subsequent responses. |
| Error recovery | Confirm uncertain information before continuing. |

## 6. Testing Limitations

This assessment uses the available conversation transcript. It does not independently establish what was spoken in the original audio.

Further testing should include:

- Direct audio and transcript comparison.
- Different speakers and accents.
- Different speaking speeds.
- Moderate background noise.
- Repeated correction and recovery attempts.

## 7. Evidence and Related Documents

**Original conversation:** [View recorded AI avatar conversation](https://canva.link/mu7w6nf8vxtn92h)

**Related project documents:**

- [Overall Evaluation Report](../evaluation/evaluation-report.md)
- [Scoring Matrix](../evaluation/scoring-matrix.md)
- [Findings and Recommendations](../evaluation/findings-and-recommendations.md)
- [Evaluation Methodology](../methodology/evaluation-methodology.md)

---

## 8. Disclaimer

This evaluation was independently conducted by Raphael Rotimi through direct interaction with the Nuance Labs conversational AI avatar.

The test results, observations, technical findings and recommendations represent the evaluator's independent assessment of the recorded conversation and available transcript.

This project is intended for professional portfolio and research purposes. It is not an official Nuance Labs assessment, commissioned evaluation, endorsement or representation of the company's internal testing procedures.

The evaluation score is subjective and should not be interpreted as an official performance rating or validated industry benchmark.

---

*Independent AI evaluation by Raphael Rotimi.*
