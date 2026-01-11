# AWS Lex IT Support Chatbot

A bilingual (English/Spanish) IT help desk chatbot built with **Amazon Lex V2** to guide store staff through common Tier‑1 issues like Wi‑Fi, POS lanes, phones, cameras, and scales, using structured decision trees based on an internal IT Field SOP.

---

## Overview

This project was created to:

- Give non‑technical store employees a **self‑service support channel** for the most common IT problems.
- Turn long, detailed **IT Field SOPs** into a **guided conversation** that is easier to follow than a static document.
- Practice building a **multi‑language Lex V2 bot** with intents, slots, and Lambda hooks.
- Log conversations and key details to **CloudWatch Logs** for testing and future improvement.

High‑level capabilities:

- English and Spanish support in a single Lex V2 bot.
- Intents for core categories such as internet/Wi‑Fi, POS, phones, cameras/DVR, printers/scanners, and scales.
- Step‑by‑step troubleshooting flows (“check this, then that”) modeled directly from the SOP.
- Optional data capture (store number, lane, device type) to help IT staff when escalation is needed.

> **Note:** The production SOP content is company‑specific, so the repository only includes **example intents and sample utterances**, not the full internal documentation.

---

## Architecture

High‑level flow:

```text
Users  →  Amazon Lex V2  →  (Optional) AWS Lambda  →  CloudWatch Logs
```

- Users interact with the bot via the **Lex V2 test console** (or an embedded web / contact‑center channel in the future).
- Lex V2 handles intent recognition, slot filling, and dialog state.
- An optional **Lambda function** can be used for:
  - Simple branching logic (e.g., “if this step fails, escalate”).
  - Lightweight validation (e.g., store number format).
- **CloudWatch Logs** capture conversation traces and Lambda logs for debugging and analysis.

---

## Components

- **Amazon Lex V2**
  - Single bot with **two locales**:
    - `en_US` – English
    - `es_US` – Spanish
  - Intents for:
    - Internet / Wi‑Fi issues
    - POS lane problems
    - Phone / VOIP issues
    - Cameras / DVR / NVR
    - Scales and label printers
    - Generic “other issue” / escalation
  - Sample utterances follow how store staff actually talk (“My lane is down”, “No hay internet en la oficina”, etc.).
  - Slot types for store/branch, lane or device number, issue type, and a short description.

- **AWS Lambda (optional)**
  - Simple Node.js or Python function (depending on repo) used to:
    - Validate and normalize slot values.
    - Decide whether to continue troubleshooting or route to human IT support.
    - Return structured messages back to Lex.

- **Amazon CloudWatch Logs**
  - Lex conversation logs enabled for:
    - Reviewing how users phrase real issues.
    - Identifying missing utterances or intents.
  - Lambda function logs for debugging logic and error cases.

---

## How It Works

1. **User invokes the bot**
   - In English or Spanish, via the Lex V2 test console (or an integrated channel).
   - Example:  
     - *“My register can’t connect to the internet.”*  
     - *“No tengo internet en la tienda.”*

2. **Lex detects the intent**
   - Based on training phrases, the bot maps the request to the correct intent (e.g., `InternetTroubleshooting`, `POSLaneIssue`, `CameraIssue`).

3. **Slots collect key details**
   - The bot asks for:
     - Store number / location
     - Device or lane number
     - Basic symptom (“no internet”, “card reader frozen”, “no video on monitor”)
   - All prompts are available in **both English and Spanish**.

4. **Guided troubleshooting**
   - The dialog walks the user through SOP steps, such as:
     - Check cable connections and indicator lights.
     - Confirm if other devices are affected.
     - Try a known safe reboot sequence for the device.
   - Each step is phrased in simple, non‑technical language.

5. **Resolution or escalation**
   - If the issue is resolved, the bot confirms and closes the conversation.
   - If not, the bot collects a short summary and marks the case as needing IT follow‑up (how this is stored/escalated can vary by implementation).
   - All steps are logged in CloudWatch for review.

---

## AWS Services Used

- **Amazon Lex V2** – Core conversational interface and multilingual support.
- **AWS Lambda** – Optional fulfillment and validation logic for certain intents.
- **Amazon CloudWatch Logs** – Conversation and Lambda logging for testing and tuning.

---

## Project Goals

- Build a **Tier‑1 IT support assistant** that:
  - Reduces repeated “how do I fix this?” calls for common issues.
  - Makes SOPs easier to follow than PDF or Word documents.
  - Provides consistent instructions across all stores and shifts.
- Gain hands‑on experience with:
  - Lex V2 multi‑language configuration.
  - Intent design, slot types, prompts, and confirmation messages.
  - Basic Lambda fulfillment and CloudWatch‑based debugging.

---

## Implementation Details

### Lex V2 Bot Design

- **Bot name:** (example) `StoreITSupportBot`
- **Locales:**
  - `en_US` – English  
  - `es_US` – Spanish
- **Key Intents (examples):**
  - `InternetWifiIssue`
  - `POSLaneIssue`
  - `PhoneIssue`
  - `CameraDVRIssue`
  - `ScaleIssue`
  - `OtherITProblem`
- **Slots:**
  - `StoreNumber` – store or branch identifier.
  - `LaneOrDeviceNumber` – lane number, camera ID, etc.
  - `IssueDescription` – short free‑text description.
  - Additional yes/no slots for branching (“Did the lights come back on?”, “Can you see video now?”).

Each intent uses:

- **Sample utterances** that match real‑world phrasing from the SOP and field experience.
- **Prompt messages** tuned separately in English and Spanish to stay friendly and clear.
- **Closing messages** summarizing the steps taken and whether the issue was fixed.

### Lambda Fulfillment (Optional)

If enabled in the repo, the Lambda function:

- Validates slot values (e.g., that store numbers look correct).
- Applies simple branching logic (e.g., if a step fails 2–3 times, recommend escalation).
- Returns Lex responses with structured messages (text plus optional rich‑metadata).

---

## Challenges & Lessons Learned

- **Designing intents from SOPs**  
  Converting long, detailed technical procedures into natural conversation required breaking steps down into **small, clear prompts** and deciding where to branch vs. keep linear.

- **Bilingual experience**  
  Spanish prompts needed to preserve the meaning of the English SOPs while still sounding natural. Care was taken to keep terminology consistent (e.g., lanes, registers, DVR) but easy for store staff to understand.

- **Keeping it simple for the user**  
  It was important not to overload the conversation with too many questions. The final design tries to balance **enough detail for IT** with **a short, guided flow for store staff**.

---

## Next Steps

Planned or possible enhancements:

- Add an integration to **create tickets automatically** in an ITSM or help desk tool.
- Capture **simple analytics** (e.g., most common issue types) for IT leadership.
- Expand intents for more edge cases and advanced troubleshooting.
- Publish the bot to more channels (web widget, phone, or chat platform).

---

## Running the Project

Because Lex configurations are mostly stored in AWS rather than files, the repository focuses on:

- Example intent definitions and training utterances.
- Sample Lambda function code (if used).
- Notes on how to recreate the bot in your own AWS account.

To experiment with a similar setup:

1. Create a new **Lex V2** bot in your AWS account.
2. Add the **English** and **Spanish** locales.
3. Recreate or import the example intents and slot types.
4. (Optional) Attach the Lambda function for fulfillment and enable CloudWatch logging.
5. Use the Lex test console to simulate common issues and refine the dialogs.

---

## Credits & References

- Internal **IT Field SOP** for real‑world troubleshooting flows (not included in the repo).
- AWS documentation and YouTube tutorials on **Amazon Lex V2** setup and best practices.
