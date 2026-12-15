---
title: "Student evidence still required"
weight: 3
date: 2026-10-21
---

> **October–November 2026 notes.** See the [final submission page]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) for the current package. The [24-week worklog]({{< relref "/1-Worklog" >}}), [three published posts]({{< relref "/3-BlogsPosted" >}}) and [Workshop evidence]({{< relref "/5-Workshop/5.8-Evidence" >}}) have their own updated pages.

### Notes from the earlier review

<!-- policy-assistant-managed:begin -->
## Primary application — documentation update, 6 November 2026

**Primary application model:** Global Claude Haiku 5.5. The application ranks extracted PDF and policy text by keywords. Dated verification reports record their respective releases. [Model cutover evidence](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/haiku55-migration.md).

**[Submission pack]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}})**

**The primary application is [Policy Assistant](https://djreo5eptvwk5.cloudfront.net/). October sections below describe another historical test environment.**

- Read the [current proposal]({{< relref "/2-Proposal/CurrentSolution" >}}) for the problem, scope, architecture inputs for the student's diagram, delivery plan, COST inputs and risks. The [primary release guide]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) retains features and evidence from successive releases.
- Implemented: public signup, private PDFs/text/OCR, cited answers, history, policy drafts/publication/effective dates, shop configuration, aggregate feedback and consented support. [Support collaboration]({{< relref "/5-Workshop/5.7-PolicyAssistant/SupportTeam" >}}) adds claims, handovers and internal notes; it does not create a restricted staff role or access to customers' private PDFs.
- Latest recorded runtime snapshot: **322 Python passes, 11 live skips; 67 frontend passes; 20 HTTP checks passed**, three QA identities and the test ticket cleaned. Forty frontend files and six Lambda hashes matched. The 5 November UTC timestamp corresponds to 6 November in Vietnam; this is not a new run whenever the page is read. No model/PDF/OCR/email calls in that HTTP run. [Report](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/support-team-verification.md), [application CI](https://github.com/HuynhHao080/aws-policy-assistant/actions/runs/42072920395).
- Shop content remains **DEMO**. Approved real policies and scoped browser/accuracy/load/restore/email checks remain pending. The USD 50 budget only alerts; the USD 6.63 estimate/USD 20 budget below belong to an older environment and do not price the current application.
- Actually published blogs, office/event evidence, a student-drawn diagram, Pricing Calculator and video remain personal deliverables. Draft articles are not published posts. Do not invent internship dates, daily activities, photographs or grades.

AI-assisted material requires student review, execution and explanation. DOM checks are not visual browser acceptance; artifacts/CI do not establish accuracy or SLA. Preserve previous failures, passes and images with their original environment.

### Historical material below
<!-- policy-assistant-managed:end -->

# Submission gates — no invented evidence

No office attendance or event participation was independently verified in this development session. This does not assert that the student did not attend; it means evidence is still required. Bonus also depends on attitude, attendance and workshop quality; code changes cannot guarantee it.

| Requirement | Student must supply | Current status |
|---|---|---|
| Personal information | Keep profile/contact/photos under D17; verify accuracy and rights for other people's images | Owner approved personal-data publication; unsupported remaining claims stay PENDING |
| Assessed 12 weeks | Exact start/end, reconcile with profile's July–December range and 25 source weeks | Pending |
| Daily log | For each actual day: activity, result, dated commit/lab/notes reference, pending work | Historical rows preserved; unverified |
| Three blogs | Review project drafts, personally publish if appropriate, attach three distinct real URLs/dates | Three EN/VI drafts ready; publication pending |
| Student architecture | Own editable diagram using official icons, source/date, explain each choice | Worksheet ready; own drawing pending |
| AWS product demo | [Test frontend](https://d3ataim7dfsl7t.cloudfront.net/) and sanitized AWS evidence | B4 19 PASS; historical B5 FAIL; B5-R7 10 PASS; D15 CI 19/19 steps PASS; not production-ready |
| Self-evaluation | Confirm/replace template ratings and describe own understanding and contributions | Draft only |
| Sharing and feedback | Describe genuine experience; confirm/remove mentor, benefits and collaboration claims | Existing template not verified |

## Office ledger — at least 10 genuine sessions

For each row record real date, location, activity, original check-in/photo/organizer record reference and permission to publish. Leave missing fields blank. Do not manufacture dates or reuse event images as office proof without context.

| Session | Actual date/location | Original evidence/reference | Verified by student |
|---|---|---|---|
| 1 | Pending | Pending | No |
| 2 | Pending | Pending | No |
| 3 | Pending | Pending | No |
| 4 | Pending | Pending | No |
| 5 | Pending | Pending | No |
| 6 | Pending | Pending | No |
| 7 | Pending | Pending | No |
| 8 | Pending | Pending | No |
| 9 | Pending | Pending | No |
| 10 | Pending | Pending | No |

## Event ledger — at least 3 genuine events

| Event | Actual name/date | Original face-visible check-in + event source | Student takeaway |
|---|---|---|---|
| 1 | Pending | Pending | Pending |
| 2 | Pending | Pending | Pending |
| 3 | Pending | Pending | Pending |

Existing two event pages/images are preserved but not counted automatically. Add captions, real dates and your identifiable check-in, with permission for other faces in published photos. No third participation or photo was invented.

## Scoring risks

Missing blogs OR daily worklog can zero Worklog. Missing architecture OR Proposal/Workshop presentation can zero Workshop. No real running product can zero Demo. Missing COST can zero presentation. An entirely AI-generated diagram cannot substitute for student architecture. This site includes a dated cost model and reproducible workshop, but student-evidence and production/operational gates remain open; the scoped AWS demo has passed.

## D17 reconciliation

The legacy identity was disabled/globally signed out; sanitized application history is published and the CI fix passed. Do not repeat approved AWS tests merely to fill this ledger. Owner contact/photo publication is approved; that is not blanket permission for other people's private information. Unsupported office/event/blog/architecture ledger items remain PENDING. AWS test cleanup and the environment end date remain unapproved.

Group event photos and older lab illustrations are preserved under D17. They do not automatically prove current-period attendance/work; the owner should verify provenance, other people's publication rights and account identifiers that are not theirs before publication. No image was automatically removed or blurred.
