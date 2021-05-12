Welcome to the ItFinanceApi wiki!

# Usage
Create the API obj and do login
```python
from it_finance_api import ItFinanceApi

api = ItFinanceApi()
```
parameters:
- `base_uri='https://api.itfinance.it/'` the base endpoint to call, for example a test endpoint
- `raise_exception=True,'` if the exeptions should be raised or just ignored
- `fiscal_code_user=None'` the fiscal code of the user, as string

## Do login
``````python
USERNAME = ''
PASSWORD = ''
api.login(USERNAME, PASSWORD)
``````

## use endpoints
```python
from it_finance_api.models import CreditScoreDetailData

res: CreditScoreDetailData  = api.get_score_companies_detail('02162745')
print(res)
```