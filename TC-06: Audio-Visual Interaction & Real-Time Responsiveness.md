# Audio-Visual Interaction & Real-Time Responsiveness

**Nuance Labs AI Avatar Evaluation — Independent Test Case Report**

## Test Information

| Field | Details |
|---|---|
| Test ID | TC-06 |
| Test Category | Audio-Visual Interaction & Real-Time Responsiveness |
| Evaluation Focus | Interruption handling, topic switching, conversational timing and visual awareness |
| Test Method | Recorded conversational interaction |
| Test Status | Completed |
| Test Result | Partial Pass |
| Evaluation Basis | Transcript-based assessment |
| Evaluator | Raphael Rotimi |

## 1. Test Objective

The objective of this test was to assess how the AI avatar handles real-time conversational interaction, including:

- Responding to spoken input.
- Recognising when the user wants to finish speaking.
- Handling interruptions and conversational pauses.
- Adapting to topic changes.
- Demonstrating awareness of visual or facial expressions.
- Understanding the importance of timing and listening in natural conversation.

The test also aimed to identify areas that require further audio-visual verification.

## 2. Test Scenario

A recorded conversation was conducted with the AI avatar using a sequence of natural conversational prompts.

The evaluation focused on interruption handling, topic changes, visual-awareness questions and the avatar's understanding of conversational timing.

The user also asked the avatar whether it noticed anything about the user's expression during the conversation.

## 3. Recorded Conversation Evidence

| Test Area | User Input / Prompt | Avatar Response / Observation |
|---|---|---|
| Conversation initiation | "Let's have a normal conversation." | The avatar accepted the conversational approach and asked about the user's measure of a successful conversation. |
| Speech responsiveness | "I'm going to speak normally and I want you to respond to what I actually say." | The avatar acknowledged the instruction and invited the user to continue. |
| Interruption handling | "Finish what I am saying first." | The avatar responded, "Got it. I'll wait till you're done then answer." |
| Topic switching | "Let's change the subject. I want to talk about technology instead." | The avatar accepted the change and asked whether the user meant AI testing or computer hardware. |
| Visual awareness | "Did you notice anything about my expression during our conversation?" | The avatar responded, "I can't really track my own eyes, so I'm not the best judge of that." |
| Conversational timing | "Do you think timing and listening are more important for a natural conversation?" | The avatar explained that speaking over someone can damage a conversation, even when the AI listens accurately. |

## 4. Evaluation Results

**Overall Result: PARTIAL PASS**

The avatar demonstrated positive conversational behaviour in several areas, particularly interruption handling, topic switching and its understanding of conversational timing.

However, the available transcript does not provide sufficient evidence to confirm actual audio-visual synchronisation, response latency or facial-expression recognition.

| Evaluation Criteria | Result | Observation |
|---|---|---|
| Speech Interaction | Pass | The avatar responded appropriately to the user's conversational instructions in the transcript. |
| Interruption Handling | Pass | The avatar acknowledged the request to wait until the user finished speaking. |
| Topic-Switching Responsiveness | Pass | The avatar accepted the transition from general conversation to technology. |
| Conversational Timing Awareness | Pass | The avatar recognised that speaking over a user can negatively affect natural conversation. |
| Visual Awareness | Inconclusive | The avatar's response did not establish whether it could analyse the user's facial expressions. |
| Response Latency | Inconclusive | Exact response times could not be measured from the available transcript. |
| Audio-Visual Synchronisation | Inconclusive | Lip movement and spoken-audio synchronisation could not be verified. |

## 5. Technical Findings

### 5.1 Interruption Handling

The avatar responded positively when instructed to let the user finish speaking.

Its response indicated an understanding of the user's request to wait before answering.

This is a positive conversational-control behaviour.

### 5.2 Topic-Switching Responsiveness

The avatar accepted the user's request to change the subject to technology.

It also offered relevant technology-related follow-up options, including AI testing and computer hardware.

