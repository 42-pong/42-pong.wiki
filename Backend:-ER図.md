## Account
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

users ||--|| players: "1対1"
players ||--o{ matches-tmp: "1対多"
users ||--|| oauth2: "1対1"
oauth2 ||--|| forty-two_tokens: "1対1"
users ||--o{ friendships: "1対多"
users ||--o{ block_relationships: "1対多"
```

## Game
```mermaid
erDiagram
		%% R = リソースエンティティ
		%% E = イベントエンティティ
		"R: users" {
        int id PK "ユーザーID"
    }

		"R: players" {
	    int id PK "プレイヤーID"
	    int user_id FK "ユーザーID"
	    string display_name "表示名"
	    string avator_path "アバター画像PATH"
	    datetime created_at "プレイヤー作成日時"
	    datetime updated_at "プレイヤー更新日時"
		}

		%% rankingはround1で負けたら同率4位（ラウンドが増えたときは2^nの値になる想定です。）
		%% トーナメント優勝回数を取得する場合は、ranking=1のレコードの数を取得してください。
    "E: tournament_participations" {
		    int id PK "識別子"
		    int player_id FK "プレーヤーID"
		    int tournament_id FK "トーナメントID"
		    str participation_name "参加名"
		    int ranking "最終的なランキング"
		    datetime created_at "作成日時"
		    datetime updated_at "更新日時"
    }

		 %% status: cannceledはin_progressに行く前に終了した場合
		 %% tournamentに優勝者を持たせると拡張性があまりないと思ったので、tournaent_participationsからrankingが1のものを取り出すようにします。
    "E: tournaments" {
        int id PK "識別子"
        enum status "トーナメントの状態　not_stated | on_going | completed | canceled"
        date created_at "トーナメント作成日時"
        date updated_at "トーナメント更新日時"
    }

    "E: rounds" {
        int id PK "識別子"
        int tournament_id FK "トーナメントのID"
        int round_number "トーナメント内でのラウンドの順番"
        enum status "ラウンドの状態　not_started | on_going | completed | canceled"
        date created_at "トーナメント作成日時"
        date updated_at "トーナメント更新日時"
    }

    "E: matches" {
        int id PK "試合ID"
        int round_id FK "ラウンドID"
        enum status "マッチの状態　not_started | on_going | completed | canceled"
        date created_at "マッチ作成日時"
        date updated_at "マッチ更新日時"
    }

　　%% 勝ち負けの数をとる場合は、紐づくmatchのstatusがcompletedの時だけを計算に入れてください。
    "E: player_match_participations" {
        int id PK "識別子"
        int match_id FK "試合のID"
        int player_id FK "プレーヤーのID"
        string team "チームの番号 1 | 2"
        bool is_win "勝利したかどうか"
        date created_at "マッチ参加作成日時"
    }
    
    "E: scores" {
		    int id PK "得点ID"
		    int match_patrticipation_id FK "MatchParticipationのID"
		    int created_at "得点時の日時"
		    int pos_x "ゴール時のボールのx座標"
		    int pos_y "ゴール時のボールのy座標"
    }
    

		"R: users" ||--|| "R: players" : "1対1"
    "R: players" ||--o{ "E: tournament_participations" : "1対多"
    "E: tournament_participations" }|--|| "E: tournaments" : "多対1"
    "E: tournaments"  ||--o{ "E: rounds": "1対多"
    "E: rounds" ||--|{ "E: matches" : "1対多"
    
    
    "E: matches" ||--|{ "E: player_match_participations" : "1対多"
    "R: players" ||--o{ "E: player_match_participations" : "1対多"
    "E: player_match_participations" ||--|{ "E: scores" : "1対多"
    
    %%{init: {
	    "theme": "neutral",
	    "themeCSS": [
			    "[id^=entity-E] .er.entityBox { fill: #ffbf00; }",
			    "[id^=entity-R] .er.entityBox { fill: #bfff; }"
	    ]
    }}%%
```
