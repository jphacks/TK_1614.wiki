## 新規登録する (/user/add)

* 認証: 不要

### リクエスト

```
GET /user/add
```

### レスポンス

```json
{
  "user": {
    "access_token": "1c2d717da8d954f9e3cd8e60864a4f3b52e0a96c",
    "family_id": 31
  },
  "family": {
    "family_id": 31,
    "token": "8a67fbd9799507a8749efe37838db48355297c1a"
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
