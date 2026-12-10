# [REFACTOR][run_on_conversation][Each multi-agent structure runs an agent's turn and reads its answer its own way]

Labels: tech-debt, structs, ai-generated

## Problem statement

A multi-agent structure does one small job over and over in a run. It runs an agent on the shared conversation, gets that agent's answer, and records the answer for the agents that come next. Every structure writes this job itself, and they disagree on what "the answer" is:

- About a dozen structures, among them AgentRearrange, ConcurrentWorkflow, MajorityVoting, MixtureOfAgents and RoundRobinSwarm, read the agent's last memory message with `agent_answer`.
- HierarchicalSwarm sets `output_type="final"` on the caller's agents when it is built, and the agents keep that setting after the swarm is gone.
- GroupChat sets `output_type="final"` for one call and then restores the old value.
- LLMCouncil, AuctionSwarm, SpreadSheetSwarm, PlannerWorkerSwarm and `grid_swarm` record whatever `run()` returns. With the default `output_type` that is more than the answer. I found this by reading the code, so each fix below proves it before changing it.

They also disagree on how an agent starts each turn with a fresh context. Some pass `messages=`, which makes the request start from the shared history. Others call `reset_agents` or `agent.reset()`, which wipes memory the caller may want to keep. There are 30 of those calls.

The cost shows up as the same fix landing one structure at a time. Record the answer instead of the transcript: #3706, #3691, #3985. Start each task on a fresh conversation: #3969, #3562, #4032. Tests pay as well. Structure tests write an agent's answer into its memory by hand so the structure under test can read it back, and the turn helpers have no test file of their own.

Two helpers already point at the fix. `run_on_conversation` runs a whole turn: it builds typed turns, runs the agent, reads the answer and records it. Only broadcast, one_to_one, one_to_three and the swarming architectures use it. `run_single_agent` became HierarchicalSwarm's shared runner in #4067, but it only forwards to `agent.run`. It is also public and documented as returning what `run()` returns, so it can't take on this job without breaking its callers.

## Solution

Make `run_on_conversation` the one place a structure runs an agent's turn. Add `run_layer_on_conversation` for a layer of agents that run at once. Then move the structures that share one conversation onto the two calls, one small PR at a time.

MajorityVoting moves first. It already works the way the layer form will, so the move changes nothing a caller can see. Structures whose recorded output would change move later, each as its own fix with a check that fails on master first. HierarchicalSwarm moves last, after checking with you, because it is changing often right now.

## User stories

