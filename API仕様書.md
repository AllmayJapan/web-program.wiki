---

## 1. 概要

- **API名称:** small blog API
- **目的:** ブログ記事とユーザー管理の機能を提供するためのAPI設計。
- **ベースURL:** `https://api.smallblog.example.com`

---

## 2. 認証

- **認証方法:** JWT (JSON Web Token)
- **ヘッダー:**
  ```plaintext
  Authorization: Bearer <token>
  ```
- **トークン取得エンドポイント:** `/api/auth/login`

---

## 3. エンドポイント一覧

### **ユーザー管理**

#### **1. ログイン**
- **URL:** `/api/auth/login`
- **メソッド:** POST
- **リクエストボディ:**
  ```json
  {
    "email": "string",
    "password": "string"
  }
  ```
- **レスポンス:**
  ```json
  {
    "token": "string",
    "user": {
      "user_id": "int",
      "username": "string",
      "email": "string"
    }
  }
  ```
- **説明:** ユーザーのログイン認証を行い、JWTを返します。

#### **2. ユーザー情報取得**
- **URL:** `/api/users/{user_id}`
- **メソッド:** GET
- **ヘッダー:** 認証トークンが必要。
- **レスポンス:**
  ```json
  {
    "user_id": "int",
    "username": "string",
    "email": "string",
    "created_at": "string",
    "updated_at": "string"
  }
  ```
- **説明:** 指定されたユーザーの情報を取得します。

---

### **ブログ記事管理**

#### **1. 記事一覧取得**
- **URL:** `/api/posts`
- **メソッド:** GET
- **クエリパラメータ:**
  - `page` (オプション): ページ番号。
  - `limit` (オプション): 1ページあたりの件数。
- **レスポンス:**
  ```json
  [
    {
      "post_id": "int",
      "title": "string",
      "content": "string",
      "user_id": "int",
      "created_at": "string",
      "updated_at": "string"
    }
  ]
  ```
- **説明:** 登録されている記事を取得します。

#### **2. 記事投稿**
- **URL:** `/api/posts`
- **メソッド:** POST
- **ヘッダー:** 認証トークンが必要。
- **リクエストボディ:**
  ```json
  {
    "title": "string",
    "content": "string",
    "user_id": "int"
  }
  ```
- **レスポンス:**
  ```json
  {
    "post_id": "int",
    "title": "string",
    "content": "string",
    "user_id": "int",
    "created_at": "string",
    "updated_at": "string"
  }
  ```
- **説明:** 新しい記事を投稿します。

#### **3. 記事取得**
- **URL:** `/api/posts/{post_id}`
- **メソッド:** GET
- **レスポンス:**
  ```json
  {
    "post_id": "int",
    "title": "string",
    "content": "string",
    "user_id": "int",
    "created_at": "string",
    "updated_at": "string"
  }
  ```
- **説明:** 指定された記事を取得します。

#### **4. 記事更新**
- **URL:** `/api/posts/{post_id}`
- **メソッド:** PUT
- **ヘッダー:** 認証トークンが必要。
- **リクエストボディ:**
  ```json
  {
    "title": "string",
    "content": "string"
  }
  ```
- **レスポンス:**
  ```json
  {
    "post_id": "int",
    "title": "string",
    "content": "string",
    "user_id": "int",
    "created_at": "string",
    "updated_at": "string"
  }
  ```
- **説明:** 指定された記事を更新します。

#### **5. 記事削除**
- **URL:** `/api/posts/{post_id}`
- **メソッド:** DELETE
- **ヘッダー:** 認証トークンが必要。
- **レスポンス:**
  ```json
  {
    "message": "Article deleted successfully."
  }
  ```
- **説明:** 指定された記事を削除します。

---

## 4. エラーハンドリング

### **共通エラーレスポンス**
- **構造:**
  ```json
  {
    "error": {
      "code": "int",
      "message": "string"
    }
  }
  ```

### **エラーコード一覧**

| コード | メッセージ                       | 説明                           |
|-------|--------------------------------|------------------------------|
| 400   | Bad Request                   | リクエストパラメータが不正   |
| 401   | Unauthorized                  | 認証情報が無効または不足     |
| 403   | Forbidden                     | アクセス権が不足             |
| 404   | Not Found                     | 指定されたリソースが存在しない|
| 500   | Internal Server Error         | サーバー内部エラー           |

---

## 5. 備考

- 本APIは開発中であり、仕様は予告なく変更される場合があります。

