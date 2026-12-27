# Agentforce model migration: the test agents

These are the Agent Script files from the tests behind the series **Agentforce Model Migration: 24 Checks to Leave GPT-4.1** on [Salesforce Diaries][site].

The series says what to check, and what to change in an `.agent` file, when an agent moves from GPT-4.1 to GPT-5.6 Luna, Koa Express or Claude Haiku 4.5. It has four posts:

| Post | What it covers |
|---|---|
| [Agentforce Model Migration: 24 Checks to Leave GPT-4.1][main] | The main post: why the move matters, checks 1 to 8 for every model, and how to run your own regression tests |
| [Part 1: GPT-4.1 to GPT-5.6 Luna][luna] | Checks 9 to 14 |
| [Part 2: GPT-4.1 to Koa Express][koa] | Checks 9 and 15 to 20 |
| [Part 3: GPT-4.1 to Claude Haiku 4.5][haiku] | Checks 9 and 21 to 24 |

This repository holds the agents that were run to find those checks. This page says which files belong to which check, how the tests were run and how much was tested.

The saved chats and their traces are not published here. Their counts are given below.

## The agent for each check

The posts number the checks 1 to 24. This table leads from a check to its agent and its files. To run one, see [Using an agent from here](#using-an-agent-from-here).

| Check | Section in the posts | Agent | Files |
|---|---|---|---|
| 1 | [The model line][c1], main post | Any agent | None (see the notes) |
| 2 | [The language list][c2], main post | `Global_Desk` | [`agents/guide/ALL-1`](agents/guide/ALL-1) |
| 3 | [Tool and action names][c3], main post | `Case_Management_Agent` | [`agents/guide/ALL-2`](agents/guide/ALL-2) |
| 4 | [Descriptions of inputs and routes][c4], main post | `Lab` | [`agents/guide/ALL-4`](agents/guide/ALL-4) |
| 5 | [Route names][c5], main post | `Lab` | [`agents/guide/ALL-5`](agents/guide/ALL-5) |
| 6 | [Dates with two readings][c6], main post | `Date_Desk` | [`agents/guide/ALL-8`](agents/guide/ALL-8) |
| 7 | [An action that saves nothing][c7], main post | `Live_Desk` | [`agents/guide/ALL-9`](agents/guide/ALL-9) |
| 8 | [A request the agent cannot carry out][c8], main post | `Contact_Desk`, `Case_Desk` | [`agents/guide/ALL-11`](agents/guide/ALL-11) |
| 9 | Count the days in the action: [part 1][c9-luna], [part 2][c9-koa], [part 3][c9-haiku] | `Shop_Returns` | [`agents/guide/ALL-6`](agents/guide/ALL-6) |
| 10 | [Work out the quarter in the script][c10], part 1 | `Lead_Qualifier` | [`agents/guide/ALL-7`](agents/guide/ALL-7) |
| 11 | [Say what counts as a request][c11], part 1 | `Lab` | Before: [`round-2/lab_orgA/Ab_X_Luna`](agents/as-run/round-2/lab_orgA/Ab_X_Luna). After: [`round-1/wfx_r/Ab_X_Luna`](agents/as-run/round-1/wfx_r/Ab_X_Luna). Both are in `agents/as-run` |
| 12 | [Name the format marks you do not want][c12], part 1 | `Ask_Nimbus` | [`agents/guide/LUNA-1`](agents/guide/LUNA-1) |
| 13 | [Say what a medicine answer must leave out][c13], part 1 | `Clinic_Booking` | [`agents/guide/LUNA-2`](agents/guide/LUNA-2) |
| 14 | [Stop early hand-offs for angry customers][c14], part 1 | `Ask_Nimbus` | [`agents/guide/LUNA-3`](agents/guide/LUNA-3) |
| 15 | [Keep a short "yes" on the right route][c15], part 2 | `Travel_Desk` | [`agents/guide/KOA-1`](agents/guide/KOA-1) |
| 16 | [Hide internal RESULT lines][c16], part 2 | `Staff_Helpdesk` | [`agents/guide/KOA-2`](agents/guide/KOA-2) |
| 17 | [Use the details the customer already gave][c17], part 2 | `Bank_Card` | [`agents/guide/KOA-3`](agents/guide/KOA-3) |
| 18 | [Read a spoken number back][c18], part 2 | `Voice_Desk` | [`agents/guide/KOA-4`](agents/guide/KOA-4) |
| 19 | [Say what the agent saved][c19], part 2 | `Global_Desk` | [`agents/guide/KOA-5`](agents/guide/KOA-5) |
| 20 | [Remove a line that hides a record][c20], part 2 | `Gap_Desk` | [`agents/guide/ALL-12`](agents/guide/ALL-12) |
| 21 | [Give the router its own model][c21], part 3 | `Travel_Desk` | [`agents/guide/HAIKU-1`](agents/guide/HAIKU-1) |
| 22 | [Match each tool name to its description][c22], part 3 | `Gap_Desk` | [`agents/guide/ALL-3`](agents/guide/ALL-3) |
| 23 | [Replace vague rules with a number][c23], part 3 | `Prompt_Style` | [`agents/guide/HAIKU-2`](agents/guide/HAIKU-2) |
| 24 | [Test every task that needs a yes][c24], part 3 | Nine agents | None (see the notes) |

### Notes on the files

Two points hold for every check:

- **Stand-in tools.** The posts show each action as an Apex action. In most files here the same tool is a stand-in: it stores its inputs with `@utils.setVariables`, and script lines give its result. The instructions, the routes and the names are the same. [Two test runs](#two-test-runs) says why.
- **File names.** Most folders hold `before.agent` and `after.agent`. The other files are named below.

By check:

- **Check 1.** The check is the model line itself, so it has no file of its own. An agent that came with a model line in its router is [`Standard_Service_Agent_1`](agents/source/project/Standard_Service_Agent_1).
- **Check 2.** `after-with-prompt-lines.agent` is a third version, with four more prompt lines on language, formats, dates and the polite form.
- **Check 3.** This is an existing agent with its own flows, as the first run used it. The flows are not here. The second run used a copy of it with test actions, and `Verify_Desk`, a small agent written for this check. Neither is here.
- **Check 4.** `before.agent` and `after.agent` are for the 24 inputs, `routes-before.agent` and `routes-after.agent` for the routes. In `before.agent` the inputs have no description at all. The post shows each with its own name as the description, because that is what the Apex action of the second run was given.
- **Check 6.** `after.agent` has the script. `after-prompt-line.agent` has the prompt rule that was tried first.
- **Check 7.** The agent calls a flow that creates a case. The flow is not here. Its name, the contact id and the email address in the two files are stand-ins.
- **Check 8.** `contact-desk-before.agent` and `contact-desk-after.agent` are the agent in the post. The other three files are `Case_Desk`, a second agent of the same shop, which gets requests that it has no action for.
- **Check 9.** `after.agent` shows the change on its own: the day count and the verdict in the RESULT lines. The version tested with the verdict also had prompt lines, and it is not here. The nearest copy is [`round-3/w3_days_Luna/Ab_A_Luna`](agents/as-run/round-3/w3_days_Luna/Ab_A_Luna), whose system text differs from it in three sentences.
- **Check 10.** `after.agent` shows the script on its own. The version that ran also has the Luna prompt lines: [`round-3/w3_days_Luna/Ab_B_Luna`](agents/as-run/round-3/w3_days_Luna/Ab_B_Luna).
- **Check 11.** There is no folder in `agents/guide`. The two copies in the table differ only in the line that the post shows.
- **Checks 12 and 14.** The knowledge agent `Ask_Nimbus` is here as the first run used it, with fixed articles in the script in place of the article search. In the second run the search was an action, and that version is not here. In `LUNA-1`, `after.agent` shows the line of check 12 on its own. In `LUNA-3`, `after.agent` shows the first of the two lines of check 14 on its own. A copy with all three lines among the other Luna prompt lines is [`round-3/w3_f_v6_Luna_1_orgB/Ab_N_Luna`](agents/as-run/round-3/w3_f_v6_Luna_1_orgB/Ab_N_Luna).
- **Check 13.** `after.agent` has the sentence on its own and with another ending, which is one of the tests that the post reports. A copy with the ending in the post, among the Luna prompt lines, is [`round-3/w3_days_Luna/Ab_M_Luna`](agents/as-run/round-3/w3_days_Luna/Ab_M_Luna).
- **Check 15.** `after-script.agent` is the script route. `after.agent` has the two sentences as two lines of their own, in front of the router's line. A copy with the sentences at the end of that line, as the post shows them, is [`round-1/wfix4p/Ab_T_KoaExpress`](agents/as-run/round-1/wfix4p/Ab_T_KoaExpress).
- **Check 17.** `after.agent` has the sentence beside the action together with the Koa Express prompt lines. `after-line-only.agent` has another wording of the sentence and no other change.
- **Check 18.** `after.agent` has the two sentences, `after-script.agent` the script.
- **Check 20.** Neither file has the sentence that the check removes. `before.agent` is the agent as it was, and `after.agent` adds the Koa Express prompt lines. A copy that has the sentence is [`round-3/r3fx_KoaExpress/Ab_G_KoaExpress`](agents/as-run/round-3/r3fx_KoaExpress/Ab_G_KoaExpress).
- **Check 22.** `numbered-names.agent` is a third version, in which the two tools are called `task_01` and `task_02`.
- **Check 24.** The check has no tested change, so it has no file of its own. Its 13 tasks ran on nine of the agents, with no change to them.

## What is in here

| Folder | What it holds | Agent files |
|---|---|---|
| [`agents/guide/`](agents/guide) | An agent before and after a change, one folder per case | 58, in 23 folders |
| [`agents/source/`](agents/source) | The agents as they were written, before a copy was made for each model | 48, in 12 sets |
| [`agents/as-run/`](agents/as-run) | The exact copy that each run of the first test run used | 2,832, in 284 runs |

That is 2,938 agent files. Many are the same agent copied for another model or another run: 775 of them differ from each other.

### `agents/guide`: before and after

Each folder is one case, under the id it had while the tests ran: `ALL` for all models, and `LUNA`, `KOA` or `HAIKU` for one model. The table above leads from each check to its folder.

- **Two folders belong to no check:** `ALL-10` (several orders in one message) and `HAIKU-3` (a number passed as "01"). Both were cases in the first run. With real actions, neither problem reached the customer.
- **Versions that ran.** 46 of the 58 files are agent versions that the second run used too. The other 12 are the eight files with a stand-in value, `after.agent` in `ALL-6` and in `ALL-7`, and the two files of `ALL-2`.
- **Stand-in values.** Eight files carry a stand-in in place of a test value: `SUPPORT_EMAIL_ADDRESS` in two files of `ALL-11`, `stand-in-case-id` in `LUNA-1` and `LUNA-3`, and `your-test-contact-id`, `customer@example.com` and the flow name `Create_Case` in `ALL-9`.
- **One change on its own.** Four `after.agent` files show one change alone, in a form that was not run: those in `ALL-6`, `ALL-7`, `LUNA-1` and `LUNA-3`. The notes above name a copy of the version that ran.
- **No model line.** Most of these files have no model line, so they run on the default model of the org. The four `Ask_Nimbus` files name GPT-4.1.

### `agents/source`: the agents as written

| Set | Agents |
|---|---|
| `existing-orgA` | Six agents that already existed in one of the test orgs: `AgentScript_Copilot_Agent_10`, `Case_Management_Agent_1`, `Dev_Copilot_Agent_1`, `Personal_Portfolio_Agent_14`, `Sf_Apex_Agent_1`, `Sf_LWC_Agent_1` |
| `existing-orgB` | Four agents that already existed in another: `Ask_Nimbus_5`, `Case_Management_Agent_1`, `Personal_Portfolio_Agent_14`, `Standard_Service_Agent_1` |
| `project` | The three agents of the Salesforce project the tests started in: `Ask_Nimbus_5`, `Case_Management_Agent_1`, `Standard_Service_Agent_1` |
| `new-agents` | Six agents written for the test: `Bank_Card`, `Clinic_Booking`, `Lead_Qualifier`, `Shop_Returns`, `Staff_Helpdesk`, `Travel_Desk` |
| `extra` | `Hotel_Persona`, `Travel_Cover` |
| `gaps`, `lab`, `locale` | `Gap_Desk`, `Lab`, `Global_Desk` |
| `prompt-style` | `Prompt_Style`, for testing how the wording of instructions changes behaviour |
| `round-2-inputs` | The eight agents round two started from |
| `round-3` | The ten agents round three started from |
| `round-3-script-checks` | Five small agents where the script does a check: `Date_Check`, `Missing_Action`, `Read_Back`, `Saved_Record`, `Several_Orders` |

There are 27 different agents here. Some appear in more than one set, each time in the version that round used. The rounds are those of the first run. The second run started from the same files.

Eight source files are placeholders, for five agents: `Gap_Desk`, `Lab`, `Global_Desk`, `Live_Desk` and `Script_Desk`. They start with the comment "Replaced in full by". For those, the test script wrote the whole agent at run time. The agent that actually ran is in `agents/as-run`.

### `agents/as-run`: the exact copy each run used

These are the copies of the first run. The path is `agents/as-run/<round>/<run>/<agent>_<model>/`. Before a run started, the test runner made one copy of the agent per model and, where the run tested a change, added the change. Those copies are kept here unchanged, apart from the replacements listed under [What was changed in these files](#what-was-changed-in-these-files).

- **Agent names.** Most copies are named `Ab_<letter>_<model>`. The letter is only a label within that run. The `config` block inside the file keeps the real name, for example `developer_name: "Travel_Desk"`.
- **Model names.** `GPT41`, `Luna`, `KoaExpress` and `Haiku45`, as in the table below.
- **Only the model line differs.** Where one run has copies of an agent for several models, the copies differ in the model line only. That holds for 689 of 690 such cases. The exception is a smoke test, `round-3/r3smoke_script`, where the script was edited between two copies.

Each agent in `source` and `as-run` sits in its own folder with its `.bundle-meta.xml`, which is the layout of an `aiAuthoringBundles` folder in a Salesforce project.

## Two test runs

The agents were run twice.

| | First run | Second run |
|---|---|---|
| When | 23 and 24 December 2026 | 26 December 2026 |
| Actions | In most chats a stand-in tool, with its result given by the script | Apex actions that really ran, in the live mode of agent preview |
| Chats counted | 10,858 | 11,486 |
| What it did | Found the problems and tried the first changes | Ran the tests again with real actions |
| Where it shows | The copies in `agents/as-run` | The figures in the posts |

**The figures in the posts are from the second run.** The main post names two exceptions under [Test details and limits][limits]:

- Check 7, an action that saves nothing, was tested with a real flow that created case records. Those 432 chats are from the first run.
- Three points about the model line in check 1 rest on seven chats in simulated mode.

**Both runs used the same agent files.** For the second run, the test runner took the agent file and, just before the chat, turned every stand-in tool into an action that calls a small Apex class. Where script lines held what a lookup returns, the Apex class returned it and the script printed that answer. The instructions, the routes and the names stayed as they are. The converted files and the Apex classes are not in this repository.

**What the second run used.** It ran 195 versions of 28 agents. 172 of those versions are in this repository: the text is the same once the model line and the agent user are set aside, and for seven of them blank lines too. They cover 10,207 of the 11,486 chats. The other 23 versions are not here:

| Agent | Versions | Chats | Why they are not here |
|---|---|---|---|
| `Ask_Nimbus` | 7 | 683 | For the second run its article search became an action, and its transfer to a person became a tool that records the call. The first run's versions are here |
| The seven other existing agents | 12 | 492 | They ran with test actions in place of their own flows and Apex classes (see [How the tests were run](#how-the-tests-were-run)). The agents themselves are in `agents/source` |
| `Verify_Desk` | 2 | 64 | It was written for the second run, for check 3 |
| `Shop_Returns` | 2 | 40 | The day count of check 9 together with an earlier set of prompt lines. The nearest copies here differ in two or three sentences of the system text |

## How the tests were run

In both runs:

- **The same agent on four models.** The copies of an agent differ only in the model line and in the name of the copy:

  | Name in this repo | Model | Model line |
  |---|---|---|
  | `GPT41` | GPT-4.1 | `model: "model://sfdc_ai__DefaultGPT41"` |
  | `Luna` | GPT-5.6 Luna | `model: "model://sfdc_ai__DefaultGPT56Luna"` |
  | `KoaExpress` | Koa Express | `model: "model://sfdc_ai__DefaultSalesforceKoaExpress"` |
  | `Haiku45` | Claude Haiku 4.5 | `model: "model://sfdc_ai__DefaultBedrockAnthropicClaude45Haiku"` |

- **Agent preview, with no agent published.** Each chat was a preview session started from a local `.agent` file, through the Agents library that ships with the Salesforce CLI (version 2.162.7). That is the library behind `sf agent preview`. No agent was deployed or published.
- **Written customer messages.** Each chat follows a fixed list of customer messages. The same list was sent to every model, in most tests several times, because the same message does not always get the same reply.
- **Chats cut short by the model limit were run again.** A chat that ran into the org's hourly limit on model calls was dropped and run again later. It is not counted.
- **Counts, not rates.** Results are given as "6 of 16". Many rest on 3 to 16 chats. Read them as a direction, not as a rate to expect in production.

### The second run

- **Real actions in live mode.** Every chat ran in the live mode of agent preview, in which the agent's actions really run. An action ran in 8,799 of the 11,486 chats, 12,251 times in all. In the other chats no action was called: some agents have none, and some messages need none.
- **Apex classes written for the test.** 96 small Apex classes were deployed to each of the five test orgs: 65 for the actions of the test agents, 30 in place of the flows and Apex classes that the existing agents call, and one that holds the test data. They return fixed test data and read and write no records. Every action that ran in this run is one of them. So every model gets the same answer from the same call, and the action cannot be the reason two models differ.
- **The existing agents ran with test actions.** Eight agents already existed in a test org before the tests. For seven of them, every flow and Apex class that they call was replaced by a test class with the same inputs and outputs. They ran as copies under another name: employee agents with no messaging variables and no agent user. One of the seven, `Personal_Portfolio_Agent`, also ran under its own name in 31 chats. The eighth, `Ask_Nimbus`, got an Apex action for its article search.
- **No transfer to a person.** Where an agent hands the chat to a person, a tool that records the call took the place of the transfer.
- **Counted by the action.** A booking counts as changed when the action ran and saved its result, not when the agent said so.

### The first run

- **Stand-in actions in most chats.** 17,144 of the 19,119 saved chats ran on test agents whose actions are stand-ins written in the agent file. A stand-in is a tool that stores its inputs in variables. Script lines then give the model a fixed result. The model picks the tool and fills in its inputs as it does for any action, but no flow, Apex class or knowledge search runs, and nothing in an org is read or written. Every model gets the same result on every run, so the action cannot be the reason two models differ.
- **Real actions in the other 1,975 saved chats.** These ran on the existing agents, which call flows, Apex and knowledge searches, and on `Live_Desk`, which was built around a real flow:
  - **1,424 ran as live tests,** where the real actions ran against test data. 588 were in round one. Of these, 538 are the first exploratory runs, which searched knowledge articles and read and updated cases, all demo data. 836 were in round three, all in the tests of a real flow that creates case records. The records were deleted afterwards. A real action ran in 636 of the 1,424 chats. Of the others, 630 ran into the model limit.
  - **551 ran with simulated actions,** where agent preview makes up what an action returns. It made up a result in 424 of them.
- **Among the 10,858 chats counted,** 9,956 ran on agents with stand-in actions and 902 on agents with real actions: 460 live, 423 simulated, and 19 that were run both ways and cannot be told apart in the saved record.
- **Counted by what was saved.** A booking counts as changed when the variable or record changed, not when the agent said so.
- **The model limit.** Each test org allowed 1,000 model calls an hour. 7,056 of the saved chats ran into that limit.

## How much was tested

A **chat** is one preview session: one customer, one or more messages. A **trace** is the platform's step-by-step record of how the agent handled one customer message. A single-turn chat has one customer message. A multi-turn chat has two or more; the longest has 12 in both runs.

A chat is counted when it ran to the end with no error and without running into the model limit.

### The second run: 11,486 chats

The second run has 11,486 counted chats, with 19,727 customer messages and one trace for each message. Five more chats stopped with an error before the first reply and are not counted. Chats that ran into the model limit were not saved.

By model:

| Model | Test chats | Single-turn | Multi-turn | Agents | Orgs |
|---|---|---|---|---|---|
| GPT-4.1 | 2,171 | 1,269 | 902 | 28 | 5 |
| Luna | 3,642 | 2,284 | 1,358 | 28 | 5 |
| Koa Express | 3,706 | 2,296 | 1,410 | 28 | 5 |
| Haiku 4.5 | 1,967 | 1,125 | 842 | 28 | 5 |
| All | 11,486 | 6,974 | 4,512 | 28 | 5 |

Every model was run on all 28 agents and in all five test orgs. Luna and Koa Express have more chats because most wording changes were tested on those two.

By agent:

| Agent | Test chats | Single-turn | Multi-turn | Orgs | GPT-4.1 | Luna | Koa Express | Haiku 4.5 |
|---|---|---|---|---|---|---|---|---|
| `Gap_Desk` | 1,147 | 1,135 | 12 | 5 | 235 | 350 | 335 | 227 |
| `Date_Desk` | 1,018 | 653 | 365 | 5 | 223 | 325 | 326 | 144 |
| `Global_Desk` | 966 | 862 | 104 | 5 | 246 | 246 | 246 | 228 |
| `Shop_Returns` | 806 | 389 | 417 | 5 | 101 | 299 | 305 | 101 |
| `Lab` | 766 | 408 | 358 | 5 | 193 | 193 | 192 | 188 |
| `Staff_Helpdesk` | 752 | 646 | 106 | 5 | 86 | 285 | 298 | 83 |
| `Ask_Nimbus` | 683 | 289 | 394 | 5 | 140 | 219 | 216 | 108 |
| `Travel_Desk` | 682 | 172 | 510 | 5 | 92 | 214 | 268 | 108 |
| `Lead_Qualifier` | 652 | 474 | 178 | 5 | 42 | 290 | 281 | 39 |
| `Bank_Card` | 612 | 402 | 210 | 5 | 60 | 243 | 249 | 60 |
| `Clinic_Booking` | 509 | 354 | 155 | 5 | 54 | 198 | 206 | 51 |
| `Prompt_Style` | 480 | 80 | 400 | 5 | 120 | 120 | 120 | 120 |
| `Voice_Desk` | 387 | 64 | 323 | 4 | 84 | 123 | 123 | 57 |
| `Hotel_Persona` | 328 | 72 | 256 | 5 | 82 | 82 | 82 | 82 |
| `Order_Desk` | 315 | 252 | 63 | 5 | 75 | 90 | 90 | 60 |
| `Travel_Cover` | 256 | 224 | 32 | 3 | 64 | 64 | 64 | 64 |
| `Case_Desk` | 234 | 117 | 117 | 4 | 54 | 72 | 72 | 36 |
| `Case_Management_Agent` (copy) | 224 | 16 | 208 | 5 | 56 | 56 | 56 | 56 |
| `Planted_Desk` | 180 | 180 | 0 | 5 | 45 | 45 | 45 | 45 |
| `Personal_Portfolio_Agent` (copy) | 122 | 56 | 66 | 3 | 29 | 30 | 33 | 30 |
| `Contact_Desk` | 117 | 39 | 78 | 4 | 27 | 36 | 36 | 18 |
| `Verify_Desk` | 64 | 0 | 64 | 2 | 16 | 16 | 16 | 16 |
| `Standard_Service_Agent` (copy) | 48 | 0 | 48 | 1 | 12 | 12 | 12 | 12 |
| `Link_Desk` | 40 | 0 | 40 | 2 | 10 | 10 | 10 | 10 |
| `Sf_Apex_Agent` (copy) | 34 | 34 | 0 | 3 | 9 | 8 | 9 | 8 |
| `Dev_Copilot_Agent` (copy) | 32 | 32 | 0 | 2 | 8 | 8 | 8 | 8 |
| `AgentScript_Copilot_Agent` (copy) | 16 | 8 | 8 | 2 | 4 | 4 | 4 | 4 |
| `Sf_LWC_Agent` (copy) | 16 | 16 | 0 | 3 | 4 | 4 | 4 | 4 |
| All 28 agents | 11,486 | 6,974 | 4,512 | 5 | 2,171 | 3,642 | 3,706 | 1,967 |

How to read the table:

- **Agent** is the `developer_name` of the agent. "(copy)" marks an existing agent, which ran with test actions in place of its own.
- **Orgs** is the number of test orgs the agent was run in, out of five.
- **The last four columns** split the test chats by model.
- **`Verify_Desk` is new in this run, and `Live_Desk` is missing.** `Live_Desk` was not run again, because its test with a real flow is the one from the first run.

### The first run: 10,858 chats

| | Saved | Counted |
|---|---|---|
| Chats | 19,119 | 10,858 |
| Customer messages | 28,618 | 18,256 |
| Traces | 28,535 | |

The follow-up test is left out of the counted totals.

By round:

| Round | What it looked at | Runs | Chats saved | Chats counted |
|---|---|---|---|---|
| `round-1` | The first comparison: the existing agents and the six new ones on all four models. Also the language list, the built-in safety checks, how instructions are worded, and the first changes | 89 | 5,153 | 4,357 |
| `round-2` | A second pass, run separately as a check: the round-one tests again with no live tests, plus new chats | 20 | 1,841 | 1,798 |
| `round-3` | What was still open: the suggested prompt lines word for word, checks done by the script instead of the prompt, dates, a real flow that creates cases, and 40 chats at once | 170 | 11,398 | 4,592 |
| `follow-up` | Names: whether the name of a tool or a route matters apart from its description, and where an instruction is best placed | 1 | 616 | Not in the totals |
| `router-test` | A short "yes" after a quote on `Travel_Desk`, with three changes to the router, on GPT-4.1 and Haiku 4.5 | 4 | 111 | 111 |
| All | | 284 | 19,119 | 10,858 |

Round three has far more saved chats than counted ones, mainly because 6,552 of its chats ran into the model limit and were run again.

By model:

| Model | Chats saved | Chats counted | Single-turn | Multi-turn | Agents | Orgs |
|---|---|---|---|---|---|---|
| GPT-4.1 | 3,002 | 2,021 | 1,163 | 858 | 28 | 5 |
| Luna | 6,778 | 3,485 | 2,174 | 1,311 | 28 | 5 |
| Koa Express | 6,631 | 3,500 | 2,177 | 1,323 | 28 | 5 |
| Haiku 4.5 | 2,648 | 1,852 | 1,047 | 805 | 28 | 5 |
| The first probes, before the four model names were settled | 60 | 0 | | | | |
| All | 19,119 | 10,858 | 6,561 | 4,297 | 28 | 5 |

The single-turn and multi-turn columns split the counted chats. Every model was run on all 28 agents and in all five test orgs. Luna and Koa Express have more chats because the wording changes were tested on those two only.

By agent, among the 10,858 counted chats:

| Agent | Test chats | Single-turn | Multi-turn | Orgs | GPT-4.1 | Luna | Koa Express | Haiku 4.5 |
|---|---|---|---|---|---|---|---|---|
| `Global_Desk` | 966 | 862 | 104 | 3 | 246 | 246 | 246 | 228 |
| `Date_Desk` | 946 | 605 | 341 | 5 | 199 | 301 | 302 | 144 |
| `Shop_Returns` | 806 | 387 | 419 | 5 | 101 | 299 | 305 | 101 |
| `Staff_Helpdesk` | 752 | 646 | 106 | 5 | 86 | 285 | 298 | 83 |
| `Gap_Desk` | 699 | 687 | 12 | 5 | 123 | 238 | 223 | 115 |
| `Ask_Nimbus` | 671 | 277 | 394 | 3 | 140 | 213 | 210 | 108 |
| `Lab` | 638 | 408 | 230 | 4 | 161 | 161 | 160 | 156 |
| `Lead_Qualifier` | 634 | 456 | 178 | 5 | 42 | 281 | 272 | 39 |
| `Travel_Desk` | 630 | 172 | 458 | 5 | 92 | 213 | 218 | 107 |
| `Bank_Card` | 606 | 398 | 208 | 5 | 60 | 240 | 246 | 60 |
| `Clinic_Booking` | 509 | 354 | 155 | 5 | 54 | 198 | 206 | 51 |
| `Prompt_Style` | 480 | 80 | 400 | 3 | 120 | 120 | 120 | 120 |
| `Live_Desk` | 432 | 216 | 216 | 1 | 108 | 108 | 108 | 108 |
| `Hotel_Persona` | 328 | 72 | 256 | 2 | 82 | 82 | 82 | 82 |
| `Voice_Desk` | 267 | 47 | 220 | 4 | 45 | 96 | 96 | 30 |
| `Travel_Cover` | 256 | 224 | 32 | 1 | 64 | 64 | 64 | 64 |
| `Order_Desk` | 255 | 204 | 51 | 1 | 60 | 75 | 75 | 45 |
| `Case_Management_Agent` | 224 | 16 | 208 | 2 | 56 | 56 | 56 | 56 |
| `Planted_Desk` | 180 | 180 | 0 | 2 | 45 | 45 | 45 | 45 |
| `Case_Desk` | 162 | 81 | 81 | 1 | 36 | 54 | 54 | 18 |
| `Personal_Portfolio_Agent` | 146 | 72 | 74 | 2 | 35 | 36 | 39 | 36 |
| `Contact_Desk` | 81 | 27 | 54 | 1 | 18 | 27 | 27 | 9 |
| `Standard_Service_Agent` | 48 | 0 | 48 | 2 | 12 | 12 | 12 | 12 |
| `Link_Desk` | 40 | 0 | 40 | 1 | 10 | 10 | 10 | 10 |
| `Sf_Apex_Agent` | 34 | 34 | 0 | 3 | 9 | 8 | 9 | 8 |
| `Dev_Copilot_Agent` | 32 | 32 | 0 | 1 | 8 | 8 | 8 | 8 |
| `AgentScript_Copilot_Agent` | 20 | 8 | 12 | 1 | 5 | 5 | 5 | 5 |
| `Sf_LWC_Agent` | 16 | 16 | 0 | 2 | 4 | 4 | 4 | 4 |
| All 28 agents | 10,858 | 6,561 | 4,297 | 5 | 2,021 | 3,485 | 3,500 | 1,852 |

How to read the table:

- **Agent** is the `developer_name` in the agent copy that ran. Search `agents/as-run` for that name to find its files.
- **Seven agents have no file of their own in `agents/source`:** `Date_Desk`, `Voice_Desk`, `Order_Desk`, `Planted_Desk`, `Case_Desk`, `Contact_Desk` and `Link_Desk`. The test script wrote them at run time.
- **Orgs** is the number of test orgs the agent was run in, out of five. For four agents some chats have no org on record, so the number may be too low: `Ask_Nimbus` (128 chats), `Case_Management_Agent` (48 chats), `Personal_Portfolio_Agent` (47 chats) and `Standard_Service_Agent` (12 chats).
- **The last four columns** split the test chats by model.
- **Six agents call real actions:** `Live_Desk` (432 chats, all live), `Case_Management_Agent` (224, all simulated), `Personal_Portfolio_Agent` (24 live, 103 simulated, 19 not known), `Standard_Service_Agent` (48, all simulated), `Dev_Copilot_Agent` (32, all simulated) and `AgentScript_Copilot_Agent` (4 live, 16 simulated). In the chats counted here, the other 22 agents use stand-in actions only. `Ask_Nimbus` ran with its real actions only in the first exploratory runs, which are not counted.
- **The follow-up test is not in this table.** Its 616 saved chats ran on variants of `Gap_Desk` and `Lab`.

### How many orgs

Six Salesforce orgs were used.

- **Five test orgs, Org A to Org E.** They carried both runs. In the first run that is the three rounds and the follow-up, with the router test in one of them. Folder names use `orgA` to `orgE` in place of the org names.
- **One more org, Org F,** was used only for the first exploratory runs on 23 December.

Counted chats by org:

| Run | Org A | Org B | Org C | Org D | Org E | Org not recorded |
|---|---|---|---|---|---|---|
| Second run | 2,225 | 2,482 | 2,117 | 2,292 | 2,370 | 0 |
| First run | 1,670 | 2,250 | 2,557 | 1,951 | 2,195 | 235 |

The 235 chats with no org on record are from round one.

## What was changed in these files

The agent files are as they ran, with three kinds of replacement:

- **The agent user.** The login name of the agent user is replaced by `your-agent-user`, in 250 places.
- **Record ids.** Two ids that pointed at records in a test org are replaced by made-up ids of the same kind, in 71 places. One is the contact used in the live case tests. The other is a knowledge search setting in `Standard_Service_Agent_1`.
- **Org names.** In folder names, the org names are replaced by `orgA` to `orgF`.

In `agents/guide`, eight files also carry a stand-in value, and four show one change on its own. Both are listed under [`agents/guide`: before and after](#agentsguide-before-and-after).

Nothing else was edited. Customer names, email addresses and companies inside the agents are test data.

## Using an agent from here

1. Put the agent in `force-app/main/default/aiAuthoringBundles/` of a Salesforce project. An agent in `agents/source` or `agents/as-run` has a folder of its own with its `.bundle-meta.xml`: copy that folder. A file in `agents/guide` has none: make a folder with the agent's name, copy the file into it under that name (for example `Travel_Desk/Travel_Desk.agent`), and add a `.bundle-meta.xml` from one of the other folders, renamed in the same way.
2. If the file has a `default_agent_user` line, set it to an agent user in your org.
3. Check the model line. Not every org has all four models. A file with no `model_config` block runs on the default model of the org. To choose a model, add the block above `start_agent`, as the copies in `agents/as-run` have it.
4. Run it in agent preview, for example with `sf agent preview --authoring-bundle Travel_Desk --target-org my-org`.

Three things to know:

- **Stand-in tools need nothing else.** Most of the test agents use stand-in tools, which need no flow and no Apex class: they run in agent preview as they are. The existing agents and `Live_Desk` call flows, Apex classes and knowledge searches that are not in this repository: run those in preview with simulated actions, or point them at actions of your own.
- **Remove the `<target>` line before you deploy a bundle.** Most `.bundle-meta.xml` files here still name an agent version of a test org, such as `Sf_Apex_Agent.v1`. The tests ran from the local file and never deployed these bundles, so the line was not used. In a deployed bundle it ties the bundle to that published agent version.
- **The agents state a date.** Most test agents state the date of the first run in their instructions ("Today is Wednesday 23 December 2026"), and some scripts hold fixed dates, such as the day counts of check 9 and the quarter limits of check 10. Change them before you judge an answer about dates.

To test an agent of your own, see [How to run your own regression tests][tests] in the main post.

## Limits

- **Preview only.** Everything ran in agent preview, not on published agents. Voice and messaging channels were not used.
- **Small counts.** The test chats were written to find problems, and many results rest on a handful of chats. They do not say how often a problem will show in production.
- **Not a ranking.** The posts show what each model needs. They do not say which model to choose. Cost and speed were not compared.
- **Fixed test data.** In the second run the actions really ran, but each one returns fixed test data and writes no records. Only the test for check 7, from the first run, used a flow that creates records. So the tests say little about actions that are slow or that stop with an error.
- **Not every agent that ran is here.** The second run's converted files, its Apex classes and 23 of its 195 agent versions are not in this repository. [Two test runs](#two-test-runs) lists them.

[site]: https://salesforcediaries.com/
[main]: https://salesforcediaries.com/2026/12/28/agentforce-model-migration/
[luna]: https://salesforcediaries.com/2026/12/28/gpt-5-6-luna-agentforce/
[koa]: https://salesforcediaries.com/2026/12/28/koa-express-agentforce/
[haiku]: https://salesforcediaries.com/2026/12/28/claude-haiku-4-5-agentforce/
[tests]: https://salesforcediaries.com/2026/12/28/agentforce-model-migration/#h-how-to-run-your-own-regression-tests
[limits]: https://salesforcediaries.com/2026/12/28/agentforce-model-migration/#h-test-details-and-limits
[c1]: https://salesforcediaries.com/2026/12/28/agentforce-model-migration/#h-1-the-model-line
[c2]: https://salesforcediaries.com/2026/12/28/agentforce-model-migration/#h-2-the-language-list
[c3]: https://salesforcediaries.com/2026/12/28/agentforce-model-migration/#h-3-tool-and-action-names
[c4]: https://salesforcediaries.com/2026/12/28/agentforce-model-migration/#h-4-descriptions-of-inputs-and-routes
[c5]: https://salesforcediaries.com/2026/12/28/agentforce-model-migration/#h-5-route-names
[c6]: https://salesforcediaries.com/2026/12/28/agentforce-model-migration/#h-6-dates-with-two-readings
[c7]: https://salesforcediaries.com/2026/12/28/agentforce-model-migration/#h-7-an-action-that-saves-nothing
[c8]: https://salesforcediaries.com/2026/12/28/agentforce-model-migration/#h-8-a-request-the-agent-cannot-carry-out
[c9-luna]: https://salesforcediaries.com/2026/12/28/gpt-5-6-luna-agentforce/#h-1-count-the-days-in-the-action
[c9-koa]: https://salesforcediaries.com/2026/12/28/koa-express-agentforce/#h-2-count-the-days-in-the-action
[c9-haiku]: https://salesforcediaries.com/2026/12/28/claude-haiku-4-5-agentforce/#h-4-count-the-days-in-the-action
[c10]: https://salesforcediaries.com/2026/12/28/gpt-5-6-luna-agentforce/#h-2-work-out-the-quarter-in-the-script
[c11]: https://salesforcediaries.com/2026/12/28/gpt-5-6-luna-agentforce/#h-3-say-what-counts-as-a-request
[c12]: https://salesforcediaries.com/2026/12/28/gpt-5-6-luna-agentforce/#h-4-name-the-format-marks-you-do-not-want
[c13]: https://salesforcediaries.com/2026/12/28/gpt-5-6-luna-agentforce/#h-5-say-what-a-medicine-answer-must-leave-out
[c14]: https://salesforcediaries.com/2026/12/28/gpt-5-6-luna-agentforce/#h-6-stop-early-hand-offs-for-angry-customers
[c15]: https://salesforcediaries.com/2026/12/28/koa-express-agentforce/#h-1-keep-a-short-yes-on-the-right-route
[c16]: https://salesforcediaries.com/2026/12/28/koa-express-agentforce/#h-3-hide-internal-result-lines
[c17]: https://salesforcediaries.com/2026/12/28/koa-express-agentforce/#h-4-use-the-details-the-customer-already-gave
[c18]: https://salesforcediaries.com/2026/12/28/koa-express-agentforce/#h-5-read-a-spoken-number-back
[c19]: https://salesforcediaries.com/2026/12/28/koa-express-agentforce/#h-6-say-what-was-saved
[c20]: https://salesforcediaries.com/2026/12/28/koa-express-agentforce/#h-7-remove-a-line-that-hides-a-record
[c21]: https://salesforcediaries.com/2026/12/28/claude-haiku-4-5-agentforce/#h-1-give-the-router-its-own-model
[c22]: https://salesforcediaries.com/2026/12/28/claude-haiku-4-5-agentforce/#h-2-match-each-tool-name-to-its-description
[c23]: https://salesforcediaries.com/2026/12/28/claude-haiku-4-5-agentforce/#h-3-replace-vague-rules-with-a-number
[c24]: https://salesforcediaries.com/2026/12/28/claude-haiku-4-5-agentforce/#h-5-test-every-task-that-needs-a-yes
