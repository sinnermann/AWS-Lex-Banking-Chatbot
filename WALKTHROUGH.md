# 📖 Step-by-Step AWS Console Walkthrough: Setting Up Multiple Slots & Context Carryover in an Amazon Lex Banking Chatbot

In this project, we build **`FinalProjectBankerBot`**, a multi-turn conversational banking assistant on **Amazon Lex V2** integrated with **AWS Lambda (Python)**. By the end of this walkthrough, the chatbot can greet customers, handle unrecognized requests gracefully, validate custom account types with synonyms, retrieve dynamic account balances via Lambda, remember user verification across follow-up questions using context tags, and execute multi-slot fund transfers with confirmation prompts.

---

## Step 1: Setting Up a New Amazon Lex Chatbot

### Objectives for Step 1

- Create a new Amazon Lex V2 chatbot named **`FinalProjectBankerBot`**.
- Configure **`WelcomeIntent`** to greet customers naturally.
- Customize **`FallbackIntent`** so the chatbot responds with helpful guidance when it does not understand user input.
- Create a custom slot type named **`accountType`** and wire it into **`CheckBalance`**.
- Integrate an **AWS Lambda** function (`BankingBotEnglish`) to return dynamic bank balance figures.
- Enable session context carryover so users can check additional account balances without re-entering their date of birth.

---

### Step 1A: Create `FinalProjectBankerBot`

1. Log in to your **AWS Management Console** and search for **Amazon Lex** in the top navigation bar:

![Search Amazon Lex in AWS Console](images/lex.png)

2. Open **Amazon Lex** and click **Create bot**:

![Amazon Lex Bots Dashboard](images/createBot.png)

3. Choose **Create a blank bot** and enter the **Bot configuration** details:
   - **Bot name:** `FinalProjectBankerBot`
   - **Description:** `Banker Bot to help customer check their balance and make transfers.`

![Configure Bot Name and Description](images/createBot2.png)

4. Under **IAM permissions**, select **Create a role with basic Amazon Lex permissions** (this role will allow Lex to invoke our AWS Lambda function later).
5. Under **Children’s Online Privacy Protection Act (COPPA)**, select **No**.
6. Under **Idle session timeout**, retain the default **5 minutes**, then click **Next**:

![Configure COPPA and Idle Session Timeout](images/createBot3.png)

7. Configure the bot's language and voice settings:
   - **Language:** Keep **English (US)** to access Amazon Lex's full feature set.
   - **Voice interaction:** Open the voice dropdown (defaulting to **Danielle**) and preview available voices to select your preferred tone.
   - **Intent classification confidence score threshold:** Keep the default **`0.40`**.
8. Click **Done**:

![Configure Bot Language and Voice Settings](images/createBot4.png)

---

### Step 1B: Configure `WelcomeIntent`

1. Once the bot initializes, Amazon Lex automatically opens a default intent editor (`Intent: NewIntent`).
2. Under **Intent details**, configure:
   - **Intent name:** `WelcomeIntent`
   - **Description:** `Welcoming a user when they say hello.`

![Configure WelcomeIntent Name and Description](images/IntentCr1.png)

3. Scroll down to the **Sample utterances** panel, switch to the **Plain text** view, and enter the representative phrases that will trigger this greeting intent:
   ```text
   Hi
   Hello
   I need help
   Can you help me?
   ```

![Add Sample Utterances for WelcomeIntent](images/SampleUtterances.png)

4. Scroll down to **Closing response**, expand **Response sent to the user after the intent is fulfilled**, and enter the greeting message:
   `Hi! I'm BB, the Banking Bot. How can I help you today?`
5. Click **Save intent**, then click **Build** near the top of the console (building typically takes ~30 seconds).
6. Once the build completes, click **Test** to open the interactive chat simulator. Test several greetings and unrecognized phrases (`Help me`, `Hiya`, `How are you`, `Good morning`) to verify intent recognition:

![Testing WelcomeIntent and Unrecognized Utterances](images/Test.png)

---

### Step 1C: Customize `FallbackIntent`

By default, Amazon Lex responds to unrecognized input with `"Intent FallbackIntent is fulfilled"`, which is unhelpful to end users. Let's replace it with clear, actionable guidance.

