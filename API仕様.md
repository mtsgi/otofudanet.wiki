APIの仕様を書くよ

### [get] /api/v1/users/:nfcid

- `:nfcid`：読み取りたいユーザーのNFCカードのIDです。大文字／小文字の差異を区別しないため、大文字を含んでいてもよいですがDB登録時にはすべてdowncaseされます。
- このエンドポイントは、NFCが新規カードであるかそうでないかによって挙動が異なります。

#### 新規カードの場合

NFCのIDがまだDBに登録されていない場合、その場でNFCIDを持つユーザーを作成・アクセスコードを付与し、そのユーザー情報を返します。

ステータスは**CREATED**です。

`registered: false`でその他の情報はnullです。**public_uid**におとふだNETでカードを登録する際に使用するアクセスコードが入ります。

```
{
  "status": "CREATED",
  "data": {
    "name": null,
    "nfcid": "newcard",
    "public_uid": "21f8",
    "registered": false,
    "slowfast": null,
    "hispeed": null
  }
}
```

#### 2回目以降カードで初回登録未完了の場合

かざしたことがあるカード(NET未登録)の場合、ステータスに**SUCCESS**が返ります。

それ以外の情報は新規カードの場合と同じです。

```
{
  "status": "SUCCESS",
  "data": {
    "name": null,
    "nfcid": "newcard",
    "public_uid": "21f8",
    "registered": false,
    "slowfast": null,
    "hispeed": null
  }
}
```

#### 2回目以降カードで初回登録済みの場合

おとふだNETでの初回登録が完了している場合`registered: true`となり、ユーザー名とオプションを返します。

ステータスは**SUCCESS**です

```js
{
  "status": "SUCCESS",
  "data": {
    "name": "やますぎ",
    "nfcid": "765as",
    "public_uid": "98ed",
    "registered": true,
    "slowfast": true,
    "hispeed": 17 // 17/2 -> ハイスピは"8.5"
  }
}
```