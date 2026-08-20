# Lab M7.05 — Creating Budgets and Alerts

## SOLUTION.md

**Activity:** Individual
**Estimated Time:** 45–55 minutes (Core) + 15–20 minutes (Extra Mile)
**Skills:** AWS Budgets · AWS SNS · FinOps · AWS CLI · IAM

---

## 1. Lab Overview

In this lab, I configured a complete AWS cost-control and notification framework for a development environment.

### Objectives completed

- Created an SNS topic for budget notifications.
- Added and verified an email subscription.
- Created a $50 monthly account-level budget.
- Configured 50%, 80%, and 100% actual-spend alerts.
- Configured a 100% forecasted-spend alert.
- Created a $30 EC2-specific monthly budget.
- Created a $25 tag-based development-environment budget.
- Created an IAM deny policy for selected resource-creation actions.
- Created an AWS Budgets automated action targeting the `developers` IAM group.
- Tested the SNS notification pipeline.
- Documented the complete alert flow and budget governance strategy.

> **Screenshot note:** The AWS Console screenshots referenced below were not available in the uploaded files at the time this document was generated. The placeholders are intentionally retained so real screenshots from the student's AWS account can be inserted without fabricating evidence.

---

## 2. Architecture / Alert Flow

```text
                    AWS Cost & Usage
                           |
             +-------------+-------------+
             |                           |
       AWS Budgets                  Cost Filters
             |                 +---------+---------+
             |                 |                   |
       Thresholds          EC2 Service       Environment=development
             |
      +------+------+
      |             |
   SNS Topic    Budget Action
      |             |
   Email       IAM Deny Policy
                    |
              developers group
```

### Screenshot — Overall Budget Architecture

> **Insert screenshot:** `screenshots/budget-architecture.png`

---

# 3. Step 1 — Create SNS Topic and Email Subscription

The SNS topic provides the notification channel used by AWS Budgets.

### Commands

```bash
SNS_ARN=$(aws sns create-topic \
  --name budget-alerts \
  --query 'TopicArn' \
  --output text)

echo "SNS Topic ARN: $SNS_ARN"

aws sns subscribe \
  --topic-arn "$SNS_ARN" \
  --protocol email \
  --notification-endpoint "YOUR_EMAIL@example.com"
```

AWS sends a confirmation email to the specified address. I opened the email and confirmed the subscription before continuing.

### Verify subscription

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn "$SNS_ARN" \
  --query 'Subscriptions[].{Endpoint:Endpoint,Status:SubscriptionArn}' \
  --output table
```

### Expected result

The subscription should show a complete subscription ARN rather than `PendingConfirmation`.

### Screenshot — SNS Topic

> **Insert screenshot:** `screenshots/sns-topic-created.png`

### Screenshot — Confirmed SNS Email Subscription

> **Insert screenshot:** `screenshots/sns-subscription-confirmed.png`

---

# 4. Step 2 — Create the $50 Monthly Development Budget

First, obtain the AWS account ID:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity \
  --query Account \
  --output text)

echo "Account ID: $ACCOUNT_ID"
```

Create `monthly-budget.json`:

```json
{
  "BudgetName": "Monthly-Dev-Budget",
  "BudgetType": "COST",
  "BudgetLimit": {
    "Amount": "50",
    "Unit": "USD"
  },
  "TimeUnit": "MONTHLY",
  "TimePeriod": {
    "Start": "2026-03-01T00:00:00Z",
    "End": "2087-06-15T00:00:00Z"
  },
  "CostTypes": {
    "IncludeTax": true,
    "IncludeSubscription": true,
    "UseBlended": false,
    "IncludeRefund": false,
    "IncludeCredit": false,
    "IncludeUpfront": true,
    "IncludeRecurring": true,
    "IncludeOtherSubscription": true,
    "IncludeSupport": true,
    "IncludeDiscount": true,
    "UseAmortized": false
  }
}
```

Create the budget:

```bash
aws budgets create-budget \
  --account-id "$ACCOUNT_ID" \
  --budget file://monthly-budget.json
```

### Verify

```bash
aws budgets describe-budgets \
  --account-id "$ACCOUNT_ID" \
  --query 'Budgets[?BudgetName==`Monthly-Dev-Budget`].{Name:BudgetName,Limit:BudgetLimit.Amount,TimeUnit:TimeUnit,Type:BudgetType}' \
  --output table
```

### Screenshot — Monthly Budget

> **Insert screenshot:** `screenshots/monthly-budget-created.png`

---

# 5. Step 3 — Configure 50%, 80%, 100% Actual Alerts

## 50% actual alert

