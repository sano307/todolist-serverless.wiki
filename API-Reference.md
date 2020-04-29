| Name | Path | HTTP Verb | Purpose |
| --- | --- | --- | --- |
| Registration | /signup | POST | ユーザー作成 |
| Confirmation | /confirm_signup | POST | ユーザー確認 |
| Authentication | /auth | POST | ユーザー認証 |
| Create | /todolists | POST | 特定な TODO 登録 |
| Index | /todolists | GET | 全ての TODO 検索 |
| Show | /todolists/:todoId | GET | 特定な TODO 検索 |
| Update | /todolists/:todoId | PATCH | 特定な TODO 更新 |
| Destroy | /todolists/:todoId | DELETE | 特定な TODO 削除 |

## Cognito クライアント登録

- Cognito →　ユーザープールの管理　→　ユーザープール　→　クライアント　→　アプリクライアントの追加
  - 「アプリクライアント名」は適当に設定してください。
  - 「クライアントシークレットを生成」はチェックしないでください。
  - 「認証フローの設定」は全てチェックしてください。
  - 「ユーザー存在エラーを防ぐ」は有効のままで問題ないです。

- クライアントIDを環境変数に登録してください。

```shell
export CLIENT_ID=5ma31tppl2v2641mlp9q2jsa6q
```

## Registration

```shell
curl -H "Client-ID: ${CLIENT_ID}" \
-d '{"email":"your@email.com","password":"Abcd2020!!"}' \
-X POST https://xxxxxxxxxx.execute-api.ap-northeast-1.amazonaws.com/prod/signup
```

- Response
  - Code: 200

## Confirmation

- `code` は記載したメールに送信されます。
  - メール名は `Verify your new account` です。

```shell
curl -H "Client-ID: ${CLIENT_ID}" \
-d '{"email":"your@email","code":"000000"}' \
-X POST https://xxxxxxxxxx.execute-api.ap-northeast-1.amazonaws.com/prod/confirm_signup
```

- Response
  - Code: 200

## Authentication

```shell
curl -H "Client-ID: ${CLIENT_ID}" \
-d '{"email":"your@email.com","password":"Abcd2020!!"}' \
-X POST https://xxxxxxxxxx.execute-api.ap-northeast-1.amazonaws.com/prod/auth
```

- Response

```json
{
  "idToken": "yyyyyyyyyy"
}
```

- 環境変数に登録してください。

```shell
export ID_TOKEN=yyyyyyyyyy
```

## Create

- Request

```shell
curl -H "Authorization: ${ID_TOKEN}" \
-d '{"title":"fitness", "content":"back/leg"}' \
-X POST https://xxxxxxxxxx.execute-api.ap-northeast-1.amazonaws.com/prod/todolists
```

- Response
  - Code: 201

## Index

- Request

```shell
curl -H "Authorization: ${ID_TOKEN}" \
-X GET 'https://xxxxxxxxxx.execute-api.ap-northeast-1.amazonaws.com/prod/todolists'
```

- Response
  - Code: 200

```json
[
  {
    "content": "back/leg",
    "createdAt": 1587397379313,
    "todoId": "19858032-a05a-4951-aea4-f38d5d752997",
    "userId": "6dd25aab-62da-4e8a-a617-a393358a6a9d",
    "updatedAt": 1587397379313,
    "title": "fitness"
  }
]
```

## Show

- Request

```shell
curl -H "Authorization: ${ID_TOKEN}" \
-X GET 'https://xxxxxxxxxx.execute-api.ap-northeast-1.amazonaws.com/prod/todolists/19858032-a05a-4951-aea4-f38d5d752997'
```

- Response
  - Code: 200

```json
{
  "content": "back/leg",
  "createdAt": 1587397379313,
  "todoId": "19858032-a05a-4951-aea4-f38d5d752997",
  "userId": "6dd25aab-62da-4e8a-a617-a393358a6a9d",
  "updatedAt": 1587397379313,
  "title": "fitness"
}
```

## Update

- Request

```shell
curl -H "Authorization: ${ID_TOKEN}" \
-d '{"content":"chest/shoulder"}' \
-X PATCH 'https://xxxxxxxxxx.execute-api.ap-northeast-1.amazonaws.com/prod/todolists/19858032-a05a-4951-aea4-f38d5d752997'
```

- Response
  - Code: 204

## Destroy

- Request

```shell
curl -H "Authorization: ${ID_TOKEN}" \
-X DELETE 'https://xxxxxxxxxx.execute-api.ap-northeast-1.amazonaws.com/prod/todolists/19858032-a05a-4951-aea4-f38d5d752997'
```

- Response
  - Code: 200