---
title: "Week 20 Worklog"
menuTitle: "Week 20 Worklog"
date: 2026-11-15
weight: 20
chapter: false
pre: " <b> 1.20. </b> "
---

## Weekly objectives {#week-20-objectives}

- Review policy restoration, support requests, and follow-up questions before handover.
- Record local test results and the checks that still need AWS verification.

## Work during the week {#tasks-for-the-week}

| Day | **Activity** | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Wed | **Review navigation and conversation history** <br> - Trace the layout changes, saved conversation lookup and source navigation together. | [11/11/2026](#wednesday-11112026) | 11/11/2026 | [Related commit](https://github.com/HuynhHao080/aws-policy-assistant/commit/e079857294ebc079fc1b6a024be230bed915cad0) |
| Thu | **Restoring a previous publication for review** <br> - Open Previous publication in the admin editor and restore the content as a draft. <br> - The current publication remains available to customers until an administrator publishes a replacement. <br><br> **Support requests and answer history** <br> - Review filters for open requests or requests with a staff reply. Staff can prioritize the longest-waiting requests among the loaded pages. <br> - Review follow-up questions from history, checking excerpts, downloading a TXT answer, and previewing a support draft before sending. <br><br> **Test results and handover notes** <br> - Record 341 passing Python tests and 86 passing frontend tests locally. Eleven live tests were skipped in this run. <br> - List the remaining AWS checks for model responses, recovery email, and operational alerts. | [12/11/2026](#thursday-12112026) | 12/11/2026 | [Release and handover record]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) |

## Weekly results {#week-20-achievements}

- Reviewed restoring a previous policy version as a draft and reopening citations from conversation history.
- The weekly record logs 341 local Python passes and 86 local frontend passes. Model, recovery email and alert behavior needed separate AWS evidence.

[Restore and support records]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}})

### Daily notes

#### Wednesday (11/11/2026)

**Review navigation and conversation history.** The 11 November changes updated small-screen navigation and added searchable conversation history. I laid out a path from history to the right conversation and then to its citation. That gives me a way to check navigation and saved state even when the answer came from an earlier session.

[Related commit](https://github.com/HuynhHao080/aws-policy-assistant/commit/e079857294ebc079fc1b6a024be230bed915cad0)

#### Thursday (12/11/2026)

- Review restoring the previous publication as a draft for review before publishing it again.
- Check support request filters, follow-up questions, source excerpts, and TXT downloads.
- Record 341 Python and 86 frontend passes locally plus remaining AWS checks for model responses, recovery email, and alerts.

### Practice notes

#### Example of restoring an older policy version

Suppose the administrator brings an older version back for editing. Check that the draft contains the selected version and that customers still see the currently published policy until a new publication occurs. For support, record whether a check covers filtering a request, opening an excerpt or exporting TXT. Email and alerts require their own evidence.

#### Connect saved answers to their source pages {#connect-saved-answers-to-their-source-pages}

From history I would reopen an answer and check the citation's filename and page. If access to the source has since changed, the interface should explain why the citation cannot be opened without displaying the restricted content.

{{< worklog-navigation >}}
