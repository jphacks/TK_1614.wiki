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
    "user_id": 29
    "access_token": "11786e9cadc4b40862a5db4228d16ca1c85c7d2e",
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
