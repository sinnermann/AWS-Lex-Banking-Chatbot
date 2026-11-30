# 🤖 AWS Lex Banking Chatbot (`FinalProjectBankerBot`) — Multi-Slot Transfers, Context Carryover & Lambda Fulfillment

👉 **[View the Complete Step-by-Step AWS Console Walkthrough & Screenshots](WALKTHROUGH.md)**

An interactive, multi-turn conversational banking assistant built on **Amazon Lex V2** and **AWS Lambda (Python)**. `FinalProjectBankerBot` greets customers, handles unrecognized inputs gracefully, resolves custom account types with synonyms, checks account balances via AWS Lambda fulfillment, carries over authentication context across follow-up turns, and processes multi-slot fund transfers with user confirmation prompts.

---

## 🏗️ Chatbot Architecture & Key Capabilities

1. **Bot Foundation & Conversational Guardrails (`FinalProjectBankerBot`):**
   - Configured in **Amazon Lex V2** (`English (US)`, _Danielle_ voice, `0.40` intent classification confidence threshold, and a 5-minute idle session timeout).
   - **`WelcomeIntent`:** Recognizes greetings and help requests to introduce the assistant (`BB`, the Banking Bot).
   - **`FallbackIntent`:** Customized with clear recovery prompts and response variations that guide users toward supported banking actions (checking balances, transferring funds, and making payments).
2. **Custom Slot Type with Synonym Resolution (`accountType`):**
   - Restricted strictly to explicit slot values (**`Checking`**, **`Savings`**, and **`Credits`**) while mapping natural-language synonyms (`credit card`, `visa`, `mastercard`, `amex`, `american express`) to the canonical `Credits` value.
3. **Serverless Balance Inquiry (`CheckBalance` + `BankingBotEnglish` Lambda):**
   - Captures `accountType` and `dateOfBirth` (`AMAZON.Date`), invokes the **`BankingBotEnglish`** Python Lambda function via `TestBotAlias`, and returns dynamic account balance figures.
4. **Session Context Carryover (`FollowupCheckBalance` + `contextCheckBalance`):**
   - Emits an **Output Context (`contextCheckBalance`)** with a short security TTL (**5 turns or 90 seconds**) upon completing `CheckBalance`.
   - `FollowupCheckBalance` consumes `contextCheckBalance` as an **Input Context** and populates `dateOfBirth` automatically via `#contextCheckBalance.dateOfBirth`, letting users check additional accounts (_"How about my savings account?"_) without re-entering their birth date.
5. **Multi-Slot Fund Transfers & Confirmation Flow (`TransferFunds`):**
   - Reuses the `accountType` custom slot type across two distinct slots (**`sourceAccountType`** and **`targetAccountType`**) alongside **`transferAmount`** (`AMAZON.Number`).
   - Supports both step-by-step slot elicitation and single-utterance slot filling, followed by an explicit confirmation prompt and graceful cancellation handling.
6. **Visual Dialog Inspection:**
   - Validated end-to-end conversation paths using Amazon Lex's **Conversation flow** timeline and **Visual builder** node graph.

---

## 📂 Repository Structure

```text
├── README.md          # Architecture overview, intents, custom slots & context carryover summary
├── WALKTHROUGH.md     # Complete polished step-by-step AWS Console guide with all screenshots
└── images/            # Console screenshots covering bot setup, slots, contexts, Lambda & testing
```