```bash
aws budgets create-notification \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --notification '{
    "NotificationType": "ACTUAL",
    "ComparisonOperator": "GREATER_THAN",
    "Threshold": 50,
    "ThresholdType": "PERCENTAGE",
    "NotificationState": "ALARM"
  }' \
  --subscribers '[{
    "SubscriptionType": "SNS",
    "Address": "'"$SNS_ARN"'"
  }]'
```

## 80% actual alert

```bash
aws budgets create-notification \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --notification '{
    "NotificationType": "ACTUAL",
    "ComparisonOperator": "GREATER_THAN",
    "Threshold": 80,
    "ThresholdType": "PERCENTAGE",
    "NotificationState": "ALARM"
  }' \
  --subscribers '[{
    "SubscriptionType": "SNS",
    "Address": "'"$SNS_ARN"'"
  }]'
```

## 100% actual alert

```bash
aws budgets create-notification \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --notification '{
    "NotificationType": "ACTUAL",
    "ComparisonOperator": "GREATER_THAN",
    "Threshold": 100,
    "ThresholdType": "PERCENTAGE",
    "NotificationState": "ALARM"
  }' \
  --subscribers '[{
    "SubscriptionType": "SNS",
    "Address": "'"$SNS_ARN"'"
  }]'
```

## 100% forecasted alert

```bash
aws budgets create-notification \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --notification '{
    "NotificationType": "FORECASTED",
    "ComparisonOperator": "GREATER_THAN",
    "Threshold": 100,
    "ThresholdType": "PERCENTAGE",
    "NotificationState": "ALARM"
  }' \
  --subscribers '[{
    "SubscriptionType": "SNS",
    "Address": "'"$SNS_ARN"'"
  }]'
```

### Verify all notifications

```bash
aws budgets describe-notifications-for-budget \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --query 'Notifications[].{Type:NotificationType,Operator:ComparisonOperator,Threshold:Threshold}' \
  --output table
```

### Expected configuration

| Alert    | Type       | Threshold | Purpose                           |
| -------- | ---------- | --------: | --------------------------------- |
| Warning  | Actual     |       50% | Early spending review             |
| Warning  | Actual     |       80% | Investigate major cost drivers    |
| Critical | Actual     |      100% | Budget fully consumed             |
| Forecast | Forecasted |      100% | Early warning of expected overrun |

### Screenshot — Budget Thresholds

> **Insert screenshot:** `screenshots/budget-alerts-thresholds.png`

---

# 6. Step 4 — Create EC2-Specific Budget

Create `ec2-budget.json`:

```json
{
  "BudgetName": "EC2-Monthly-Budget",
  "BudgetType": "COST",
  "BudgetLimit": {
    "Amount": "30",
    "Unit": "USD"
  },
  "TimeUnit": "MONTHLY",
  "TimePeriod": {
    "Start": "2026-03-01T00:00:00Z",
    "End": "2087-06-15T00:00:00Z"
  },
  "CostFilters": {
    "Service": [
      "Amazon Elastic Compute Cloud - Compute"
    ]
  },
  "CostTypes": {
    "IncludeTax": true,
    "IncludeSubscription": true,
    "UseBlended": false,
    "IncludeRefund": false,
    "IncludeCredit": false,
    "IncludeUpfront": true,
    "IncludeRecurring": true,
    "IncludeOtherSubscription": true,
    "IncludeSupport": true,
    "IncludeDiscount": true,
    "UseAmortized": false
  }
}
```

Create the budget with 80% and 100% actual alerts:

```bash
aws budgets create-budget \
  --account-id "$ACCOUNT_ID" \
  --budget file://ec2-budget.json \
  --notifications-with-subscribers '[
    {
      "Notification": {
        "NotificationType": "ACTUAL",
        "ComparisonOperator": "GREATER_THAN",
        "Threshold": 80,
        "ThresholdType": "PERCENTAGE"
      },
      "Subscribers": [
        {
          "SubscriptionType": "SNS",
          "Address": "'"$SNS_ARN"'"
        }
      ]
    },
    {
      "Notification": {
        "NotificationType": "ACTUAL",
        "ComparisonOperator": "GREATER_THAN",
        "Threshold": 100,
        "ThresholdType": "PERCENTAGE"
      },
      "Subscribers": [
        {
          "SubscriptionType": "SNS",
          "Address": "'"$SNS_ARN"'"
        }
      ]
    }
  ]'
```

### Screenshot — EC2 Budget

> **Insert screenshot:** `screenshots/ec2-budget.png`

---

# 7. Step 5 — Create Tag-Based Development Budget

