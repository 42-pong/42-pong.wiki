```mermaid
erDiagram
users {
    int id PK "ユーザーID"
    string username "ユーザー名"
    string email "メールアドレス"
    string password "パスワード"
    datetime created_at "ユーザー作成日時"
    datetime updated_at "ユーザー更新日時"
}

oauth2 {
    int id PK "認証ID"
    int user_id FK "ユーザーID"
    string provider "プロバイダ名（例: 42, Goole）"
    string provider_id "プロバイダーID(リソースサーバーから提供されるユーザーID）"
    datetime created_at "アカウント作成日時"
    datetime updated_at "アカウント更新日時"
}

forty-two_tokens {
    int id PK "アクセストークンID"
    int oauth2_user_id FK "認証ユーザーID"
　　string access_token "アクセストークン" 
　　string token_type "トークンタイプ"
　　datetime access_token_expiry "アクセストークンの有効期限" 
　　string refresh_token "リフレッシュトークン" 
　　datetime refresh_token_expiry "リフレッシュトークンの有効期限" 
　　string scope "アクセス範囲" 
　　datetime created_at "トークン作成日時" 
　　datetime updated_at "トークン更新日時"
}

players {
    int id PK "プレイヤーID"
    int user_id FK "ユーザーID"
    string display_name "表示名"
    string avator_path "アバター画像PATH"
    datetime created_at "アカウント作成日時"
    datetime updated_at "アカウント更新日時"
}

friendships {
    int id PK "フレンド関係ID"
    int user_id FK "フレンド追加をしたユーザーID"
    int friend_user_id FK "フレンド追加をされた他ユーザーID"
    datetime created_at "フレンド関係作成日時"
    datetime updated_at "フレンド関係更新日時"
}

block_relationships {
    int id PK "ブロック関係ID"
    int user_id FK "ブロックしたユーザーID"
    int blocked_user_id FK "ブロックされた他ユーザーID"
    datetime created_at "ブロック関係作成日時"
    datetime updated_at "ブロック関係更新日時"
}

matches-tmp {
    int id PK "マッチID"
    int player_id "プレイヤーのID"
}

temporary_users {
    int id PK "一時ユーザーID"
    string email "メールアドレス"
    string password "パスワード"
}

otps {
    int id PK "OTP ID"
    string otp_code "ワンタイムパスワード"
    datetime created_at "作成日時"
    int temp_user_id FK "一時ユーザーのID"
}

users ||--|| players: "1対1"
players ||--o{ matches-tmp: "1対多"
users ||--|| oauth2: "1対1"
oauth2 ||--|| forty-two_tokens: "1対1"
users ||--o{ friendships: "1対多"
users ||--o{ block_relationships: "1対多"
temporary_users ||--|| otps: "1対1"
```
