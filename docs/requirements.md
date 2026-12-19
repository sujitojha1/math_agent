# Math Agent: Requirements Specification

| | |
|---|---|
| Version | 0.1 (draft) |
| Date | 2026-12-19 |
| Requirement syntax | EARS (Easy Approach to Requirements Syntax, Mavin et al.) |
| Document structure | Informed by ISO/IEC/IEEE 29148:2018; no conformance is claimed |

## 1. Introduction

### 1.1 Purpose

Math Agent is a desktop chat app that answers multi-step maths questions. An LLM plans the work, and Python tools do the arithmetic, so results are computed rather than guessed. The app shows every step.

It is the submission for EAG V3 Assignment 3, "Make a simple Agentic AI Chrome Plugin (or App)".

### 1.2 Scope

**In scope**

- A desktop chat window built with Rune
- A local Python backend that runs the agent loop and the tools
- Multi-step numeric calculation through at least three custom tools
- A visible reasoning chain and an exportable run log

**Out of scope for version 1**

- Chrome extension
- Stock, news, OTT, Telegram, email and monitoring features
- Symbolic algebra, plotting, and file or image input
- User accounts, cloud hosting, and chat history kept after the app closes

### 1.3 Definitions

| Term | Meaning |
|---|---|
| App | The Rune desktop front end |
| Backend | The local Python process that runs the agent loop and tools |
| System | The App and the Backend together |
| Session | The conversation from opening the App, or starting a new chat, until the next new chat or exit |
| Run | All the work done for one user question, ending in an answer, an error or a cancellation |
| Iteration | One LLM call plus any tool calls it requests |
| History | The ordered record of a Session: questions, LLM responses, tool calls and tool results |
| Reasoning chain | The on-screen steps of a Run, in order |

### 1.4 References

