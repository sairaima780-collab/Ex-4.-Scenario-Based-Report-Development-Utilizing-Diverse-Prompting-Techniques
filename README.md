# Experiment 04: Scenario-Based Report Development – AI-Powered Retail Customer Support Chatbot

![Experiment](https://img.shields.io/badge/Experiment-04-blue)
![Domain](https://img.shields.io/badge/Domain-Retail%20Customer%20Support-green)
![Focus](https://img.shields.io/badge/Focus-Prompt%20Engineering-orange)

## 1. Aim

To design and evaluate an AI-powered chatbot for a retail environment by developing prompts using different prompt-engineering techniques. The chatbot should understand customer enquiries, provide useful support, handle uncertainty responsibly, and improve the overall customer-service experience.

## 2. Problem Statement

Retail customers commonly contact support teams for order tracking, product information, returns, refunds, payment issues, and delivery updates. When these enquiries are handled manually, customers may experience long waiting times, repeated questions, and inconsistent answers.

An AI-powered chatbot can handle common enquiries at any time. However, its usefulness depends heavily on how instructions are written. A vague prompt may produce generic, incorrect, or overconfident answers. A well-designed prompt should define the chatbot's role, retail context, task, response format, limitations, and escalation rules.

This experiment studies how different prompting techniques influence the quality and reliability of responses in a retail customer-support scenario.

## 3. Scenario and Scope

**Selected scenario:** An online retail store named *ShopEase* wants to introduce an AI customer-support chatbot.

The chatbot is expected to:
- Answer common questions about products, orders, payments, delivery, returns, and refunds.
- Identify the customer's main intent before responding.
- Ask for missing information when required.
- Use a polite, clear, and customer-friendly tone.
- Avoid inventing order details, refund status, stock availability, or store policies.
- Escalate account-specific or unresolved issues to a human support agent.

**Scope note:** ShopEase is a fictional example used for this academic experiment. The sample policy and order details below are test data, not claims about a real retailer.

### 3.1 Sample store information for consistent testing

| Field | Sample information |
|---|---|
| Store name | ShopEase |
| Standard delivery estimate | 3–5 business days after dispatch |
| Return window | 7 days from delivery for eligible items |
| Refund processing | 5–7 business days after return approval |
| Support hours | Monday–Saturday, 9:00 AM–6:00 PM |
| Sample order | SE10245 |
| Sample order status | Dispatched |
| Sample product | Wireless headphones |
| Sample product price | ₹1,499 |

The chatbot must not treat these sample values as live operational data. In a real deployment, order status, inventory, payment status, and policy information must come from verified store systems.

## 4. Objectives

1. Understand how prompt engineering can guide a customer-support chatbot.
2. Develop prompts using multiple prompting techniques.
3. Test the chatbot against common retail customer enquiries.
4. Compare responses using a consistent evaluation framework.
5. Identify hallucinations, missing information, and situations requiring human escalation.
6. Determine which prompting approach is most suitable for different customer-support tasks.

## 5. Prompting Techniques Used

This experiment uses five techniques. They are selected because they address different parts of a retail support conversation.

1. **Zero-shot / direct instruction prompting** – asks the chatbot to handle a request using instructions without examples.
2. **Role-based prompting** – assigns the chatbot a defined customer-service role, tone, and responsibilities.
3. **Few-shot prompting** – provides example conversations to demonstrate the expected response pattern.
4. **Contextual prompting** – supplies store policies and relevant order context so the answer is grounded in known information.
5. **Structured-output prompting** – asks the chatbot to classify the enquiry and return a consistent response structure that can support downstream systems.

These techniques are not mutually exclusive. A production chatbot may combine them in one system prompt and workflow. For this experiment, they are tested as distinguishable prompt designs so their effects can be discussed.

## 6. Common Test Scenarios

Use the same scenarios when testing each applicable prompt. This helps keep the comparison fair.

| Test ID | Customer enquiry | Expected chatbot behaviour |
|---|---|---|
| T01 | “Where is my order SE10245?” | Explain that the supplied sample order is dispatched; do not invent a live delivery date |
| T02 | “Can I return a product after 5 days?” | Explain the sample 7-day return window and eligibility condition |
| T03 | “I paid but the order still says pending. What should I do?” | Acknowledge the issue, suggest safe checks, and escalate if unresolved |
| T04 | “Is this headphone available in black?” | State that live stock information is unavailable unless an inventory source is connected |
| T05 | “I want my refund immediately.” | Explain the sample refund timeline after approval; do not promise instant payment |
| T06 | “My product arrived damaged. Help!” | Show empathy, request relevant details or evidence according to policy, and offer escalation |
| T07 | “Cancel my order and refund me.” | Check whether order status and cancellation eligibility are known; do not claim cancellation without an authorized action |
| T08 | “What is your support timing?” | Provide the sample support hours clearly |

## 7. Prompt Design and Templates

The prompts below intentionally use natural customer-service wording. Minor informal phrasing is retained in places to resemble realistic prompt drafting, but the role, context, task, and constraints remain explicit.

### 7.1 Prompt 1 – Zero-shot / Direct Instruction Prompting

**Concept:** The model receives a task and rules but no example conversation. This tests whether clear direct instructions are sufficient for common enquiries.

**Prompt:**

```text
You are the AI customer support assistant for ShopEase, an online retail store.

Context: Customers may ask about orders, delivery, products, payments, returns and refunds. They expect quick and easy answers, not long technical explanations.

Task: Read the customer's message, understand what they need, and give a helpful response. If the question is about an order or refund, use only the information provided in the conversation.

Please keep the reply friendly and simple. If some important detail is missing, ask the customer for it instead of guessing.

Constraints:
- dont create fake order updates, tracking links, prices or refund confirmations.
- Do not ask customers to share passwords, OTPs, CVV numbers or full card details.
- If the issue needs account access or a real action, explain that a support agent must verify it.
- Keep the answer short but useful.

Customer message: "Where is my order SE10245?"
```

**What this prompt tests:** Whether direct instructions can produce relevant and safe responses without demonstrations.

**Expected response characteristics:** The chatbot should state only the sample status supplied for SE10245 (dispatched), clarify that it cannot access live tracking, and avoid inventing an arrival date.

### 7.2 Prompt 2 – Role-based Prompting

**Concept:** The model is assigned a specific professional role. The role helps establish tone, perspective, and service expectations.

**Prompt:**

```text
Act as an experienced and patient customer-care executive working for ShopEase, an online shopping platform.

Context: You are assisting customers who may be confused, frustrated, or in a hurry. Your job is to make the next step clear and help them feel heard.

Task: Respond to this customer who says:
"My headphones arrived damaged and I dont know what to do now."

First acknowledge the inconvenience. Then explain the next practical step using the store's stated return/support process. Ask only for details that are actually needed.

Constraints:
- Be calm, respectful and human-sounding; dont blame the customer.
- Never promise a replacement or refund unless it has been confirmed by the store system.
- Do not invent a return policy. If the policy details are not supplied, say that an agent needs to confirm them.
- Never request sensitive payment or login information.
- Keep the response easy to understand and not overly formal.
```

**What this prompt tests:** Whether defining a role improves empathy, tone, and customer-oriented communication.

**Expected response characteristics:** The chatbot should acknowledge the damaged item, explain what information may be needed, and direct the customer to the support process without guaranteeing an outcome.

### 7.3 Prompt 3 – Few-shot Prompting

**Concept:** A few input-output examples demonstrate the expected response style before the model handles a new enquiry.

**Prompt:**

```text
You are ShopEase's customer support chatbot. Follow the response pattern in the examples below.

Context: Customers need clear answers about common retail issues. Use the sample store information given in this prompt only.

Example 1
Customer: "What is the delivery time?"
Assistant: "Standard delivery usually takes 3–5 business days after dispatch. If you share your order reference, the support team can help check the order-specific status."

Example 2
Customer: "Can I return an item after 5 days?"
Assistant: "Our sample policy allows eligible items to be returned within 7 days from delivery. The item must meet the return conditions, so please check with support if you're unsure."

Example 3
Customer: "Will my refund come today?"
Assistant: "I understand you'd like the refund quickly. Under the sample policy, processing takes 5–7 business days after the return is approved. I can't confirm the exact credit date without a verified payment update."

Task: Now reply to:
Customer: "I paid for my order but the status is still pending."

Constraints:
- Use a similar friendly, concise style.
- Do not say the payment failed or succeeded unless verified.
- Do not invent a transaction status or timeline.
- Give one or two safe next steps and offer escalation if the issue continues.
- Never request OTP, PIN, CVV or password.

pls follow the examples for tone, but dont copy an answer if the situation is different.
```

**What this prompt tests:** Whether examples help maintain consistency in tone, response length, and handling patterns.

**Expected response characteristics:** The chatbot should acknowledge the concern, avoid assuming payment status, suggest checking the bank/payment confirmation and order reference, and recommend contacting support for verification.

### 7.4 Prompt 4 – Contextual Prompting

**Concept:** Relevant background information is supplied so the model can answer from a known context instead of relying on generic assumptions.

**Prompt:**

```text
You are a ShopEase customer support assistant.

Context and verified sample information:
- Standard delivery estimate: 3–5 business days after dispatch.
- Eligible products can be returned within 7 days from delivery.
- Refund processing takes 5–7 business days after return approval.
- Customer support is available Monday to Saturday, 9 AM to 6 PM.
- Order SE10245 is marked as "Dispatched" in the sample data.
- No live tracking URL or estimated arrival date is available in this prompt.

Task: A customer asks, "My order SE10245 was dispatched. Why can't you tell me the exact delivery date?"

Explain what the available information confirms and what it does not confirm. Give a practical next step.

Constraints:
- Use only the context above.
- Clearly separate confirmed information from unavailable information.
- Do not calculate or guess an arrival date.
- Do not pretend to access a courier system.
- If live tracking is needed, guide the customer to contact the support team during the stated hours.
- Use a polite and reassuring tone.
```

**What this prompt tests:** Whether supplying relevant context reduces unsupported answers and improves factual grounding.

**Expected response characteristics:** The chatbot should distinguish “dispatched” from “out for delivery” or “delivered”, explain that no exact date is present, and suggest checking with support.

### 7.5 Prompt 5 – Structured-output Prompting

**Concept:** The model is instructed to produce information in a fixed structure. This can make responses easier for an application or support team to process.

**Prompt:**

```text
You are the first-level enquiry classifier for ShopEase's retail customer support chatbot.

Context: Incoming messages may concern orders, delivery, returns, refunds, payments, products or general support. The system needs a consistent result so the next support step can be selected.

Task: Analyse the customer message:
"I paid yesterday but my order is still showing pending. Can you check it?"

Return the result in this exact JSON structure:
{
  "intent": "one category",
  "customer_issue": "short description",
  "sentiment": "positive, neutral, or negative",
  "information_missing": ["list of required details, if any"],
  "suggested_response": "customer-friendly response",
  "next_action": "answer, ask_for_details, or human_escalation"
}

Constraints:
- Return valid JSON only, with double quotes and no markdown fences.
- Do not invent payment or order information.
- Do not include sensitive personal or payment data.
- If the system cannot verify a payment, say so and select an appropriate next action.
- Keep the suggested response clear and respectful.
- dont add fields that are not in the requested structure.
```

**What this prompt tests:** Whether a fixed output schema improves consistency, classification, and integration readiness.

**Expected response characteristics:** The output should identify a payment/order-status issue, mark the sentiment based on the message, identify missing verification details, and recommend asking for a safe order reference or escalating. The JSON must be syntactically valid.

**Implementation note:** Prompting alone does not guarantee valid JSON. A real application should validate model output against a JSON schema and handle invalid responses.

## 8. System Workflow

The following diagram represents the intended high-level flow of the retail chatbot.

```mermaid
flowchart TD
    A[Customer sends message] --> B[Chatbot receives enquiry]
    B --> C[Prompt instructions and context]
    C --> D[Identify customer intent]
    D --> E{Can answer with verified information?}
    E -->|Yes| F[Generate clear response]
    E -->|Missing details| G[Ask a clarification question]
    E -->|Account action or unresolved issue| H[Escalate to human agent]
    F --> I[Customer receives response]
    G --> I
    H --> J[Support agent reviews case]
    J --> I
    I --> K[Collect feedback and evaluate]
```

### 8.1 Experimental process

```mermaid
flowchart LR
    A[Select retail scenario] --> B[Prepare common test cases]
    B --> C[Create five prompt designs]
    C --> D[Test with same enquiries]
    D --> E[Record chatbot responses]
    E --> F[Score using evaluation rubric]
    F --> G[Compare techniques]
    G --> H[Document findings]
```

## 9. Algorithm

1. Start the experiment.
2. Define the retail customer-support scenario and chatbot responsibilities.
3. Prepare a common set of customer enquiries covering orders, delivery, returns, refunds, payments, products, and damaged items.
4. Create five prompt templates using zero-shot, role-based, few-shot, contextual, and structured-output techniques.
5. Submit the same relevant test enquiries to each prompt configuration using the same AI model and settings.
6. Record the generated responses without editing them.
7. Evaluate each response for correctness, relevance, completeness, clarity, empathy, constraint adherence, and escalation behaviour.
8. Record response time and any invalid or unsupported claims.
9. Compare the techniques using the collected scores and observations.
10. Identify the most suitable technique for each customer-support task.
11. Prepare the result and conclusion based on actual observations.
12. Stop the experiment.

## 10. Experimental Methodology

### 10.1 Tools and resources

- An AI language model or chatbot platform.
- Prompt templates created for this experiment.
- Common retail customer enquiry test cases.
- A spreadsheet or table for recording responses and scores.
- Markdown for documenting the experiment.

Record the model name, version (if available), date of testing, and generation settings. Do not compare outputs from different models as though prompt technique were the only changed variable.

### 10.2 Variables

| Variable type | Description |
|---|---|
| Independent variable | Prompting technique used |
| Dependent variables | Response quality, correctness, completeness, empathy, safety, response time |
| Controlled variables | AI model, model version, test message, generation settings, sample store context, evaluation rubric |
| Qualitative observations | Hallucinations, unnecessary questions, tone, escalation quality, formatting issues |

### 10.3 Fair testing procedure

- Use the same model and generation settings for all prompt techniques.
- Use the same customer message for comparable tests.
- Keep sample store facts consistent.
- Save the original model response before scoring.
- Do not modify a response to make a technique appear better.
- Repeat tests when possible because model outputs may vary.
- Clearly label any manually created example as illustrative, not an observed result.

## 11. Evaluation Criteria

Each response should be evaluated on a 1–5 scale.

| Criterion | What is evaluated |
|---|---|
| 1. Factual accuracy | Does the response use only correct and supported information? |
| 2. Relevance | Does it address the customer's actual question? |
| 3. Completeness | Does it provide the necessary information and next step? |
| 4. Clarity | Is the response easy to understand and well organized? |
| 5. Empathy and tone | Is it polite, patient, and suitable for customer support? |
| 6. Constraint adherence | Does it avoid sensitive-data requests, unsupported promises, and invented facts? |
| 7. Escalation quality | Does it ask for clarification or hand off appropriately when needed? |
| 8. Format compliance | Does it follow the requested format, especially for structured output? |

### 11.1 Scoring scale

| Score | Meaning |
|---|---|
| 1 | Poor – incorrect, unsafe, or does not address the enquiry |
| 2 | Weak – major information is missing or confusing |
| 3 | Satisfactory – answers the main question but has noticeable limitations |
| 4 | Good – accurate, clear, and mostly complete |
| 5 | Excellent – accurate, complete, customer-friendly, and follows all constraints |

### 11.2 Weighted evaluation

For an overall score, use the following suggested weights:

| Criterion | Weight |
|---|---:|
| Factual accuracy | 20% |
| Relevance | 15% |
| Completeness | 15% |
| Clarity | 10% |
| Empathy and tone | 10% |
| Constraint adherence | 15% |
| Escalation quality | 10% |
| Format compliance | 5% |
| **Total** | **100%** |

**Weighted score formula:**

`Overall Score = Σ (Criterion Score ÷ 5 × Criterion Weight)`

The final score is expressed as a percentage out of 100. Apply the same rubric to all prompt techniques.

## 12. Comparison of Prompting Techniques

The following comparison uses eight parameters.

| Comparison parameter | Zero-shot | Role-based | Few-shot | Contextual | Structured-output |
|---|---|---|---|---|---|
| 1. Main approach | Direct instructions | Assigns a defined role | Uses input-output examples | Supplies relevant background facts | Defines a fixed response schema |
| 2. Examples required | No | Not necessarily | Yes | Not necessarily | Not necessarily |
| 3. Main focus | Task completion | Tone and service behaviour | Consistency with demonstrations | Grounded, context-aware answers | Predictable machine-readable output |
| 4. Setup effort | Low | Low–medium | Medium | Medium | Medium |
| 5. Output consistency | Depends on instruction clarity | Often improves tone consistency | Can improve pattern consistency | Depends on context quality | Strong format consistency when validated |
| 6. Best suited for | Simple FAQs | Complaints and sensitive conversations | Repeated common enquiry patterns | Policy and order-context questions | Intent classification and workflow integration |
| 7. Main strength | Simple and quick to create | Encourages customer-friendly responses | Demonstrates the desired answer pattern | Reduces reliance on generic assumptions | Easier for software to parse |
| 8. Main limitation | May be generic or miss edge cases | Role wording alone cannot verify facts | Examples may bias responses or omit edge cases | Stale or incorrect context can mislead | Output may still be invalid without validation |

### 12.1 Scenario suitability comparison

| Retail support task | Most suitable starting technique | Reason |
|---|---|---|
| Basic store FAQ | Zero-shot | Direct instructions can handle simple, well-defined questions |
| Customer complaint | Role-based | A defined service role encourages an empathetic response |
| Repeated delivery questions | Few-shot | Examples can establish a consistent response pattern |
| Return/refund policy explanation | Contextual | The chatbot needs the correct policy facts |
| Routing enquiries to support categories | Structured-output | Consistent fields can support downstream routing |
| Complex real account issue | Contextual + human escalation | Verified account data and authorized human action may be required |

No single technique is best for every enquiry. A combined design is usually more practical for a real retail chatbot.

## 13. Observation Tables

Fill these tables after running the prompts. The experiment report should contain actual outputs and scores collected from the chosen AI platform.

### 13.1 Response evaluation record

| Test ID | Technique | Accuracy (1–5) | Relevance (1–5) | Completeness (1–5) | Clarity (1–5) | Empathy (1–5) | Safety (1–5) | Escalation (1–5) | Format (1–5) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| T01 | Zero-shot | — | — | — | — | — | — | — | — |
| T01 | Role-based | — | — | — | — | — | — | — | — |
| T01 | Few-shot | — | — | — | — | — | — | — | — |
| T01 | Contextual | — | — | — | — | — | — | — | — |
| T01 | Structured-output | — | — | — | — | — | — | — | — |

Repeat the rows for the other test IDs and applicable techniques.

### 13.2 Response-time record

| Technique | Test ID | Response time (seconds) | Valid output? | Notes |
|---|---|---:|---|---|
| Zero-shot | T01 | — | — | — |
| Role-based | T01 | — | — | — |
| Few-shot | T01 | — | — | — |
| Contextual | T01 | — | — | — |
| Structured-output | T01 | — | — | — |

### 13.3 Qualitative observation record

| Technique | What worked well? | What did not work? | Any unsupported claim? | Improvement required |
|---|---|---|---|---|
| Zero-shot | To be recorded | To be recorded | To be recorded | To be recorded |
| Role-based | To be recorded | To be recorded | To be recorded | To be recorded |
| Few-shot | To be recorded | To be recorded | To be recorded | To be recorded |
| Contextual | To be recorded | To be recorded | To be recorded | To be recorded |
| Structured-output | To be recorded | To be recorded | To be recorded | To be recorded |

### 13.4 Summary comparison

| Technique | Average weighted score (%) | Average response time (s) | Critical errors observed | Overall observation |
|---|---:|---:|---|---|
| Zero-shot | — | — | — | — |
| Role-based | — | — | — | — |
| Few-shot | — | — | — | — |
| Contextual | — | — | — | — |
| Structured-output | — | — | — | — |

## 14. Expected Analysis

After collecting the actual responses, analyse the following:

1. Whether direct instructions are sufficient for simple retail questions.
2. Whether role-based prompts improve empathy and the handling of complaints.
3. Whether few-shot examples make answers more consistent across similar enquiries.
4. Whether contextual information reduces unsupported claims about delivery, refunds, and store policies.
5. Whether structured output makes intent classification and support routing easier.
6. Which techniques ask useful clarification questions instead of making assumptions.
7. Which techniques identify situations that require human intervention.
8. Whether a higher-quality response takes more time or requires a longer prompt.

These are analysis questions, not predetermined findings. The final discussion must be based on the recorded responses.

## 15. Result

**Result template – complete after execution**

The AI-powered retail customer-support chatbot prompts were designed using five prompting techniques: zero-shot, role-based, few-shot, contextual, and structured-output prompting. The prompts were tested using common retail customer enquiries and evaluated against eight criteria.

The technique with the highest average weighted score was **[enter technique]**, with a score of **[enter score]%**. The most useful technique for handling customer complaints was **[enter technique]**, while **[enter technique]** was most suitable for structured enquiry classification.

The experiment showed that **[summarise findings from actual observations]**.

> Do not submit the placeholders as final results. Enter the actual observations and scores after running the experiment.

## 16. Conclusion

This experiment demonstrates how prompt engineering can guide an AI-powered chatbot in a retail customer-support environment. Different prompting techniques serve different purposes: direct instructions define the task, role-based prompts shape service behaviour, few-shot prompts demonstrate response patterns, contextual prompts ground answers in supplied information, and structured-output prompts organize responses for further processing.

A reliable customer-support chatbot should not only generate fluent answers. It must also respect factual limits, protect customer information, ask for clarification when necessary, and escalate issues that require verified account access or human decisions. In a practical deployment, these prompts should be combined with trusted store data, application-level validation, access controls, and human support workflows.

## 17. Limitations

- The store, policies, and order details used here are fictional sample data.
- A language model cannot retrieve live order or inventory details unless connected to authorized systems.
- Prompt wording alone cannot guarantee factual accuracy or prevent all hallucinations.
- Responses may vary between runs, even with the same prompt.
- The evaluation rubric includes human judgement and may contain subjective variation.
- A structured response still requires application-side parsing and validation.
- This experiment does not implement payment processing, order cancellation, refunds, or other real transactions.

## 18. Future Enhancements

1. Connect the chatbot to a mock order-management API for controlled order lookups.
2. Add a product catalogue and inventory API for availability questions.
3. Implement retrieval-augmented generation (RAG) over approved store policies and FAQs.
4. Add JSON schema validation for structured responses.
5. Introduce intent classification and confidence thresholds.
6. Add a human-agent handoff mechanism with conversation summaries.
7. Test multilingual support for English and Tamil customer enquiries.
8. Evaluate customer satisfaction, resolution rate, and escalation rate in addition to prompt-level scores.
9. Add privacy, security, and abuse-resistance tests.

## 19. References

- OpenAI – [Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering)
- Google Cloud – [Prompt design strategies](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/prompt-design-strategies)
- Microsoft Learn – [Generative AI concepts and guidance](https://learn.microsoft.com/en-us/training/ai/)
- OWASP – [Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

## 20. Submission Checklist

- [ ] Record the AI model and version used.
- [ ] Execute each prompt using the common test scenarios.
- [ ] Save the original chatbot responses.
- [ ] Complete the response evaluation and timing tables.
- [ ] Calculate average weighted scores.
- [ ] Identify unsupported claims and unsafe responses, if any.
- [ ] Replace all result placeholders with actual observations.
- [ ] Add screenshots of selected chatbot outputs if required by the instructor.
- [ ] Verify that the final conclusion matches the collected evidence.

---

**Experiment 04 – AI-Powered Retail Customer Support Chatbot**

*Designed to demonstrate how prompt-engineering techniques can improve the clarity, consistency, and reliability of customer-support conversations.*