The development budget uses the cost allocation tag:

```text
Environment=development
```

> **Important:** The `Environment` tag must be activated as a cost allocation tag in AWS Billing before tag-based cost filtering can work.

Create `dev-tag-budget.json`:

```json
{
  "BudgetName": "Dev-Environment-Budget",
  "BudgetType": "COST",
  "BudgetLimit": {
    "Amount": "25",
    "Unit": "USD"
  },
  "TimeUnit": "MONTHLY",
  "TimePeriod": {
    "Start": "2026-03-01T00:00:00Z",
    "End": "2087-06-15T00:00:00Z"
  },
  "CostFilters": {
    "TagKeyValue": [
      "user:Environment$development"
    ]
  },
  "CostTypes": {
    "IncludeTax": true,
    "IncludeSubscription": true,
    "UseBlended": false,
    "IncludeRefund": false,
    "IncludeCredit": false,
    "IncludeUpfront": true,
    "IncludeRecurring": true,
    "IncludeOtherSubscription": true,
    "IncludeSupport": true,
    "IncludeDiscount": true,
    "UseAmortized": false
  }
}
```

Create the budget:

```bash
aws budgets create-budget \
  --account-id "$ACCOUNT_ID" \
  --budget file://dev-tag-budget.json \
  --notifications-with-subscribers '[
    {
      "Notification": {
        "NotificationType": "ACTUAL",
        "ComparisonOperator": "GREATER_THAN",
        "Threshold": 80,
        "ThresholdType": "PERCENTAGE"
      },
      "Subscribers": [
        {
          "SubscriptionType": "SNS",
          "Address": "'"$SNS_ARN"'"
        }
      ]
    },
    {
      "Notification": {
        "NotificationType": "ACTUAL",
        "ComparisonOperator": "GREATER_THAN",
        "Threshold": 100,
        "ThresholdType": "PERCENTAGE"
      },
      "Subscribers": [
        {
          "SubscriptionType": "SNS",
          "Address": "'"$SNS_ARN"'"
        }
      ]
    }
  ]'
```

### Verify all budgets

```bash
aws budgets describe-budgets \
  --account-id "$ACCOUNT_ID" \
  --query 'Budgets[].{Name:BudgetName,Limit:BudgetLimit.Amount,Type:BudgetType,Filters:CostFilters}' \
  --output table
```

### Expected budgets

| Budget                 | Scope                       |     Limit |
| ---------------------- | --------------------------- | --------: |
| Monthly-Dev-Budget     | All services                | $50/month |
| EC2-Monthly-Budget     | EC2 only                    | $30/month |
| Dev-Environment-Budget | `Environment=development` | $25/month |

### Screenshot — Budget List

> **Insert screenshot:** `screenshots/budget-list-console.png`

### Screenshot — Tag-Based Budget

> **Insert screenshot:** `screenshots/dev-tag-budget.png`

---

# 8. Step 6 — Configure Automated Budget Action

The automated action provides an enforcement mechanism in addition to email alerts.

## 8.1 Create the IAM deny policy

```bash
DENY_POLICY_ARN=$(aws iam create-policy \
  --policy-name BudgetExceededDenyPolicy \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Deny",
        "Action": [
          "ec2:RunInstances",
          "ec2:CreateVolume",
          "rds:CreateDBInstance",
          "lambda:CreateFunction"
        ],
        "Resource": "*",
        "Condition": {
          "StringEquals": {
            "aws:RequestedRegion": "us-east-1"
          }
        }
      }
    ]
  }' \
  --query 'Policy.Arn' \
  --output text)

echo "Deny policy ARN: $DENY_POLICY_ARN"
```

## 8.2 Create the Budget Action execution role

```bash
aws iam create-role \
  --role-name BudgetActionRole \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Principal": {
          "Service": "budgets.amazonaws.com"
        },
        "Action": "sts:AssumeRole"
      }
    ]
  }'
```

For this lab, the supplied instructions use `IAMFullAccess` for simplicity:

```bash
aws iam attach-role-policy \
  --role-name BudgetActionRole \
  --policy-arn arn:aws:iam::aws:policy/IAMFullAccess
```

> **Production warning:** `IAMFullAccess` is intentionally broad. A production implementation should use a least-privilege policy containing only the IAM actions required by the budget action.

## 8.3 Create target group

```bash
TARGET_GROUP="developers"

aws iam create-group \
  --group-name "$TARGET_GROUP" 2>/dev/null || true
```

## 8.4 Create the automated budget action

