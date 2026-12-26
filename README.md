# Agentforce model migration: the test agents

These are the Agent Script files behind the guide **Moving Agentforce agents off GPT-4.1: what to change in Agent Script**, published on [salesforcediaries.com](https://salesforcediaries.com).

The guide says what to change in an `.agent` file when an agent moves from GPT-4.1 to GPT-5.6 Luna, Koa Express or Claude Haiku 4.5. This repository holds every agent that was run to find that out. This page also says how the tests were run and how much was tested.

The saved chats and their traces are not published here. Their counts are given below.

## What is in here

| Folder | What it holds | Agent files |
|---|---|---|
| [`agents/guide/`](agents/guide) | The agent before and after each change in the guide, one folder per card | 58, for 23 cards |
| [`agents/source/`](agents/source) | The agents as they were written, before a copy was made for each model | 48, in 12 sets |
| [`agents/as-run/`](agents/as-run) | The exact copy that each test run used | 2,832, in 284 runs |

That is 2,938 agent files. Many are the same agent copied for another model or another run: 775 of them differ from each other.

### `agents/guide`: start here

Each folder is named after a card in the guide, such as `ALL-1`, `LUNA-2`, `KOA-1` or `HAIKU-1`. Most hold `before.agent` and `after.agent`. Some cards have more than one "after", for example `KOA-1/after-script.agent`, where the fix is done by the script instead of a prompt line.

These files are the same, byte for byte, as the ones that come with the guide. Two cards have no folder: `ALL-0` is the model line itself, and `HAIKU-4` has no tested fix.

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

There are 27 different agents here. Some appear in more than one set, each time in the version that round used.

Eight source files are placeholders, for five agents: `Gap_Desk`, `Lab`, `Global_Desk`, `Live_Desk` and `Script_Desk`. They start with the comment "Replaced in full by". For those, the test script wrote the whole agent at run time. The agent that actually ran is in `agents/as-run`.

### `agents/as-run`: the exact copy each run used

The path is `agents/as-run/<round>/<run>/<agent>_<model>/`. Before a run started, the test runner made one copy of the agent per model and, where the run tested a fix, added the fix. Those copies are kept here unchanged, apart from the replacements listed under [What was changed in these files](#what-was-changed-in-these-files).

- **Agent names.** Most copies are named `Ab_<letter>_<model>`. The letter is only a label within that run. The `config` block inside the file keeps the real name, for example `developer_name: "Travel_Desk"`.
- **Model names.** `GPT41`, `Luna`, `KoaExpress` and `Haiku45`, as in the table below.
- **Only the model line differs.** Where one run has copies of an agent for several models, the copies differ in the model line only. That holds for 689 of 690 such cases. The exception is a smoke test, `round-3/r3smoke_script`, where the script was edited between two copies.

Each agent in `source` and `as-run` sits in its own folder with its `.bundle-meta.xml`, which is the layout of an `aiAuthoringBundles` folder in a Salesforce project.

## How the tests were run

- **The same agent on four models.** Only the model line was changed between runs:

  | Name in this repo | Model | Model line |
  |---|---|---|
  | `GPT41` | GPT-4.1 | `model: "model://sfdc_ai__DefaultGPT41"` |
  | `Luna` | GPT-5.6 Luna | `model: "model://sfdc_ai__DefaultGPT56Luna"` |
  | `KoaExpress` | Koa Express | `model: "model://sfdc_ai__DefaultSalesforceKoaExpress"` |
  | `Haiku45` | Claude Haiku 4.5 | `model: "model://sfdc_ai__DefaultBedrockAnthropicClaude45Haiku"` |

- **Agent preview, with nothing deployed.** Each chat was a preview session started from a local `.agent` file, through the Agents library that ships with the Salesforce CLI (version 2.162.7). That is the library behind `sf agent preview`. No agent was deployed or published.
- **Written customer messages.** Each chat follows a fixed list of customer messages. The same list was sent to every model, in most tests several times, because the same message does not always get the same reply.
- **Stand-in actions in most chats.** 17,144 of the 19,119 saved chats ran on test agents whose actions are stand-ins written in the agent file. A stand-in is a tool that stores its inputs in variables. Script lines then give the model a fixed result. The model picks the tool and fills in its inputs as it does for any action, but no flow, Apex class or knowledge search runs, and nothing in an org is read or written. Every model gets the same result on every run, so the action cannot be the reason two models differ.
- **Real actions in the other 1,975 saved chats.** These ran on the existing agents, which call flows, Apex and knowledge searches, and on `Live_Desk`, which was built around a real flow:
  - **1,424 ran as live tests,** where the real actions ran against test data. 588 were in round one. Of these, 538 are the first exploratory runs, which searched knowledge articles and read and updated cases, all demo data. 836 were in round three, all in the tests of a real flow that creates case records. The records were deleted afterwards. A real action ran in 636 of the 1,424 chats. Of the others, 630 ran into the model limit.
  - **551 ran with simulated actions,** where agent preview makes up what an action returns. It made up a result in 424 of them.
- **Among the 10,858 chats counted in the guide,** 9,956 ran on agents with stand-in actions and 902 on agents with real actions: 460 live, 423 simulated, and 19 that were run both ways and cannot be told apart in the saved record.
- **Counted by what was saved.** A booking counts as changed when the variable or record changed, not when the agent said so.
- **Chats cut short by the model limit were run again.** Each test org allowed 1,000 model calls an hour. 7,056 of the saved chats ran into that limit. The runner dropped such a chat and ran it again later, so these chats are not counted in the guide.
- **Counts, not rates.** Results in the guide are given as "6 of 16". Many rest on 3 to 16 chats. Read them as a direction, not as a rate to expect in production.
- **When.** All chats ran on 23 and 24 December 2026.

## How much was tested

A **chat** is one preview session: one customer, one or more messages. A **trace** is the platform's step-by-step record of how the agent handled one customer message.

| | Saved | Counted in the guide |
|---|---|---|
| Chats | 19,119 | 10,858 |
| Customer messages | 28,618 | 18,256 |
| Traces | 28,535 | |

A chat is counted in the guide when it ran to the end with no error and without running into the model limit. The follow-up test is also left out of the guide's totals.

### By round

| Round | What it looked at | Runs | Chats saved | Chats counted in the guide |
|---|---|---|---|---|
| `round-1` | The first comparison: the existing agents and the six new ones on all four models. Also the language list, the built-in safety checks, how instructions are worded, and the first fixes | 89 | 5,153 | 4,357 |
| `round-2` | A second pass, run separately as a check: the round-one tests again with no live tests, plus new chats | 20 | 1,841 | 1,798 |
| `round-3` | What was still open: the suggested prompt lines word for word, checks done by the script instead of the prompt, dates, a real flow that creates cases, and 40 chats at once | 170 | 11,398 | 4,592 |
| `follow-up` | Names: whether the name of a tool or a route matters apart from its description, and where an instruction is best placed | 1 | 616 | Not in the totals |
| `router-test` | A short "yes" after a quote on `Travel_Desk`, with three changes to the router, on GPT-4.1 and Haiku 4.5 | 4 | 111 | 111 |
| All | | 284 | 19,119 | 10,858 |

Round three has far more saved chats than counted ones, mainly because 6,552 of its chats ran into the model limit and were run again.

### By model

| Model | Chats saved | Chats counted in the guide | Single-turn | Multi-turn | Agents | Orgs |
|---|---|---|---|---|---|---|
| GPT-4.1 | 3,002 | 2,021 | 1,163 | 858 | 28 | 5 |
| Luna | 6,778 | 3,485 | 2,174 | 1,311 | 28 | 5 |
| Koa Express | 6,631 | 3,500 | 2,177 | 1,323 | 28 | 5 |
| Haiku 4.5 | 2,648 | 1,852 | 1,047 | 805 | 28 | 5 |
| The first probes, before the four model names were settled | 60 | 0 | | | | |
| All | 19,119 | 10,858 | 6,561 | 4,297 | 28 | 5 |

The single-turn and multi-turn columns split the chats counted in the guide. A single-turn chat has one customer message. A multi-turn chat has two or more; the longest has 12. Every model was run on all 28 agents and in all five test orgs.

Luna and Koa Express have more chats because the wording changes were tested on those two only.

### By agent

How many test chats each agent had, among the 10,858 chats counted in the guide.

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

- **Five test orgs, Org A to Org E.** They carried the three rounds and the follow-up. The router test ran in one of them. Folder names use `orgA` to `orgE` in place of the org names.
- **One more org, Org F,** was used only for the first exploratory runs on 23 December.

Chats counted in the guide, by org:

| Org A | Org B | Org C | Org D | Org E | Org not recorded |
|---|---|---|---|---|---|
| 1,670 | 2,250 | 2,557 | 1,951 | 2,195 | 235 |

The 235 chats with no org on record are from round one.

## What was changed in these files

The agent files are as they ran, with three kinds of replacement:

- **The agent user.** The login name of the agent user is replaced by `your-agent-user`, in 250 places.
- **Record ids.** Two ids that pointed at records in a test org are replaced by made-up ids of the same kind, in 71 places. One is the contact used in the live case tests. The other is a knowledge search setting in `Standard_Service_Agent_1`.
- **Org names.** In folder names, the org names are replaced by `orgA` to `orgF`.

Nothing else was edited. Customer names, email addresses and companies inside the agents are test data.

## Using an agent from here

1. Copy the agent's folder into `force-app/main/default/aiAuthoringBundles/` of a Salesforce project.
2. Set `default_agent_user` to an agent user in your org.
3. Check the model line. Not every org has all four models.

Most of the test agents use stand-in actions, which need no flow and no Apex class: they run in agent preview as they are. The existing agents and `Live_Desk` call flows, Apex and knowledge searches that are not in this repository: run those in preview with simulated actions, or point them at actions of your own.

## Limits

- **Preview only.** Everything ran in agent preview, not on published agents. Voice and messaging channels were not used.
- **Small counts.** The test chats were written to find problems, and many results rest on a handful of chats. They do not say how often a problem will show in production.
- **Not a ranking.** The guide shows what each model needs. It does not say which model to choose.
- **Few real actions.** Nearly all actions were stand-ins that give the model a fixed result through the script. What a model does with the output of a real flow, Apex class or knowledge search (long or nested output, empty results, errors, slow replies) was tested only in the chats with real actions listed under [How the tests were run](#how-the-tests-were-run).
