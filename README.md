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
- **Simulated actions in most chats.** 17,695 of the 19,119 saved chats ran with simulated actions, so nothing in an org was read or written. The other 1,424 ran as live tests, where the agent's real actions ran against test data:
  - 588 in round one. Of these, 538 are the first exploratory runs, which searched knowledge articles and read and updated cases, all demo data.
  - 836 in round three, all in the tests of a real flow that creates case records. The records were deleted afterwards.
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
| `round-2` | A second pass, run separately as a check: the round-one tests again with simulated actions only, plus new chats | 20 | 1,841 | 1,798 |
| `round-3` | What was still open: the suggested prompt lines word for word, checks done by the script instead of the prompt, dates, a real flow that creates cases, and 40 chats at once | 170 | 11,398 | 4,592 |
| `follow-up` | Names: whether the name of a tool or a route matters apart from its description, and where an instruction is best placed | 1 | 616 | Not in the totals |
| `router-test` | A short "yes" after a quote on `Travel_Desk`, with three changes to the router, on GPT-4.1 and Haiku 4.5 | 4 | 111 | 111 |
| All | | 284 | 19,119 | 10,858 |

Round three has far more saved chats than counted ones, mainly because 6,552 of its chats ran into the model limit and were run again.

### By model

| Model | Chats saved | Chats counted in the guide |
|---|---|---|
| GPT-4.1 | 3,002 | 2,021 |
| Luna | 6,778 | 3,485 |
| Koa Express | 6,631 | 3,500 |
| Haiku 4.5 | 2,648 | 1,852 |
| The first probes, before the four model names were settled | 60 | 0 |

Luna and Koa Express have more because the wording changes were tested on those two only.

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

Most test chats ran with simulated actions, so many of the test agents name actions that do not exist as flows or Apex: run those in preview with simulated actions. The existing agents call flows, Apex and knowledge searches that are not in this repository.

## Limits

- **Preview only.** Everything ran in agent preview, not on published agents. Voice and messaging channels were not used.
- **Small counts.** The test chats were written to find problems, and many results rest on a handful of chats. They do not say how often a problem will show in production.
- **Not a ranking.** The guide shows what each model needs. It does not say which model to choose.
- **Few real actions.** Nearly all actions were simulated. The live tests are listed under [How the tests were run](#how-the-tests-were-run).