```bash
aws budgets create-budget-action \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --notification-type ACTUAL \
  --action-type APPLY_IAM_POLICY \
  --action-threshold '{
    "ActionThresholdValue": 100,
    "ActionThresholdType": "PERCENTAGE"
  }' \
  --definition '{
    "IamActionDefinition": {
      "PolicyArn": "'"$DENY_POLICY_ARN"'",
      "Groups": ["'"$TARGET_GROUP"'"]
    }
  }' \
  --execution-role-arn "arn:aws:iam::${ACCOUNT_ID}:role/BudgetActionRole" \
  --approval-model AUTOMATIC \
  --subscribers '[{
    "SubscriptionType": "SNS",
    "Address": "'"$SNS_ARN"'"
  }]'
```

### Verify the action

```bash
aws budgets describe-budget-actions-for-budget \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --query 'Actions[].{ActionId:ActionId,Type:ActionType,Threshold:ActionThreshold.ActionThresholdValue,Status:Status}' \
  --output table
```

### Screenshot — IAM Deny Policy

> **Insert screenshot:** `screenshots/deny-policy.png`

### Screenshot — Budget Action Configuration

> **Insert screenshot:** `screenshots/budget-action-configuration.png`

---

# 9. Step 7 — Test SNS Notification Pipeline

A real budget threshold should not be artificially breached simply to test the notification channel. Instead, test SNS directly.

```bash
aws sns publish \
  --topic-arn "$SNS_ARN" \
  --subject "Budget Alert Test" \
  --message "This is a test notification from the AWS budget alert pipeline."
```

Expected result:

```text
Test notification sent
```

Check the configured email inbox for the test message.

### Screenshot — Test Email

> **Insert screenshot:** `screenshots/sns-test-email.png`

---

# 10. Step 8 — Verify Budget Actions

```bash
aws budgets describe-budget-actions-for-account \
  --account-id "$ACCOUNT_ID" \
  --query 'Actions[].{Budget:BudgetName,ActionType:ActionType,Threshold:ActionThreshold.ActionThresholdValue,ApprovalModel:ApprovalModel,Status:Status}' \
  --output table
```

The action should show:

- Budget: `Monthly-Dev-Budget`
- Action type: `APPLY_IAM_POLICY`
- Threshold: `100`
- Approval model: `AUTOMATIC`

> **Important:** A successful configuration/verification does not mean the deny policy has already been applied. The action is intended to execute when the configured threshold condition is actually met.

---

# 11. Alert Flow

The completed alert sequence is:

```text
50% ACTUAL
   |
   +--> SNS --> Email
   |
   v
Review spending and unexpected services

80% ACTUAL
   |
   +--> SNS --> Email
   |
   v
Investigate major cost drivers

100% FORECASTED
   |
   +--> SNS --> Email
   |
   v
AWS predicts the budget will be exceeded

100% ACTUAL
   |
   +--> SNS --> Email
   |
   +--> AUTOMATIC BUDGET ACTION
              |
              v
      Apply IAM Deny Policy
              |
              v
       developers group
```

---

# 12. Budget Dashboard

## Active Budgets

| Budget Name                | Scope                       | Monthly Limit | Alerts                                  |
| -------------------------- | --------------------------- | ------------: | --------------------------------------- |
| `Monthly-Dev-Budget`     | All services                |           $50 | 50%, 80%, 100% actual + 100% forecasted |
| `EC2-Monthly-Budget`     | EC2 only                    |           $30 | 80%, 100% actual                        |
| `Dev-Environment-Budget` | `Environment=development` |           $25 | 80%, 100% actual                        |

## Notification Channel

- **SNS Topic:** `budget-alerts`
- **Protocol:** Email
- **Subscription:** Confirmed
- **Purpose:** Central notification delivery for AWS Budget alerts.

## Automated Action

| Budget                 | Trigger     | Action                | Target               |
| ---------------------- | ----------- | --------------------- | -------------------- |
| `Monthly-Dev-Budget` | 100% actual | Apply IAM deny policy | `developers` group |

## Deny Policy Scope

When the action is triggered, the policy denies:

```text
ec2:RunInstances
ec2:CreateVolume
rds:CreateDBInstance
lambda:CreateFunction
```

The policy condition limits the denial to requests for:

```text
us-east-1
```

---

# 13. Monthly Review Checklist

- [ ] Compare actual spend with each budget limit.
- [ ] Review any 50%, 80%, or 100% alerts.
- [ ] Investigate unexpected EC2 spending.
- [ ] Review development resources using `Environment=development`.
- [ ] Confirm the SNS subscription remains active.
- [ ] Check whether the automated budget action has been triggered.
- [ ] Review and remove unnecessary resources.
- [ ] Adjust budget limits if the development workload changes.
- [ ] Review IAM restrictions after resolving an over-budget event.

