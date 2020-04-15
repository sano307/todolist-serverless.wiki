# User Pools

会員登録とログインを管理

## Reference

https://docs.aws.amazon.com/cdk/api/latest/docs/aws-cognito-readme.html

## Features

- Sign Up
  - 管理者からの会員登録
  - 自らの会員登録

- Sing In
  - 様々な識別子を通してログインが可能
    - username, email, phone, preferredUsername

- Attributes
  - 格納される要素。カスタム要素も可能

- Security
  - SMS で色んな行動を遂行するための権限

- Multi-factor Anthentication
  - セキュリティを強化
    - OTP
    - カスタムパスワードルール

- Emails
  - 固定送信先を登録

- Lambda Triggers
  - 会員登録とログインなどの行動を Lambda と一緒に動作させる設定

- Importing User Pools
  - 事前に生成されているユーザープールをインサート

- App Clients
  - 認証されていない API を呼び出す
    - Secure Remote Password
    - OAuth 2.0 framework