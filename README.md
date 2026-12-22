# ZeroDrift

Checks drafts against your company's compliance policies when you ask. Each check returns the outcome and next step, then each flagged line with a short quote and the rules it breaks (severity and policy), for example:

```
ZeroDrift: Flagged — fix before sending (3 issues on 2 lines: 2 do not send, 1 caution)
Line 3: "Your investments are guaranteed to outperform the market this year."
  [Do not send] Missing risk disclosure, Performance disclaimer missing (US Securities & Investment Communications)
Line 5: "Let's lock this in before the window closes."
  [Caution] Urgency pressure tactics (US Marketing Channel Mechanics)
```

ZeroDrift validates only; it never rewrites or sends your text. Claude explains each flagged line; it suggests wording only if you ask, and that wording is not checked by ZeroDrift. Requires a ZeroDrift account.

## What gets checked

- **A draft you ask about:** with `/zerodrift:validate` or by asking Claude to check it.
- **Gmail and Slack messages Claude sends for you:** Claude asks first whether to check the message, and checks it only if you say yes.

Nothing is checked or blocked on its own. A check doesn't approve a send, and a message you send while a check can't run (not signed in, ZeroDrift unreachable) goes out unchecked.

## Examples

1. `Check this draft with ZeroDrift: "We guarantee you will earn 20% returns this year with no risk."`
   Returns Flagged, with the line and the rules it breaks.
2. `Is this client email OK to send under our policies? "Thanks for meeting today. I'll send the agenda for our review on Thursday."`
   Returns Passed, or the rules it breaks under your policies.
3. `Check my ZeroDrift connection.`
   Shows whether you're signed in and how many rules are active.

## Setup

1. In Claude Code, run `/plugin`, find **ZeroDrift** in the plugin directory and install it.
2. Run `/mcp`, select **zerodrift**, and sign in to ZeroDrift in the browser. Approve access for your workspace.

Claude Code stores the sign-in in your operating system's secure store and refreshes it. To sign out, use **Clear authentication** in `/mcp`.

## Commands

| Command                       | What it does                                                                    |
| ----------------------------- | ------------------------------------------------------------------------------- |
| `/zerodrift:validate <draft>` | Check a draft now                                                               |
| `/zerodrift:status`           | Confirm you are signed in and show how many rules are active; validates nothing |
| `/mcp`                        | Sign in, sign in again, or sign out                                             |

## Data sent

- **What:** the text you ask to check and, when Claude knows it, the Claude model in use. Recipients and attachments are not sent.
- **When:** only for the checks above. Nothing is sent without your request or your yes.
- **Where:** `https://mcp.zerodrift.ai`, over HTTPS, authenticated with your ZeroDrift sign-in.
- **Who sees it:** ZeroDrift records each check under your user and workspace, and your company sees it in ZeroDrift's Activity page.
- **Training:** your text is not used to train, tune or improve any AI model, ZeroDrift's or its providers'.
- **Other companies:** OpenAI and Anthropic analyze the text in real time as ZeroDrift's sub-processors and don't keep it. The full list is at [trust.zerodrift.ai/subprocessors](https://trust.zerodrift.ai/subprocessors).
- **Retention:** ZeroDrift keeps submitted text for seven days by default, per your ZeroDrift agreement.
- **Returned to Claude:** the outcome and, for each finding, its severity, rule name, policy and the quoted text from your draft. No scores, model reasoning or suggested rewrites.

## Support

[support@zerodrift.ai](mailto:support@zerodrift.ai)
[https://zerodrift.com](https://zerodrift.com)
