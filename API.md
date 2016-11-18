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

## 端末を冷蔵庫端末と連携する (/user/connect)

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
x-access-token: user_access_tokencadca28fb79b448e65944114c86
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

## 名詞の配列から物品名の候補を取得する (/item/candidates)

* 認証: 不要？

### リクエスト

```
POST /item/candidates
Content-Type: application/json

{"query":{"name":["か  　　き","ブ     　　　　　　 タ","ほげ"]}}
```

### レスポンス

```json
{
  "item_master": [
    {
      "item_id": 1,
      "item_name": "牡蠣",
      "default_expire_days": 2,
      "original_name": "か  　　き"
    },
    {
      "item_id": 2,
      "item_name": "豚肉",
      "default_expire_days": 2,
      "original_name": "ブ     　　　　　　 タ"
    }
  ],
  "meta": {
    "status": 200
  }
}
```

## 今ある物品のリスト (/item/list)

* 認証: __必要__

### リクエスト

```
GET /item/list
x-access-token: user_access_tokencadca28fb79b448e65944114c86
```

### レスポンス

```json
{
  "user_item": [
    {
      "user_item_id": 1,
      "item_id": null,
      "item_name": "麻婆豆腐 豆腐のせチーズ",
      "expire_date": "2016-09-10",
      "price": null
    },
    {
      "user_item_id": 2,
      "item_id": 2,
      "item_name": "ぶたにく",
      "expire_date": "2016-10-02",
      "price": 290141
    },
    {
      "user_item_id": 3,
      "item_id": 2,
      "item_name": "ぶたにく",
      "expire_date": "2016-10-02",
      "price": 180
    },
    {
      "user_item_id": 4,
      "item_id": 1,
      "item_name": "牡蠣",
      "expire_date": "2016-11-01",
      "price": 59
    }
  ],
  "meta": {
    "status": 200
  }
}
```

## 商品を冷蔵庫に追加する (/item/add)

* 認証: __必要__

### リクエスト

```
POST /item/add
x-access-token: user_access_tokencadca28fb79b448e65944114c86

{ "user_item":
    [
      { "item_id": null,
        "item_name": "かぼちゃ",
        "expire_date": "2017-01-01"},
      { "item_id": 3,
        "item_name": "か↓き↑",
        "expire_date": "2017-01-01",
        "price": 100}]}
```

### レスポンス

```json
{
  "user_item": [
    {
      "user_item_id": 5,
      "item_id": null,
      "item_name": "かぼちゃ",
      "expire_date": "2017-01-01",
      "price": null
    },
    {
      "user_item_id": 6,
      "item_id": 3,
      "item_name": "か↓き↑",
      "expire_date": "2017-01-01",
      "price": null
    }
  ],
  "meta": {
    "status": 200
  }
}
```

## 冷蔵庫から商品を削除する (/item/delete)

* 認証: __必要__

### リクエスト

```
POST /item/delete
x-access-token: user_access_tokencadca28fb79b448e65944114c86

{"user_item_id":[3,3,4]}
```

### レスポンス

```json
{
  "meta": {
    "status": 200
  }
}
```

## LINE連携 (ユーザーIDバージョン) (/line/user)

* 認証: __必要__

### リクエスト

```
POST /line/user
x-access-token: user_access_tokencadca28fb79b448e65944114c86

{"line_user_id": "AngoukaSaretaTotemoSubarashikuMecchaNagaiMojiretsu"}
```

### レスポンス

```json
{
  "meta": {
    "status": 200
  }
}
```

## LINE連携 (グループIDバージョン) (/line/group)

* 認証: __必要__

### リクエスト

```
POST /line/group
x-access-token: user_access_tokencadca28fb79b448e65944114c86

{"line_group_id": "AngoukaSaretaTotemoSubarashikuMecchaNagaiMojiretsu"}
```

### レスポンス

```json
{
  "meta": {
    "status": 200
  }
}
```