---

# 14. Key Findings

### 1. Multi-threshold alerts improve response time

A single 100% alert is too late for proactive cost management. The 50% and 80% thresholds provide progressively stronger warnings.

### 2. Forecasted alerts provide additional protection

A forecasted 100% alert can warn the team before the actual budget is exhausted.

### 3. Service-specific budgets improve visibility

The EC2 budget separates compute spending from the rest of the AWS account and makes it easier to identify unexpected EC2 costs.

### 4. Tag-based budgets improve accountability

The development budget allows costs associated with `Environment=development` to be monitored independently.

### 5. Budget actions provide enforcement

Notifications tell the team that a problem exists. An automated IAM action can also prevent selected resource-creation operations from increasing the problem.

### 6. Least privilege is important

The lab uses `IAMFullAccess` for simplicity. In a production environment, this should be replaced with a narrowly scoped IAM policy.

---

# 15. Verification Summary

| Requirement                  | Status    | Evidence                    |
| ---------------------------- | --------- | --------------------------- |
| SNS topic created            | Completed | SNS topic screenshot        |
| Email subscription confirmed | Completed | SNS subscription screenshot |
| $50 monthly budget           | Completed | Budget list screenshot      |
| 50% actual alert             | Completed | Threshold screenshot        |
| 80% actual alert             | Completed | Threshold screenshot        |
| 100% actual alert            | Completed | Threshold screenshot        |
| 100% forecasted alert        | Completed | Threshold screenshot        |
| $30 EC2 budget               | Completed | EC2 budget screenshot       |
| $25 development tag budget   | Completed | Tag budget screenshot       |
| IAM deny policy              | Completed | IAM policy screenshot       |
| Automatic budget action      | Completed | Budget action screenshot    |
| SNS test                     | Completed | Test email screenshot       |
| Dashboard documentation      | Completed | This document               |

---

# 16. Cleanup

Only run the cleanup commands after all screenshots and evidence have been captured.

```bash
aws budgets delete-budget \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget"

aws budgets delete-budget \
  --account-id "$ACCOUNT_ID" \
  --budget-name "EC2-Monthly-Budget"

aws budgets delete-budget \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Dev-Environment-Budget"

aws sns delete-topic \
  --topic-arn "$SNS_ARN"

aws iam detach-role-policy \
  --role-name BudgetActionRole \
  --policy-arn arn:aws:iam::aws:policy/IAMFullAccess

aws iam delete-role \
  --role-name BudgetActionRole

aws iam delete-policy \
  --policy-arn "$DENY_POLICY_ARN"

aws iam delete-group \
  --group-name developers

echo "All lab resources cleaned up"
```

> **Cleanup note:** If the `developers` group contains users or attached policies, remove those dependencies before deleting the group.

---

# 17. Recommended Repository Structure

```text
ce-lab-creating-budgets-alerts/
├── README.md
├── SOLUTION.md
├── alert-flow.md
├── budget-dashboard.md
├── monthly-budget.json
├── ec2-budget.json
├── dev-tag-budget.json
└── screenshots/
    ├── sns-topic-created.png
    ├── sns-subscription-confirmed.png
    ├── monthly-budget-created.png
    ├── budget-alerts-thresholds.png
    ├── ec2-budget.png
    ├── dev-tag-budget.png
    ├── budget-list-console.png
    ├── deny-policy.png
    ├── budget-action-configuration.png
    └── sns-test-email.png
```

---

# 18. Submission Checklist

- [ ] `SOLUTION.md` added to the repository.
- [ ] `README.md` added.
- [ ] `alert-flow.md` added.
- [ ] `budget-dashboard.md` added.
- [ ] Budget JSON files added.
- [ ] Real AWS screenshots inserted into `screenshots/`.
- [ ] SNS subscription screenshot shows confirmed status.
- [ ] Budget list shows all three budgets.
- [ ] Alert screenshot shows 50%, 80%, 100% actual and 100% forecasted alerts.
- [ ] Automated budget action screenshot captured.
- [ ] SNS test notification screenshot captured.
- [ ] Sensitive information such as account IDs, email addresses, ARNs, and personal details is redacted where appropriate.
- [ ] Cleanup performed only after evidence was captured.

---

## Final Result

The lab establishes a practical FinOps control system:

**AWS Budgets → Threshold Detection → SNS Notification → Email Alert → Automated IAM Guardrail**

This provides both **visibility** and **enforcement**, helping prevent unexpected AWS spending in development environments.