1. As a structure author, I want one call that runs an agent on the shared conversation and records its answer, so that I stop writing typed turns, the run call, answer extraction and recording into every structure.
2. As a structure author, I want one rule for an agent's answer, so that every structure records the same thing for the same agent.
3. As a structure author, I want a layer call that runs several agents at once and records their answers in agent order, so that voting and aggregation layers stop writing their own thread pools.
4. As a structure author, I want every agent in a layer to get the same history, so that an agent that finishes first can't change what the others see.
5. As a structure author, I want each turn to send the shared conversation as typed turns through `messages=`, so that an agent's earlier runs stay out of the request without a reset.
6. As a structure author, I want a failed agent's exception to reach my structure unchanged, with nothing recorded, so that my structure's own retry or `on_error` setting decides what happens next.
7. As a structure author, I want a layer with a failed agent to record nothing from that layer, so that the conversation never holds half a layer.
8. As a structure author, I want to pass `img`, `streaming_callback` and other `run` arguments through the turn, so that the turn doesn't copy every `Agent.run` option into its own signature.
9. As a structure author, I want to give one agent a task other than the conversation's last turn, so that RoundRobinSwarm and HierarchicalSwarm workers can use the turn too. This arrives with the first structure that needs it.
10. As a structure author, I want to add a per-agent preamble that isn't recorded, so that AgentRearrange's awareness text can move onto the turn. This arrives with AgentRearrange.
11. As a structure author, I want to leave chosen roles out of an agent's history, so that HierarchicalSwarm workers don't see the director's rows. This arrives with HierarchicalSwarm.
12. As a structure author, I want async forms of both calls, so that the `arun` paths of MajorityVoting, MixtureOfAgents, CouncilAsAJudge and ConcurrentWorkflow follow the same rules. These arrive with MajorityVoting.arun.
13. As a user of a structure, I want my agents' settings left as I set them, so that an agent I reuse after HierarchicalSwarm doesn't quietly return only its final message.
14. As a user of a structure, I want the shared conversation to hold each agent's answer and not its transcript, so that the history doesn't grow on every loop and later agents don't pay for tokens they don't need.
15. As a user of a structure, I want my agents' memory left alone unless I reset it, so that a structure doesn't wipe it for me.
16. As a user who nests a structure as an agent, I want the turn to fall back to what `run()` returns when there is no memory message, so that nesting keeps working.
17. As a user, I want a blank reply recorded as blank, as #3985 made it, so that an older answer never stands in for it.
18. As a reader of a run's conversation, I want each answer recorded under its agent's name, and a layer's answers in agent order, so that two runs of the same structure record in the same order.
19. As a user of the public `run_single_agent`, I want it to keep returning what `run()` returns, so that my code needs no change.
20. As a user of MajorityVoting, I want the votes and the consensus recorded exactly as today after the first move, so that the refactor changes nothing I can see.
21. As a test writer, I want turn behaviour tested once, through the two calls, with a small fake agent, so that structure tests only cover what that structure does.
22. As a test writer, I want a fake agent that needs only `run` and a last memory message, so that I don't build a real Agent with a stubbed model to test a turn.
23. As a test writer, I want a structure's answer-extraction tests deleted when it moves, so that one behaviour isn't tested in a dozen places.
24. As a maintainer, I want an answer-extraction fix to land in one place, so that it reaches every structure at once.
25. As a maintainer, I want each move in its own small PR with no visible change, so that each one is quick to review and easy to revert.
26. As a maintainer, I want a structure whose recorded output would change to move in its own fix PR, with a check that fails on master first, so that every behaviour change is visible and proven.
27. As a maintainer, I want the three unique-name checks (AgentRearrange, MajorityVoting, SpreadSheetSwarm) merged into one helper that the layer form calls, so that duplicate names fail the same way everywhere (#3665).
28. As a contributor writing a new structure, I want the turn calls to be the obvious place to start, so that a new structure doesn't add a fifth way to read an answer.

## Implementation decisions

- **Home.** The turn lives in the context utilities, next to `messages_for`, `split_last_turn` and `agent_answer`, by growing the internal `run_on_conversation`. It stays internal: not exported and with no docs page. `run_single_agent` keeps its public, documented contract.
- **Interface.** `run_on_conversation(agent, conversation, **run_kwargs)` returns the agent's answer. `run_layer_on_conversation(agents, conversation, **run_kwargs)` returns the answers in agent order. Extra keyword arguments go to `agent.run` unchanged.
- **Answer.** The agent's last memory message. Anything that writes no memory, such as a nested structure or a test double, falls back to what `run()` returned. This is `agent_answer`'s current rule.
- **Fresh context.** Every turn builds typed turns from the shared conversation with `messages_for` and `split_last_turn` and passes them as `messages=`. The helper never resets an agent.
- **Recording.** A single turn records the answer under the agent's name. A layer builds every agent's turns from the same history and runs the agents at once on `ContextThreadPoolExecutor`, so telemetry spans keep their parent. It records the answers in agent order after all of them finish.
- **Errors.** A failed turn re-raises and records nothing. In a layer, any agent's error propagates and nothing from that layer is recorded. Retries and `on_error` stay in the structures.
- **Growth.** The interface grows one structure at a time. `task=`, a preamble, a history filter and the async forms each arrive with the first structure that needs them, along with a test.
- **Unique names.** The first move leaves the name checks alone. A later step merges the three checks into one helper, and the layer form calls it.
- **Order of work.** Each step gets a sub-issue and a small PR:
  1. MajorityVoting.run onto both calls, with the voters as a layer and the consensus agent as a single turn. Sync only, no visible change.
  2. MajorityVoting.arun, adding the async forms.
  3. RoundRobinSwarm, adding `task=`.
  4. The MixtureOfAgents aggregator, sync and async.
  5. The CouncilAsAJudge aggregator.
  6. AgentRearrange's sync path, adding the preamble.
  7. One unique-name helper (#3665).
  8. Fixes that change recorded output, one PR each with a check that fails on master: LLMCouncil, AuctionSwarm, SpreadSheetSwarm, PlannerWorkerSwarm and `grid_swarm`. ConcurrentWorkflow belongs here too, because moving it from resets to `messages=` changes what its agents keep between runs.
  9. HierarchicalSwarm's workers, adding the history filter, after checking with you.
- **PR types.** Steps with no visible change are REFACTOR PRs and need no docs PR. Each step 8 PR is a FIX PR with its own issue.

## Testing decisions

- A good test here checks what a caller sees: the answer returned, the rows added to the conversation (role, content and order), the task and messages the agent received, and an exception that reaches the caller with nothing recorded. It doesn't check private state.
- There is one seam: the two turn calls. Tests use a real `Conversation` and a small fake agent defined in the test file, whose `run` records what it was given and writes a reply into a memory with a last message. No model, no network, no sleeps.
- The turn calls get one table-driven test file, since the helpers have none today. A shared `conftest.py` waits until a second file needs the fake.
- When a structure moves, its tests that only checked answer extraction are deleted, and its other offline tests stay as the regression check. Tests that call a real model stay.
- Prior art: MajorityVoting's offline tests, which replace `agent.run` with a function that writes the agent's memory; RoundRobinSwarm's tests, whose duck-typed memory has `get_final_message_content`; and the echo-agent tests for broadcast, one_to_one and one_to_three, the current callers of `run_on_conversation`.

## Out of scope

- GraphWorkflow, which builds each node's messages from the graph rather than a shared conversation.
- GroupChat, which reads tool-call bids.
- SocialAlgorithms, where the user writes the turns.
- DebateWithJudge and ExpertPanelDiscussion, where each agent relies on remembering its own earlier rounds.
- Any change to `run_single_agent`.
- Per-run state on Agent itself, such as memory that carries over between runs and `reset()`. That is a larger change to Agent.
- Making one Agent object safe to run in several tasks at once.
- Token usage, the tool-call path and SwarmRouter.

## Further notes

- The first move is about 110 changed lines outside the tests.
- If this direction works for you, I'll open a sub-issue for each step above and keep each PR small. Steps that touch files you're changing now (HierarchicalSwarm, PlannerWorkerSwarm, AgentRearrange, LLMCouncil) will rebase onto your work.

🤖 Generated with [Claude Code](https://claude.com/claude-code) (Claude Opus 5.5)
