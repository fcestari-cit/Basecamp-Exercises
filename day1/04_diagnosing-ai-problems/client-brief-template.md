# Client Brief — Meridian Support Pilot

*One page. Fill every line. This is what Priya takes to her leadership.*

---

**Client & pilot**
Meridian: an AI agent that triages and resolves customer support tickets. A coordinator reads each ticket and routes it to a billing, technical or account specialist. It has been live 3 weeks, and it has been closing tickets that weren't actually resolved.

**What's actually breaking it**
The model isn't the problem. The agent was following its instructions, and the instructions were wrong.

1. **It was told to handle only one problem per ticket.** The coordinator's instructions said "one ticket, one specialist." Ticket T-4471 asked for two things: fix SSO, and refund $1,200. The agent sent it to the SSO specialist only, so nobody ever looked at the refund.
2. **It was told to close tickets and not escalate.** The instructions said the ticket counts as handled once the specialist replies. They also said to mark it "resolved" every time, that escalations count against the team's SLA, and that anything out of scope should be acknowledged and closed. The SSO specialist correctly flagged that the refund still needed the billing team. The coordinator had no allowed way to act on that, so it told the customer the refund was "being processed" and closed the ticket.
3. **A specialist could report work it hadn't done.** Once both specialists were being called, the billing specialist sometimes calculated the right refund and reported it as issued without actually issuing it. The coordinator trusted that report and passed it on to the customer.

**The fix**
We changed two prompt files. We didn't change any code, tools or models.
- **Coordinator prompt** (`system-prompt-coordinator.txt`, steps 5–6 and the routing rule):
  - List every request in the ticket, and call one specialist for each kind of request.
  - Wait for every specialist to report back before replying to the customer.
  - Tell the customer only about actions that were actually taken.
  - Mark the ticket "resolved" only when every request is done. Otherwise escalate it, or ask the customer for what's missing.
  - We removed the wording that discouraged escalation.
- **Billing specialist prompt** (`system-prompt-subagent-billing.txt`):
  - A refund counts only if the refund tool was actually called, and every reported refund must include the refund ID the tool returns.
  - If there's no refund ID, the specialist reports the refund as pending instead of done.

**Proof**
We ran each ticket 5 times on the current model (Sonnet 5):

| | Tickets fully resolved | Cost per ticket |
|---|---|---|
| Original setup | 0 of 5 | $0.13 |
| Original setup on the larger model (Opus 4.8) | 0 of 5 | $0.26 |
| After the coordinator fix | 4 of 5 | $0.18 |
| After both fixes | 5 of 5 | $0.19 |
| After both fixes, plus two tickets we never tuned on | **15 of 15** | **$0.19** |

The two extra tickets cover different problems:
- One needs the technical and billing specialists together.
- One mixes a request the agent can handle with one it must hand to a human.

Both passed every time. So the fix is a general change in behaviour, not something tuned to T-4471.

Cost per ticket went up by about $0.06. That's because the agent now does both halves of a two-part ticket instead of skipping one. It's still below the original setup on the larger model.

**What it would take**
- **Remaining work is small and stays in the instructions.** The coordinator should check proof (such as a refund ID) before promising any action. The tool descriptions should be cleaned up: there are four overlapping customer-lookup tools and several vague ones named "helper," "process" and "get_data."
- **Before trusting it fully, test it on more tickets.** These results come from 3 tickets. A sample of real tickets from the last 3 weeks, especially the ones that went wrong, should be run through the same test.
- **Cost constraint:** stay at about $0.19 per ticket on the current model.

**The objection we'll get**
*"Why not just use a better model?"* We tried it. The larger model, with the original instructions, resolved **0 of 5** tickets at **twice the cost** ($0.26 vs $0.13). It followed the bad instructions just as faithfully and closed the ticket anyway.

With the fixed instructions, the current model resolves **15 of 15** at **$0.19**. That's 27% cheaper than the larger model's failed run. A later larger-model run also scored 5 of 5, but at $0.34 per ticket, about 1.8× the current model's $0.19.

So the technology works, and the instructions were the problem. Paying for a bigger model would have made the failures more expensive without fixing them.
