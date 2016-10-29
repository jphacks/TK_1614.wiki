## 新規登録する (/user/add)

* 認証: 不要

### リクエスト

```
POST /user/add
Content-Type: application/json

{}
```

### レスポンス

```json
{
  "user": {
    "user_id": 35,
    "access_token": "bf4ba0b068e40fa403089b68876a5ead752f886e",
    "family_id": 33
  },
  "family": {
    "family_id": 33,
    "token": "c3b08b16a5efee8ae92fce3e0871a62fea4168a0"
  },
  "meta": {
    "status": 200
  }
}
```

## 端末を他の端末と連携する (/user/connect)

* 認証: 不要

### リクエスト

```
POST /user/connect
Content-Type: application/json

{
  "family": {
    "token": "fdd39f6941693813eaa1e887ca1f3dc121685f35"
  }
}
```

### レスポンス

```json
{
  "user": {
    "user_id": 35,
    "access_token": "bf4ba0b068e40fa403089b68876a5ead752f886e",
    "family_id": 33
  },
  "family": {
    "family_id": 33,
    "token": "c3b08b16a5efee8ae92fce3e0871a62fea4168a0"
  },
  "meta": {
    "status": 200
  }
}
```

## ユーザー情報の取得 (/user)

* 認証: 必要

### リクエスト

```
GET /user
```

### レスポンス

```json
{
  "user": {
    "user_id": 30,
    "access_token": "fbf9c4d80f3eacadca28fb79b448e65944114c86",
    "family_id": 29
  },
  "family": {
    "family_id": 29,
    "token": "fdd39f6941693813eaa1e887ca1f3dc121685f35"
  },
  "meta": {
    "status": 200
  }
}
```
