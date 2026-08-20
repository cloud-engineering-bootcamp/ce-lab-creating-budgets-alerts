aws budgets delete-budget \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget"
 
aws budgets delete-budget \
  --account-id "$ACCOUNT_ID" \
  --budget-name "EC2-Monthly-Budget"
 
aws budgets delete-budget \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Dev-Environment-Budget"
 
aws sns delete-topic --topic-arn "$SNS_ARN"
 
aws iam detach-role-policy \
  --role-name BudgetActionRole \
  --policy-arn arn:aws:iam::aws:policy/IAMFullAccess
aws iam delete-role --role-name BudgetActionRole
aws iam delete-policy --policy-arn "$DENY_POLICY_ARN"
aws iam delete-group --group-name developers
 
echo "All lab resources cleaned up"