1. A. Mavin et al., "Easy Approach to Requirements Syntax (EARS)", IEEE RE'09, 2009.
2. ISO/IEC/IEEE 29148:2018, *Requirements engineering*.
3. EAG V3 Session 3, Assignment 3 brief.
4. [Rune](https://github.com/anomalyco/rune), native Rust UI framework.
5. [Gemini API: thought signatures](https://ai.google.dev/gemini-api/docs/thought-signatures).

### 1.5 Requirement conventions

| EARS pattern | Form |
|---|---|
| Ubiquitous | The `<system>` shall `<response>` |
| Event-driven | **When** `<trigger>`, the `<system>` shall `<response>` |
| State-driven | **While** `<state>`, the `<system>` shall `<response>` |
| Unwanted behaviour | **If** `<condition>`, **then** the `<system>` shall `<response>` |
| Optional feature | **Where** `<feature is included>`, the `<system>` shall `<response>` |

**Priority:** M = must have for submission, S = should have.
**Verification:** T = test, D = demonstration, I = inspection.

## 2. Overall description

### 2.1 Context

```
User <-> App (Rune, Rust) <-> Backend (Python) <-> Gemini API
                                   |
                                   +-> custom maths tools
```

### 2.2 Agent loop

```
Query 1 -> LLM response -> tool call -> tool result
        -> Query 2 (all History) -> LLM response -> tool call -> tool result
        -> Query 3 (all History) -> LLM response -> final answer
```

### 2.3 Stakeholders

| Stakeholder | Need |
|---|---|
| User | Correct answers, with working that can be checked |
| Student (developer) | Simple code that is easy to explain and demonstrate |
| Assignment evaluator | Clear evidence of the loop, the tools and the logs |

### 2.4 Constraints

| ID | Constraint |
|---|---|
| CON-1 | The App is built with Rune, pinned to a fixed revision because Rune is pre-release. |
| CON-2 | The Backend is written in Python 3.11 or later. |
| CON-3 | The LLM is a Gemini 3.5 model, as stated in the repository README. |
| CON-4 | The agent loop is written in this repository, not supplied by an agent framework. |
| CON-5 | macOS is the only platform that must work for version 1. |

### 2.5 Assumptions and dependencies

| ID | Assumption |
|---|---|
| ASM-1 | "Rune" means `anomalyco/rune`. |
| ASM-2 | The user has internet access and their own Gemini API key. |
| ASM-3 | The assignment accepts a desktop app, since the brief says "Chrome Plugin (or App)" and calls the plugin "a suggestion". |

## 3. Functional requirements

### 3.1 Chat

| ID | Requirement | Pri | Ver |
|---|---|---|---|
| FR-CHAT-1 | When the user submits a non-empty question, the App shall display the question in the conversation and send it to the Backend. | M | D |
| FR-CHAT-2 | If the user submits an empty or whitespace-only question, then the App shall not start a Run. | M | T |
| FR-CHAT-3 | While a Run is in progress, the App shall display a progress indicator. | M | D |
| FR-CHAT-4 | While a Run is in progress, the App shall prevent submission of another question. | M | D |
| FR-CHAT-5 | When the user cancels a Run, the Backend shall make no further LLM or tool calls for that Run. | S | T |
| FR-CHAT-6 | When the user starts a new chat, the System shall clear the History. | S | T |

### 3.2 Agent loop

| ID | Requirement | Pri | Ver |
|---|---|---|---|
| FR-LOOP-1 | When the Backend receives a question, the Backend shall call the LLM with the question, the History and the tool schemas. | M | T |
| FR-LOOP-2 | When an LLM response requests one or more tool calls, the Backend shall execute each requested call. | M | T |
| FR-LOOP-3 | When all tool calls in an LLM response have finished, the Backend shall call the LLM again with the updated History. | M | T |
| FR-LOOP-4 | The Backend shall include every earlier question, LLM response, tool call and tool result of the Session in each LLM call. | M | T |
| FR-LOOP-5 | The Backend shall keep each LLM response in the History unmodified, including any thought signatures. | M | T |
| FR-LOOP-6 | When an LLM response contains an answer and no tool call, the Backend shall end the Run and return that answer. | M | T |
| FR-LOOP-7 | If a Run reaches 10 Iterations without an answer, then the Backend shall end the Run with an "iteration limit reached" error. | M | T |
| FR-LOOP-8 | The Backend shall instruct the LLM to obtain every computed number from a tool. | M | I |

FR-LOOP-5 matters because Gemini 3 models reject a function-calling request when a required thought signature is missing.

### 3.3 Reasoning chain

| ID | Requirement | Pri | Ver |
|---|---|---|---|
| FR-CHAIN-1 | When the LLM requests a tool call, the App shall display the tool name and arguments. | M | D |
| FR-CHAIN-2 | When a tool call finishes, the App shall display its result or error. | M | D |
| FR-CHAIN-3 | Where an LLM response includes explanatory text or a thought summary, the App shall display that text as a step. | S | D |
| FR-CHAIN-4 | The App shall display the steps in the order they occurred, each labelled with its Iteration number. | M | D |
| FR-CHAIN-5 | While a Run is in progress, the App shall display each step as it occurs, without waiting for the final answer. | M | D |
| FR-CHAIN-6 | When a Run ends with an answer, the App shall display the answer so that it is visually distinct from the steps. | M | D |

### 3.4 Tools: general

| ID | Requirement | Pri | Ver |
|---|---|---|---|
| FR-TOOL-1 | The Backend shall provide the four custom tools defined in section 3.5. | M | I |
| FR-TOOL-2 | The Backend shall give the LLM a schema for each tool that contains a unique name, a purpose, and the type and description of every parameter. | M | I |
| FR-TOOL-3 | When the LLM requests a tool call, the Backend shall validate the arguments against the tool's schema before execution. | M | T |
| FR-TOOL-4 | If a tool call has invalid arguments, then the Backend shall return an error that names the parameter, the problem and the accepted values. | M | T |
| FR-TOOL-5 | If the LLM requests an unknown tool, then the Backend shall return an error that lists the available tool names. | M | T |
| FR-TOOL-6 | If a tool call fails, then the Backend shall add the error to the History and continue the Run. | M | T |
| FR-TOOL-7 | If a tool call runs for more than 5 seconds, then the Backend shall stop it and return a timeout error. | S | T |

Example of a helpful error for FR-TOOL-4:

```json
{
  "error": "Parameter 'count' must be an integer from 1 to 1000, but got -6. Call generate_sequence again with a positive count."
}
```

### 3.5 Tools: specific

| ID | Requirement | Pri | Ver |
|---|---|---|---|
| FR-GEN-1 | When `generate_sequence` is called with a kind and a count, the Backend shall return the first *count* terms of that sequence. | M | T |
| FR-GEN-2 | The `generate_sequence` tool shall support the kinds `fibonacci`, `prime`, `natural` and `square`. | M | T |
| FR-GEN-3 | The `generate_sequence` tool shall start the Fibonacci sequence at 0, giving 0, 1, 1, 2, 3, 5. | M | T |
| FR-MAP-1 | When `apply_function` is called with a function name and a list of numbers, the Backend shall return the function's result for each number, in the same order. | M | T |
| FR-MAP-2 | The `apply_function` tool shall support the functions `exp`, `ln`, `log10`, `sqrt`, `square`, `factorial`, `sin` and `cos`. | M | T |
| FR-MAP-3 | If an input is outside the domain of the function, then the `apply_function` tool shall return an error that identifies the input and the valid domain. | M | T |
| FR-AGG-1 | When `aggregate_numbers` is called with an operation and a non-empty list of numbers, the Backend shall return the result of that operation. | M | T |
| FR-AGG-2 | The `aggregate_numbers` tool shall support the operations `sum`, `product`, `mean`, `min` and `max`. | M | T |
| FR-EVAL-1 | When `evaluate_expression` is called with an arithmetic expression, the Backend shall return its numeric value. | M | T |
| FR-EVAL-2 | The `evaluate_expression` tool shall support numbers, parentheses and the operators `+`, `-`, `*`, `/`, `%` and `**`. | M | T |
| FR-EVAL-3 | If an expression contains any other syntax, then the `evaluate_expression` tool shall reject it and name the unsupported element. | M | T |

### 3.6 Run log

| ID | Requirement | Pri | Ver |
|---|---|---|---|
| FR-LOG-1 | The Backend shall record each question, LLM response, tool call, tool result, error and final answer of a Run, in order and with a timestamp. | M | T |
| FR-LOG-2 | When a Run ends, the Backend shall save its log as a readable Markdown file in the `logs/` folder. | M | T |
| FR-LOG-3 | The Backend shall list in each log the names of the tools used in the Run. | S | T |

### 3.7 Service failures

| ID | Requirement | Pri | Ver |
|---|---|---|---|
| FR-ERR-1 | If the Gemini API key is missing or rejected, then the App shall display a message that explains how to set the key. | M | T |
| FR-ERR-2 | If an LLM call fails with a rate-limit, timeout or server error, then the Backend shall retry it up to 2 times with increasing delays. | S | T |
| FR-ERR-3 | If an LLM call still fails after its retries, then the Backend shall end the Run with an error that states the cause. | M | T |
| FR-ERR-4 | If the App cannot reach the Backend, then the App shall display a message that explains how to start the Backend. | M | D |
| FR-ERR-5 | If a Run ends with an error, then the App shall keep the steps already shown and allow a new question. | M | D |

## 4. External interface requirements

| ID | Requirement | Pri | Ver |
|---|---|---|---|
| IF-1 | The App shall communicate with the Backend over HTTP on the loopback address `127.0.0.1`. | M | I |
| IF-2 | When a step of a Run occurs, the Backend shall send the App an event that contains the Run ID, Iteration number, step type and content. | M | T |
| IF-3 | The Backend shall use the Gemini API's native function calling to exchange tool calls and results with the LLM. | M | I |
| IF-4 | The Backend shall read the Gemini API key from the `GEMINI_API_KEY` environment variable or a local `.env` file. | M | T |
| IF-5 | The Backend shall read the Gemini model name from configuration. | S | T |

## 5. Quality requirements

| ID | Requirement | Pri | Ver |
|---|---|---|---|
| QR-ACC-1 | The tools shall return real-number results with a relative error of at most 1e-9 against reference values. | M | T |
| QR-ACC-2 | The `generate_sequence` tool shall return exact integers. | M | T |
| QR-PERF-1 | When the Backend emits a step event, the App shall display the step within 500 ms. | S | T |
| QR-PERF-2 | While a Run is in progress, the App shall respond to scrolling and cancel input within 200 ms. | S | D |
| QR-SEC-1 | The Backend shall evaluate expressions without passing LLM-supplied text to Python `eval` or `exec`. | M | I |
| QR-SEC-2 | The System shall exclude the Gemini API key from the App, logs, error messages and the Git repository. | M | I |
| QR-SEC-3 | The Backend shall accept connections only from the local machine. | M | T |
| QR-MNT-1 | The Backend shall keep each tool in a separate function that can be tested without the LLM or the App. | M | I |

## 6. Submission deliverables

These are project obligations, not system behaviour, so they are not written in EARS.

| ID | Deliverable |
|---|---|
| DEL-1 | GitHub repository containing the source code |
| DEL-2 | LLM logs in the repository, covering the conversation, tool calls and results |
| DEL-3 | Short README with setup steps and the tools the agent used for each example |
| DEL-4 | YouTube video showing the agent working in the app |

## 7. Acceptance scenarios

| ID | Question or action | Tools expected | Expected outcome |
|---|---|---|---|
| AC-1 | "Calculate the sum of the exponential values of the first 6 Fibonacci numbers." | `generate_sequence`, `apply_function`, `aggregate_numbers` | About 182.3243, from 0, 1, 1, 2, 3, 5 |
| AC-2 | "What is the average of the square roots of the first 10 primes?" | `generate_sequence`, `apply_function`, `aggregate_numbers` | About 3.3613 |
| AC-3 | "Divide 20 factorial by 2 to the power 30." | `apply_function`, `evaluate_expression` | About 2,265,816,562.0422 |
| AC-4 | After AC-1: "Now divide that by 2." | `evaluate_expression` | About 91.1622, using the earlier result from the History |
| AC-5 | "What is the natural log of -5?" | `apply_function` | The chain shows a domain error, and the agent explains that there is no real result |
| AC-6 | Ask any question with the Backend stopped | None | The App explains how to start the Backend |

For AC-1 to AC-4, the Reasoning chain must also show each tool call and result, and the log must match it. The LLM chooses its own tools, so a different tool path is acceptable if every computed number comes from a tool. AC-1 must use at least three LLM calls.

Starting Fibonacci at 1 instead (1, 1, 2, 3, 5, 8) would make the AC-1 answer about 3162.2823. FR-GEN-3 fixes the convention.

## 8. Traceability to the assignment

| Assignment requirement | Covered by |
|---|---|
| Handle something an LLM cannot do reliably alone | FR-LOOP-8, section 3.5, QR-ACC-1, AC-1 to AC-3 |
| Call the LLM multiple times in a loop | FR-LOOP-1 to FR-LOOP-3, FR-LOOP-6, AC-1 |
| Each query carries all past interaction | FR-LOOP-4, FR-LOOP-5, AC-4 |
| Show the reasoning chain, with each tool call and result | Section 3.3 |
| At least 3 custom tool functions | FR-TOOL-1, section 3.5 |
| Clear tool name and described schema | FR-TOOL-2 |
| Helpful error messages | FR-TOOL-4, FR-TOOL-5, FR-MAP-3, FR-EVAL-3, AC-5 |
| Keep things very simple | Section 1.2, CON-4, QR-MNT-1 |
| LLM logs in the repository | Section 3.6, DEL-2 |
| README stating the tools used for each example | FR-LOG-3, DEL-3 |
| YouTube video and GitHub links | DEL-1, DEL-4 |

## 9. Open questions

| ID | Question | Current assumption |
|---|---|---|
| OQ-1 | Which Gemini 3.5 model should be the default? | `gemini-3.5-flash`, changeable through IF-5 |
| OQ-2 | Should the App start the Backend automatically? | No; the user starts it separately in version 1 |
