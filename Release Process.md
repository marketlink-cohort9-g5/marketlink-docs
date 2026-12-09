# MARKETLINK MOBILE APP

## Release Process

Preparation, testing, approval, deployment and rollback

**Version:** 0.2

**Prepared for:** MarketLink Mobile App team

---

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Roles](#2-roles)
3. [Release lifecycle](#3-release-lifecycle)
4. [Release steps](#4-release-steps)
5. [Rollback procedure](#5-rollback-procedure)
6. [Templates](#6-templates)
7. [Sign-off matrix](#7-sign-off-matrix)
8. [Open items](#8-open-items)
9. [Version history](#9-version-history)

---

## 1. Purpose and scope

This document describes how a tested version of the MarketLink mobile app is prepared, tested, approved, deployed, monitored and, if necessary, rolled back.

It covers the mobile app binary and its dependencies on the backend/API. Backend deployment and rollback have their own procedure, owned by the backend team.

## 2. Roles

| Role | Responsibility |
|---|---|
| Project Manager (PM) | Reviews release notes, test results, risks and rollback plan; gives approval |
| Developer / Release owner | Prepares and builds the release, confirms it is deployable, runs deployment and recovery |
| QA / Tester | Executes test plan, reports results and outstanding defects |
| Technical lead | Technical/product approver; owns backend compatibility decisions |

## 3. Release lifecycle

1. Prepare
2. Test / QA (a blocking defect sends the release back to Prepare)
3. Approve
4. Deploy
5. Monitor
6. Rollback or hotfix if a serious issue appears, then return to Prepare with a corrected release

## 4. Release steps

### 4.1 Preparation

- [ ] Agree on release scope: features, fixes and known issues.
- [ ] Confirm all intended work is reviewed and merged into the agreed release branch.
- [ ] Update the app version and build number per the versioning convention.
- [ ] Confirm environment configuration (API base URL, app identifiers, signing credentials) through the approved secure process.
- [ ] Confirm backend/API version and any database or configuration changes are ready and compatible.
- [ ] Prepare release notes (see template).

> **Security:** Never commit secrets, keys or signing credentials to source control.

### 4.2 Testing and quality assurance

**Static checks**

**Device testing:** build and install a release candidate on the supported test devices.

**Critical user journeys**

| Area | Journeys to test |
|---|---|
| Account | Registration with OTP, login, PIN recovery, profile, logout |
| Discovery | Browse, search, price comparison, price per kg |
| Ordering | Cart (single wholesaler), checkout and order placement, MOQ enforcement |
| Order lifecycle | Status updates (Pending, Confirmed, Adjusted, Completed, Expired), accepting/cancelling adjustments, reorder |
| Payment | Pay on pickup, bank transfer, receipt upload, wholesaler confirm/reject (where enabled) |
| Problems | Report a problem with photo, rating after completion |
| Notifications | Delivery and tap behaviour |
| Wholesaler flows | Product edit, bulk price edit, drafts, order confirmation |

**Non-functional checks**

- Offline and low-data behaviour: users must not be able to submit orders or payments while offline; cached prices show a "last updated" time.
- Layout, navigation, permissions (camera/photos, notifications), error handling and performance across the device/OS matrix.

**Defects:** record, assign an owner and retest. Release-blocking defects must be fixed or explicitly accepted by the authorised approver.

### 4.3 Approval

1. QA reports test results and outstanding issues.
2. The developer/release owner confirms the build is deployable and backend services are ready.
3. The PM and any designated technical/product approver review release notes, test results, known risks and the rollback plan.
4. Record the approval in the agreed channel or project record before production deployment.

**Release checklist (go / no-go)**

- [ ] Scope and release notes final
- [ ] Static checks pass
- [ ] Critical journeys pass on test devices
- [ ] No unaccepted release-blocking defects
- [ ] Backend/API compatible and ready
- [ ] Rollback plan reviewed
- [ ] Approval recorded (who, when, where)

### 4.4 Deployment

1. Create the production build using the approved Expo/React Native build and signing workflow.
2. Verify application ID, version/build number, environment configuration and release notes.
3. Submit or distribute via the agreed channel (app store or approved internal testing channel).
4. Use a staged rollout or limited initial distribution where the platform supports it.
5. Announce the release to the team and record the deployed version, date, build identifier and known issues.

### 4.5 Post-release monitoring

Monitor:

- Crashes and failed requests
- Authentication issues (OTP, login, PIN)
- Order submission and order-status processing
- User reports and support questions

Log issues, assess severity, and decide between a hotfix, disabling the affected feature (if a feature control exists) or rollback.

## 5. Rollback procedure

Rollback responds to a production release that causes serious defects, security or privacy concerns, data-integrity problems, or major disruption to core user journeys. The goal is to reduce user impact and restore a stable service.

### 5.1 When to consider rollback

- Users cannot sign in, browse essential catalogue information or place/process orders.
- Data corruption, duplicate or incorrect order processing, or a serious payment/receipt problem.
- A security, privacy or stability issue creates unacceptable risk.
- The issue cannot be safely mitigated with a small, verified hotfix or an approved feature/configuration change.

### 5.2 Immediate response

1. Notify the PM, technical lead and relevant developers/QA.
2. Record the affected version/build, time first observed, affected platforms and symptoms.
3. Assess severity and user impact; preserve logs and evidence without exposing personal or sensitive user data.
4. If a staged rollout is running, pause or halt it where the platform allows.

### 5.3 Choose the recovery action

**Decision guide**

- Cause is the app binary: halt the rollout, re-offer the previous version, or ship a hotfix.
- Cause is the backend or API: use the backend team's rollback procedure.
- Cause is a single feature: if a tested remote disable switch exists, the authorised owner disables it; otherwise treat it as a binary issue.
- Cause is JavaScript-only: if Expo Updates is configured and tested, roll back the update; otherwise treat it as a binary issue.

| Option | Notes |
|---|---|
| App binary | A previous version may be offered again or a faulty rollout halted, subject to store rules. A store-delivered app generally cannot be silently downgraded on devices that already installed the new version; users may need to install an approved update. |
| Backend/API | Backend team follows its own approved rollback; ensure compatibility with app versions already in use. |
| Remote config / feature controls | Use only if a tested disable switch exists; the authorised owner may use it as a temporary mitigation. |
| Over-the-air (Expo Updates / EAS Update) | Use only if the project has configured and tested the update and rollback workflow. Do not assume it is enabled. |

### 5.4 Execute and verify

1. The authorised release/technical owner selects and approves the recovery action.
2. Apply the rollback, rollout pause, backend recovery or feature disablement.
3. Run smoke tests on affected platforms: login, catalogue access, cart, order submission and the affected workflow.
4. Confirm backend services and data are stable and no further harmful requests or processing occur.
5. Communicate status and any required user action to the team and, where appropriate, affected users.

### 5.5 Follow-up

- Document the incident: versions, timeline, decision, action and outcome.
- Identify the root cause and create follow-up tasks.
- Prepare and test a corrected release before resuming normal rollout.
- Obtain required approval before deploying the replacement.

## 6. Templates

### Release notes

```
## MarketLink Mobile vX.Y.Z (build NNN), YYYY-MM-DD

**New:**
-

**Fixed:**
-

**Known issues:**
-

**User action required:** (for example, update the app)

**Backend/API version required:**
```

### Release record

```
Version / build:
Platforms:
Date deployed:
Build identifier:
Approved by / where recorded:
Rollout type: (staged % / full / internal)
Known issues:
```

### Incident report

```
Affected version/build:
Platforms:
First observed (time):
Symptoms:
Severity / user impact:
Decision and approver:
Recovery action:
Verification result:
Root cause:
Follow-up tasks:
```

## 7. Sign-off matrix

| Gate | Responsible | Evidence |
|---|---|---|
| Scope agreed | PM | Release notes |
| Tests passed | QA | Test report |
| Deployable | Developer / release owner | Build record |
| Approved | PM + technical approver | Recorded approval |
| Recovery action approved | Technical / release owner | Incident record |

## 8. Open items

| # | Question | Owner |
|---|---|---|
| 1 | Supported platforms and minimum OS versions (Android minimum; iOS availability) | Developers / QA |
| 2 | Who holds final release approval | PM |
| 3 | Production build and distribution workflow (EAS Build, store submission, other) | Developers |
| 4 | Versioning convention and where release notes/build records live | Developers / PM |
| 5 | Testing ownership, required devices and acceptance criteria | QA |
| 6 | Whether staged rollout, remote feature controls and Expo Updates rollback are configured | Developers |
| 7 | Who owns backend/API rollback and how app/backend compatibility is coordinated | Technical lead |

## 9. Version history

| Version :
| 0.2 
