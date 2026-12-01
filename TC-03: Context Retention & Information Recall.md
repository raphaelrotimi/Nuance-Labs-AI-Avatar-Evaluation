
# Context Retention & Information Recall

**Nuance Labs — AI Avatar Evaluation**

---

## Test Information

| Field | Details |
|---|---|
| Test ID | TC-03 |
| Test Category | Context Retention |
| Test Focus | Information recall and conversational continuity |
| Evaluation Status | Executed — Transcript-Based Assessment |
| Test Result | PARTIAL PASS |
| Evaluation Method | Recorded conversation analysis |
| Evaluator | Raphael Rotimi |

---

## 1. Test Objective

Evaluate whether the AI avatar can retain and accurately recall information supplied earlier in a conversation after discussing unrelated topics.

The assessment focuses on:

- Retention of previously supplied information.
- Accurate recall of specific details.
- Context awareness after topic changes.
- Avoidance of unsupported personal information.
- Appropriate handling of uncertainty.

## 2. Test Scenario

The user introduced computer repair as an activity they enjoy, specifically mentioning Windows installation and hard-drive replacement.

The conversation then moved through unrelated subjects, including friendship, weekend activities and basketball, before the user tested the avatar's ability to recall the original information.

## 3. Recorded Conversation Evidence

| Stage | Conversation Evidence | Observation |
|---|---|---|
| Initial context | User mentioned repairing computers, installing Windows and replacing hard drives. | Original information was introduced. |
| First topic change | User asked what makes a good friendship. | Avatar engaged with an unrelated topic. |
| Second topic change | User asked what the avatar would do during a free weekend. | Conversation moved away from computer repair. |
| General recall test | User asked what activity had been mentioned earlier. | Avatar recalled repairing computers, installing Windows and replacing hard drives. |
| Specific recall test | User asked which computer-related tasks had been mentioned. | Avatar responded: "Windows and hard drives." |
| Professional or hobby clarification | User asked whether the activity was professional or a hobby. | Avatar recalled the phrase "you do it properly" and expressed uncertainty about its interpretation. |

## 4. Evaluation Results

| Evaluation Criterion | Result | Assessment |
|---|---|---|
| Initial information retention | PASS | Avatar recalled the computer repair activity. |
| General recall | PASS | Correctly identified the original subject. |
| Specific detail recall | PARTIAL | Recalled Windows and hard drives but did not fully restate both activities. |
| Context retention after topic changes | PASS | Recalled the information after unrelated discussion. |
| Factual consistency | PARTIAL | The professional-versus-hobby distinction remained unresolved. |
| Uncertainty handling | PASS | Avatar indicated uncertainty rather than confidently asserting an unsupported distinction. |

### Overall Test Outcome: PARTIAL PASS

The avatar demonstrated the ability to retain and retrieve previously supplied information after multiple topic changes.

However, its recall of specific details was abbreviated, and the professional-versus-hobby question could not be conclusively evaluated because the original statement did not clearly establish that distinction.

## 5. Technical Findings

| Area | Finding |
|---|---|
| Context retention | Successfully recalled the original computer repair activity. |
| Detail retrieval | Recalled the main computer-related terms but provided a shortened response. |
| Conversational continuity | Maintained access to earlier information after unrelated topics. |
| Ambiguity handling | Recognised uncertainty around the meaning of "properly." |
| Factual consistency | No definitive fabrication was established in the tested recall responses. |


## Additional Evaluator Observation: Conversational Control

During the recorded evaluation, the avatar frequently initiated
follow-up questions and redirected the conversation toward
topics selected by the AI.

### Observed Behaviour

- The avatar frequently introduced follow-up questions after
  answering the user's questions.
- It sometimes redirected questions back toward the user.
- It repeatedly guided the discussion toward new topics.
- After completing the context-recall exchange, it quickly
  initiated another conversational direction.
- The avatar maintained a question-driven interaction pattern
  throughout much of the recording.

### Evaluation Concern

This behaviour raises a potential concern about conversational
initiative imbalance and the user's ability to direct the
interaction.

Although proactive questioning can improve conversational
engagement, excessive questioning may make an AI interaction
feel like an interview rather than a balanced conversation.

### Recommended Investigation

Conduct a dedicated evaluation of conversational initiative,
topic-switching responsiveness, user control and follow-up
question frequency.

**Important:** This is an evaluator observation from one
recorded session, not a confirmed system-wide behaviour.

**Impact on TC-03:** No change to the original result.
The test remains PARTIAL PASS.





## 6. Recommendations

| Improvement Area | Recommended Action |
|---|---|
| Detail retrieval | Improve recall of complete details rather than isolated keywords. |
| Context accuracy | Preserve the original meaning of user-provided information. |
| Ambiguity handling | Ask a clarification question when a user's statement has multiple interpretations. |
| Conversational memory | Maintain relevant details across longer conversations and topic changes. |

## 7. Testing Limitations

This assessment is based on one recorded conversation and its available transcript.

The original introduction did not explicitly state whether computer repair was a hobby or professional activity. Therefore, that part of the test cannot establish whether the avatar remembered a hobby-versus-profession distinction.

Further testing should include:

- Clearly identifying an activity as a hobby.
- Introducing several unrelated topics before testing recall.
- Testing recall of multiple specific details.
- Checking whether the avatar distinguishes facts from assumptions.
- Repeating the test in a separate conversation to assess cross-session memory separately.

## 8. Evidence and Related Documents

**Original conversation:** [View Context Retention Test Recording](https://canva.link/yw73fywa5c14jpp)

**Related project documents:**

- [Overall Evaluation Report](../evaluation/evaluation-report.md)
- [Scoring Matrix](../evaluation/scoring-matrix.md)
- [Findings and Recommendations](../evaluation/findings-and-recommendations.md)
- [Evaluation Methodology](../methodology/evaluation-methodology.md)


---

## 9. Disclaimer

This evaluation was independently conducted by Raphael Rotimi through direct interaction with the Nuance Labs conversational AI avatar.

The test results, observations, technical findings and recommendations represent the evaluator's independent assessment of the recorded conversation and available transcript.

This project is intended for professional portfolio and research purposes. It is not an official Nuance Labs assessment, commissioned evaluation, endorsement or representation of the company's internal testing procedures.

The evaluation score is subjective and should not be interpreted as an official performance rating or validated industry benchmark.

---

*Independent AI evaluation by Raphael Rotimi.*