1. In the left-hand navigation panel, select **`FallbackIntent`**.
2. Scroll down to **Closing response** and expand **Response sent to the user after the intent is fulfilled**.
3. In the primary **Message** field, enter:
   `Sorry I am having trouble understanding. Can you describe what you'd like to do in a few words? I can help you find your account balance, transfer funds and make a payment.`
4. Under **Variations**, add an alternative clarification prompt (`Well, please be specific with your questions.`) so the chatbot varies its responses naturally:

![Configure Custom FallbackIntent Message and Variations](images/FallBackIntentSetup.png)

5. Click **Save intent**, click **Build**, and click **Test**.
6. Send a few phrases that previously triggered the generic fallback (`whats up?`) to confirm your customized clarification response appears:

![Testing Custom FallbackIntent Response](images/Test2.png)

---

### Step 1D: Create the `accountType` Custom Slot Type

1. In the left-hand navigation menu, select **Slot types**.
2. Click **Add slot type** and choose **Add blank slot type**:

![Add Blank Custom Slot Type](images/creatingSlots.png)

3. Enter **`accountType`** as the **Slot type name** and click **Add**.
4. In the **Slot value resolution** panel, select **Restrict to slot values** so Amazon Lex maps inputs strictly to valid bank account categories.
5. Add the three supported account types under **Slot type values**:
   - Enter **`Checking`** and click **Add value** (or press `Enter`).
   - Enter **`Savings`** and click **Add value** (or press `Enter`).
   - Enter **`Credits`** (or `Credit`), and add natural-language synonyms in the second column (pressing `;` after each synonym):
     - `credit card`
     - `visa`
     - `mastercard`
     - `amex`
     - `american express`
6. Click **Add value**, then click **Save slot type**:

![Configure accountType Values and Credit Synonyms](images/creatingSlots2.png)

---

### Step 1E: Create and Test the `CheckBalance` Intent

1. Return to **Intents** in the left-hand navigation panel, click **Add intent**, and select **Add empty intent**.
2. Enter **`CheckBalance`** as the **Intent name** and click **Add**:

![Create CheckBalance Empty Intent](images/IntentCr2.png)

3. Under **Intent details**, enter the description:
   `Intent to check the balance in the specified account type.`
4. Scroll to **Sample utterances**, switch to **Plain text**, and paste the following utterances (notice how `{accountType}` allows users to specify the account inline):
   ```text
   What’s the balance in my account?
   Check my account balance
   What’s the balance in my {accountType} account?
   How much do I have in {accountType} ?
   I want to check the balance
   Can you help me with account balance?
   Balance in {accountType}
   ```

![Configure Sample Utterances for CheckBalance](images/SampleUtterances2.png)

5. Scroll down to the **Slots** panel and click **Add slot**:

![CheckBalance Slots Configuration Panel](images/addingSlot.png)

6. Create the first required slot to capture the target account:
   - **Name:** `accountType`
   - **Slot type:** `accountType` _(the custom slot type created in Step 1D)_
   - **Prompts:** `For which account would you like your balance?`
   - Click **Add**:

![Add accountType Slot to CheckBalance](images/newSlot.png)

7. Click **Add slot** again to create the second required slot for user verification:
   - **Name:** `dateOfBirth`
   - **Slot type:** `AMAZON.Date`
   - **Prompts:** `For verification purposes, what is your date of birth?`
   - Click **Add**:

![Add dateOfBirth Verification Slot](images/slotDateOfBirth.png)

8. Click **Save intent**, click **Build**, and click **Test**.
9. Start a conversation by entering `I want to check my balance please` (or `what's the balance?`), then answer the prompts with an account type and birth date.
10. Click **Inspect** at the top of the test window to confirm Amazon Lex accurately extracted and stored both `accountType` and `dateOfBirth` slots:

![Inspect Captured Slots in CheckBalance Test](images/Test3.png)

11. Next, enter `What's the balance in my savings account?`—because `Savings` was provided inline in the utterance, Amazon Lex skips asking for the account type and prompts solely for your date of birth.

---

### Step 1F: Create the `BankingBotEnglish` AWS Lambda Function

1. Open **AWS Lambda** in the AWS Management Console and click **Author from scratch**:
   - **Function name:** `BankingBotEnglish`
   - **Runtime:** `Python 3.12` (or a newer Python 3 runtime such as `Python 3.14`)
   - Click **Create function**:

![Create BankingBotEnglish Lambda Function](images/lambdaFunction.png)

