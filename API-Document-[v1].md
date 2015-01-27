# デフォルトAPI routing一覧  
-----

## default environment
|key|value|
|:--------:|:--------|
| :format | "json" | 
| :domain | set you |
| :port | set you |
| :root | (:domain):(:port) |
-----
| Method | URI | description |
|:--------:|:--------|:--------|
|GET| (:root)/api/v1/login(.:format)| ログインに必要な情報を返却 |
|POST| (:root)/api/v1/login/call_back(.:format)| 外部ログインサービスからのコールバック |
|GET| (:root)/api/v1/request_types(.:format)| 各種申請の一覧を返却 |
|GET| (:root)/api/v1/request_types/sample_request(.:format)| sample申請の一覧を取得 |
|GET| (:root)/api/v1/request_types/sample_request/:id(.:format)| id番目のsample申請を取得 |
|GET| (:root)/api/v1/request_types/sample_request.form(.:format)| sample申請用のフォームフォーマットを取得 |
|GET| (:root)/api/v1/dash_board(.:format)| DASHBOARD |
|GET| (:root)/api/v1/projects(.:format)||
|GET| (:root)/api/v1/projects/:id(.:format)||
|POST| (:root)/api/v1/projects(.:format)||
|GET| (:root)/api/v1/bureaus(.:format)||
|GET| (:root)/api/v1/bureaus/:id(.:format)||
|POST| (:root)/api/v1/bureaus(.:format)||
|GET| (:root)/api/v1/accounts(.:format)||
|GET| (:root)/api/v1/accounts/:id(.:format)||
|GET| (:root)/api/v1/personas(.:format)||
|GET| (:root)/api/v1/personas/:id(.:format)||