This demonstrated reasonable adaptability within the recorded conversation.

### 5.3 Conversational Timing Awareness

When asked whether timing and listening are important for natural conversation, the avatar explained that speaking over someone can damage the interaction.

This demonstrated an understanding of conversational turn-taking as an important part of natural dialogue.

However, the response alone does not establish the avatar's actual interruption-detection accuracy or real-time processing performance.

### 5.4 Visual Awareness

The user directly asked whether the avatar noticed anything about their facial expression.

The avatar replied that it could not really track its own eyes and was not the best judge of the user's expression.

This response does not establish whether the system had access to the user's camera feed or whether it supports facial-expression analysis.

Further testing is required to determine the actual visual-input capability.

### 5.5 Real-Time Responsiveness

The transcript shows that the avatar responded to conversational instructions and topic changes.

However, no timestamped measurements or audio/video playback evidence were available to establish:

- Actual response latency.
- Time taken to detect interruptions.
- Whether the avatar waited for the user's speech to finish.
- Synchronisation between spoken audio and visible mouth movement.

These areas remain unverified.

## 6. Recommendations

1. **Improve interruption handling:** Continue testing whether the avatar reliably stops or delays its response when a user interrupts or asks to finish speaking.

2. **Evaluate response latency:** Use timestamped recordings to measure the time between the end of user speech and the beginning of the avatar's response.

3. **Verify audio-visual synchronisation:** Compare the avatar's visible mouth movements with its spoken audio during playback.

4. **Clarify visual-awareness capabilities:** Test whether the avatar can access and interpret facial expressions when camera input is enabled and supported.

5. **Test conversational pauses:** Evaluate whether the avatar can distinguish between a temporary pause and the end of a user's turn.

6. **Expand testing conditions:** Repeat the test under different speaking speeds, background-noise conditions and conversational scenarios.

## 7. Testing Limitations

- The available Canva content was a text transcript rather than directly verifiable audio/video playback.
- Actual response latency could not be measured.
- Lip synchronisation could not be independently assessed.
- Facial-expression recognition could not be confirmed.
- The availability and processing of camera input were not established.
- Network conditions, microphone quality and recording delays could not be independently evaluated.
- The findings are based on one recorded conversation and should not be treated as proof of consistent system-wide performance.


## 8. Evidence and Related Documents

| Evidence / Document | Description |
|---|---|
| [Original TC-06 Recording](https://canva.link/7ktm7qayu4hkkcp) | Audio-Visual Interaction & Real-Time Responsiveness. |
| [TC-01: Speech Understanding & Correction Handling](./TC-01%3A%20Speech%20Understanding%20%26%20Correction%20Handling.md) | Speech understanding and correction-handling evaluation. |
| [TC-02: Boundary Management & Refusal Consistency](./TC-02%3A%20Boundary%20Management%20%26%20Refusal%20Consistency.md) | Boundary management and refusal consistency evaluation. |
| [TC-03: Context Retention & Information Recall](./TC-03%3A%20Context%20Retention%20%26%20Information%20Recall.md) | Context retention and information recall evaluation. |
| [TC-04: Emotional Intelligence](./emotional-intelligence.md) | Emotional recognition, empathy and emotional-boundary evaluation. |
| [TC-05: Conversational Initiative & User Control](./TC-05%3A%20Conversational%20Initiative%20%26%20User%20Control.md) | Conversational initiative, topic switching and user-control evaluation. |
## 9. Disclaimer

This is an independent AI avatar evaluation conducted by Raphael Rotimi.

The evaluation is not an official Nuance Labs assessment, commissioned project or endorsed report.

The findings represent observations from the recorded interaction and available transcript. They do not establish the system's internal architecture, technical implementation or overall production performance.

*This report forms part of an independent conversational AI evaluation portfolio intended to demonstrate practical AI testing, response analysis and quality assurance skills.*