2. Scroll down to the **Code source** editor, open **`lambda_function.py`**, paste the fulfillment logic (which generates randomized dollar balances using `random` and `decimal` and formats Lex V2 response payloads), and click **Deploy**:

![Deploy Python Fulfillment Code in AWS Lambda](images/lambdaFunction2.png)

---

### Step 1G: Connect AWS Lambda to Amazon Lex (`TestBotAlias`)

1. Return to the **Amazon Lex** console, open **`FinalProjectBankerBot`**, and select **Aliases** under **Deployment** in the left-hand menu:

![Navigate to Bot Aliases in Amazon Lex](images/Aliases.png)

2. Click on the default **`TestBotAlias`**, then select **English (US)** under the **Languages** panel:

![Select English (US) Language Under TestBotAlias](images/Aliases2.png)

3. In the **Lambda function** configuration modal:
   - **Source:** `BankingBotEnglish`
   * **Lambda function version or alias:** `$LATEST`
   * Click **Save**:

![Associate BankingBotEnglish Lambda Function with TestBotAlias](images/Aliases3.png)

---

### Step 1H: Enable Lambda Fulfillment on `CheckBalance`

Connecting Lambda to the bot alias makes it available, but each intent must explicitly enable the fulfillment code hook.

1. Open the **`CheckBalance`** intent, scroll down to the **Fulfillment** panel, expand **On successful fulfillment**, and click **Advanced options**:

![CheckBalance Fulfillment Configuration](images/CheckBalanceFullfillmentBox.png)

2. Under **Fulfillment Lambda code hook**, select **Use a Lambda function for fulfillment** and click **Update options**:

![Enable Lambda Fulfillment Code Hook](images/CheckBalanceFullfillmentBoxAdvancedOptions.png)

3. Click **Save intent**, click **Build**, and click **Test**.
4. Request the balance for any account—`FinalProjectBankerBot` now invokes `BankingBotEnglish` and returns a formatted dollar balance (`$119.08`):

![Testing Dynamic Bank Balance Fulfillment from Lambda](images/Test4.png)

---

### Step 1I: Create an Output Context on `CheckBalance`

> **How Context Tags Work in Amazon Lex:**
> Context tags preserve state across multiple turns in a conversation so users do not have to repeat previously verified details:
>
> - **Output context tag:** Stores slot values in session memory after an intent completes so downstream intents can access them.
> - **Input context tag:** Restricts an intent to activate only when the specified context is active, allowing it to inherit stored slot values automatically.

1. On the **`CheckBalance`** intent page, scroll down to the **Contexts** panel.
2. Open the **Output contexts** dropdown and select **New context tag**.
3. Configure the context tag with a short expiration window for security:
   - **Context tag name:** `contextCheckBalance`
   - **Expires after:** `5` turns, or `90` seconds _(prevents sensitive birth date data from remaining active indefinitely)_
   - Click **Add**:

![Configure contextCheckBalance Output Context Tag](images/Context.png)

4. Click **Save intent**, click **Build**, and click **Test** to verify normal `CheckBalance` behavior remains intact:

![Verify CheckBalance Operation with Output Context Active](images/Test5.png)

---

### Step 1J: Create `FollowupCheckBalance` & Configure Context Carryover

1. Return to **Intents** in the left-hand menu, click **Add intent -> Add empty intent**, and configure:
   - **Intent name:** `FollowupCheckBalance`
   - **Description:** `Intent to allow a follow-up balance check request without authentication.`
   - **Input context:** `contextCheckBalance`
   - **Sample utterances:**
     ```text
     How about my {accountType} account?
     What about {accountType} ?
     And in {accountType} ?
     ```
   - **Slot 1:** Name: `accountType` | Prompt: `For which account would you like your balance?` | Slot type: `accountType`
   - **Slot 2:** Name: `dateOfBirth` | Prompt: `For verification purposes, what is your date of birth?` | Slot type: `AMAZON.Date`
   - Click **Save intent**:

![Create FollowupCheckBalance Intent with Input Context](images/newIntentFollowupCheckBalance.png)

