### Init client instance

```
client = EbanqApi::Client.new
```

### Get report All Accounts Transactions

```
client.reports.all_accounts_transactions(page: 1, per_page: 'all', sort: 'amount', user_name: 'John')
```

### Get report All Accounts Balances
```
client.reports.all_accounts_balances(page: 1, sort: 'amount')
```

### Specific Account Statement
```
client.reports.specific_account_statement(1, page: 1, per_page: 'all', sort: 'amount', order: 'desc')
```