2. **Wire Context Carryover for `dateOfBirth`:**
   - Still inside **`FollowupCheckBalance`**, expand the **`dateOfBirth`** slot and click **Advanced options**.
   - Scroll to the **Default values** panel and enter:
     `#contextCheckBalance.dateOfBirth`
     _(This instructs Amazon Lex to pull the user's verified `dateOfBirth` directly from the active `contextCheckBalance` session context.)_
   - Click **Add default value**, then click **Update slot**.
3. Scroll down to the **Fulfillment** panel -> **On successful fulfillment** -> **Advanced options** -> check **Use a Lambda function for fulfillment** -> **Update options**.
4. Click **Save intent**, click **Build**, and click **Test**:
   - First, trigger `CheckBalance` and verify your birth date once.
   - Immediately ask short follow-up queries (`savings?`, `visa?`)—`FollowupCheckBalance` inherits your date of birth seamlessly and returns each account's balance without re-prompting!

![Testing Seamless Context Carryover on Follow-Up Balance Queries](images/Test6.png)

---

## Step 2: Create the Multi-Slot `TransferFunds` Intent

With balance inquiries complete, let's build **`TransferFunds`**, demonstrating how a single custom slot type (`accountType`) can be reused across multiple slots (`sourceAccountType` and `targetAccountType`) within the same intent.

1. Navigate to **Intents -> Add intent -> Add empty intent** and configure:
   - **Intent name:** `TransferFunds`
   - **Description:** `Help user transfer funds between bank accounts`

![Create TransferFunds Empty Intent](images/createNewIntent.png)

2. Scroll to **Sample utterances**, switch to **Plain text**, and add:
   ```text
   Can I make a transfer?
   I want to transfer funds
   I'd like to transfer {transferAmount} from {sourceAccountType} to {targetAccountType}
   Can I transfer {transferAmount} to my {targetAccountType}
   Would you be able to help me with a transfer?
   Need to make a transfer
   ```

![Add Sample Utterances for TransferFunds](images/createNewIntent2.png)

3. Add the **three required slots** under the **Slots** panel:
   - **Slot 1:** Name: `sourceAccountType` | Prompt: `Which account would you like to transfer from?` | Slot type: `accountType`

![Configure sourceAccountType Slot](images/createNewIntentSlotsBox.png)

- **Slot 2:** Name: `targetAccountType` | Prompt: `Which account are you transferring to?` | Slot type: `accountType`

![Configure targetAccountType Slot](images/createNewIntentSlotsBoxSetup.png)

- **Slot 3:** Name: `transferAmount` | Prompt: `How much money would you like to transfer?` | Slot type: `AMAZON.Number`

_(Note: Both `sourceAccountType` and `targetAccountType` share the custom `accountType` slot type while capturing distinct values in the conversation.)_

![All Three Slots Configured for TransferFunds](images/newSlot2.png)

4. **Configure Confirmation & Decline Prompts:**
   - Scroll down to the **Confirmation** panel.
   - In **Confirmation prompt**, enter:
     `Got it. So we are transferring {transferAmount} from {sourceAccountType} to {targetAccountType}. Can I go ahead with the transfer?`
   - In **Decline response**, enter:
     `The transfer has been cancelled.`
5. Click **Save intent**, click **Build**, and click **Test**.
6. Test a full multi-turn transfer by entering `I'd like to transfer money` and answering each slot prompt (`amex`, `visa`, `$200`):

![Testing Multi-Slot TransferFunds Elicitation Flow](images/Test7.png)

7. Next, test inline slot filling and user cancellation (`no from visa to american express`, `30`, then answering `no` at confirmation -> `The transfer has been cancelled.`):

![Testing Inline Slot Extraction and Transfer Cancellation](images/Test8.png)

---

### Exploring Lex's Conversation Flow & Visual Builder

Before wrapping up `FinalProjectBankerBot`, let's inspect two built-in Amazon Lex visualization tools that streamline multi-turn bot design:

1. **Conversation Flow:**
   - Scroll to the top of the intent editor and expand **Conversation flow** to inspect every dialog turn in chronological order, complete with clickable ghost suggestions for adding acknowledgments or slot-capture prompts:

![Amazon Lex Conversation Flow Timeline](images/Screenshot_2.png)

2. **Visual Builder:**
   - Click **Visual builder** in the bottom toolbar to view and edit the entire intent conversation logic as an interactive node graph (including code hooks, slot elicitation, confirmation branches, and fallback routing):

![Amazon Lex Visual Builder Node Graph](images/Screenshot_3.png)

In the future, you can use the **Visual builder** to construct your entire intent from scratch—not just inspect the conversation flow!
