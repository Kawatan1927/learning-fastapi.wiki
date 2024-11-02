承知しました！それでは **ステップ2: FastAPIの基本構造** に進みましょう。このステップでは、FastAPIアプリケーションの基本的な構造を理解し、シンプルなエンドポイントを作成していきます。

---

## **ステップ2: FastAPIの基本構造**

### **目的**
FastAPIアプリケーションの基本的な構造を理解し、基本的なルーティングとエンドポイントの定義方法を学びます。これにより、APIの基礎を築き、さらに複雑な機能の実装に備えます。

### **手順**

#### **1. プロジェクト構造の確認**

まず、前回作成したプロジェクトのディレクトリ構造を確認しましょう。基本的な構造は以下のようになっているはずです。

```
fastapi-sample/
├── app/
│   ├── __init__.py
│   └── main.py
├── tests/
│   └── test_main.py
├── venv/
├── requirements.txt
└── README.md
```

- **`app/` ディレクトリ**: アプリケーションの主要なコードを含みます。
- **`main.py` ファイル**: FastAPIアプリケーションのエントリーポイントです。
- **`tests/` ディレクトリ**: テストコードを含みます（後のステップで扱います）。
- **`venv/` ディレクトリ**: 仮想環境（既にセットアップ済み）。
- **`requirements.txt` ファイル**: プロジェクトの依存関係を管理します。
- **`README.md` ファイル**: プロジェクトの説明やドキュメントを記載します。

#### **2. `main.py` の拡張**

既に `main.py` に以下のコードがあるかと思います：

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}
```

これを基に、FastAPIアプリケーションの基本的な構造を拡張していきます。

##### **a. 複数のエンドポイントの作成**

まず、複数のルート（エンドポイント）を定義してみましょう。以下のコードを `main.py` に追加または修正します。

```python
from fastapi import FastAPI
from typing import Optional

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}

@app.get("/items/{item_id}")
def read_item(item_id: int, q: Optional[str] = None):
    return {"item_id": item_id, "q": q}

@app.post("/items/")
def create_item(item: dict):
    return {"item_name": item.get("name"), "item_price": item.get("price")}
```

- **`/` エンドポイント**: ルートエンドポイント。基本的な"Hello World"を返します。
- **`/items/{item_id}` エンドポイント**: パスパラメータ `item_id` を受け取り、オプションのクエリパラメータ `q` も受け取ります。
- **`/items/` エンドポイント**: POSTリクエストを受け取り、送信されたデータを処理します。

##### **b. Pydanticモデルの導入**

データのバリデーションと型定義を行うために、Pydanticモデルを使用します。これにより、APIの信頼性と安全性が向上します。

1. **`models.py` ファイルの作成**

   `app` ディレクトリ内に `models.py` ファイルを作成し、以下の内容を追加します。

   ```python
   from pydantic import BaseModel

   class Item(BaseModel):
       name: str
       description: Optional[str] = None
       price: float
       tax: Optional[float] = None
   ```

   - **`Item` クラス**: 商品の情報を定義するPydanticモデル。名前、説明、価格、税金を含みます。

2. **`main.py` の修正**

   `main.py` を以下のように修正して、`Item` モデルを使用します。

   ```python
   from fastapi import FastAPI
   from typing import Optional
   from .models import Item

   app = FastAPI()

   @app.get("/")
   def read_root():
       return {"Hello": "World"}

   @app.get("/items/{item_id}")
   def read_item(item_id: int, q: Optional[str] = None):
       return {"item_id": item_id, "q": q}

   @app.post("/items/")
   def create_item(item: Item):
       return {"item_name": item.name, "item_price": item.price, "item_tax": item.tax}
   ```

   - **`create_item` 関数**: POSTリクエストで送信されたJSONデータを `Item` モデルにマッピングし、必要な情報を返します。

##### **c. エラーハンドリングの追加**

エンドポイントで発生する可能性のあるエラーを適切に処理する方法を学びます。例えば、存在しない `item_id` に対するリクエストを処理します。

1. **`main.py` の修正**

   ```python
   from fastapi import FastAPI, HTTPException
   from typing import Optional
   from .models import Item

   app = FastAPI()

   fake_items_db = {
       1: {"name": "Item One", "price": 10.0},
       2: {"name": "Item Two", "price": 20.0},
   }

   @app.get("/")
   def read_root():
       return {"Hello": "World"}

   @app.get("/items/{item_id}")
   def read_item(item_id: int, q: Optional[str] = None):
       if item_id not in fake_items_db:
           raise HTTPException(status_code=404, detail="Item not found")
       item = fake_items_db[item_id]
       if q:
           item.update({"q": q})
       return item

   @app.post("/items/")
   def create_item(item: Item):
       return {"item_name": item.name, "item_price": item.price, "item_tax": item.tax}
   ```

   - **`fake_items_db`**: ダミーデータベースとして辞書を使用。
   - **`read_item` 関数**: `item_id` が存在しない場合、404エラーを返します。

##### **d. 実行とテスト**

1. **サーバーの起動**

   ターミナルで以下のコマンドを実行して、FastAPIサーバーを起動します。

   ```bash
   uvicorn app.main:app --reload
   ```

2. **エンドポイントのテスト**

   - **ルートエンドポイント**
     - URL: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
     - メソッド: GET
     - 期待されるレスポンス: `{"Hello": "World"}`

   - **アイテム取得エンドポイント**
     - URL: [http://127.0.0.1:8000/items/1](http://127.0.0.1:8000/items/1)
     - メソッド: GET
     - 期待されるレスポンス: `{"name": "Item One", "price": 10.0}`
     - 存在しないIDの場合: 404エラー

   - **アイテム作成エンドポイント**
     - URL: [http://127.0.0.1:8000/items/](http://127.0.0.1:8000/items/)
     - メソッド: POST
     - ボディ（JSON）:
       ```json
       {
           "name": "Item Three",
           "description": "This is item three",
           "price": 30.0,
           "tax": 3.0
       }
       ```
     - 期待されるレスポンス:
       ```json
       {
           "item_name": "Item Three",
           "item_price": 30.0,
           "item_tax": 3.0
       }
       ```

3. **Swagger UIの活用**

   FastAPIが自動生成するSwagger UIを使用して、APIのテストとドキュメントの確認ができます。

   - **Swagger UI**: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
   - **ReDoc**: [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

   Swagger UIでは、エンドポイントの詳細なドキュメントが表示され、直接APIをテストすることができます。

#### **3. プロジェクト構造の改善**

より大規模なプロジェクトに備え、プロジェクトの構造を改善しましょう。

1. **`app/` ディレクトリの整理**

   以下のようにディレクトリを整理します。

   ```
   fastapi-sample/
   ├── app/
   │   ├── __init__.py
   │   ├── main.py
   │   ├── models.py
   │   ├── routers/
   │   │   ├── __init__.py
   │   │   └── items.py
   ├── tests/
   │   └── test_main.py
   ├── venv/
   ├── requirements.txt
   └── README.md
   ```

2. **ルーターの作成**

   - **`routers/items.py` の作成**

     `app/routers/` ディレクトリ内に `items.py` ファイルを作成し、以下のコードを追加します。

     ```python
     from fastapi import APIRouter, HTTPException
     from typing import Optional
     from ..models import Item

     router = APIRouter()

     fake_items_db = {
         1: {"name": "Item One", "price": 10.0},
         2: {"name": "Item Two", "price": 20.0},
     }

     @router.get("/")
     def read_items(skip: int = 0, limit: int = 10):
         items = list(fake_items_db.values())[skip: skip + limit]
         return items

     @router.get("/{item_id}")
     def read_item(item_id: int, q: Optional[str] = None):
         if item_id not in fake_items_db:
             raise HTTPException(status_code=404, detail="Item not found")
         item = fake_items_db[item_id]
         if q:
             item.update({"q": q})
         return item

     @router.post("/")
     def create_item(item: Item):
         new_id = max(fake_items_db.keys()) + 1
         fake_items_db[new_id] = {"name": item.name, "price": item.price}
         return {"item_id": new_id, "item": fake_items_db[new_id]}
     ```

     - **`APIRouter` の利用**: ルーターを分離してモジュール化します。
     - **エンドポイントの定義**: GETとPOSTのエンドポイントを定義。

   - **`main.py` の修正**

     `main.py` を以下のように修正して、ルーターをインクルードします。

     ```python
     from fastapi import FastAPI
     from .routers import items

     app = FastAPI()

     app.include_router(items.router, prefix="/items", tags=["items"])

     @app.get("/")
     def read_root():
         return {"Hello": "World"}
     ```

     - **`include_router` の利用**: ルーターをアプリケーションに統合。
     - **`prefix` と `tags` の設定**: ルートに共通のパスプレフィックスとタグを付与。

3. **サーバーの再起動と確認**

   再度、サーバーを起動して変更を確認します。

   ```bash
   uvicorn app.main:app --reload
   ```

   - **ルートエンドポイント**: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
   - **アイテムエンドポイント**: [http://127.0.0.1:8000/items/](http://127.0.0.1:8000/items/)
   - **Swagger UI**: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

#### **4. コードの整理とベストプラクティス**

プロジェクトを拡張する際のベストプラクティスを理解しておきましょう。

- **モジュール化**: 機能ごとにモジュールやルーターを分離します。
- **設定管理**: 環境変数や設定ファイルを使用して、設定を管理します（後のステップで詳細に扱います）。
- **依存性注入**: FastAPIの依存性注入機能を活用して、コードの再利用性とテスト容易性を高めます。
- **エラーハンドリング**: 一貫したエラーハンドリングを実装します。

---

### **まとめ**

**ステップ2: FastAPIの基本構造** を通じて、FastAPIアプリケーションの基本的な構造とエンドポイントの定義方法を学びました。また、Pydanticモデルの導入やルーターの利用によるプロジェクトのモジュール化も実践しました。

これにより、シンプルなAPIからより構造化されたAPIへの移行がスムーズに行えるようになります。次のステップでは、さらに深くFastAPIの機能を学び、実践的なスキルを身につけていきます。

---

### **次のステップ**

**ステップ3: ルーティングとエンドポイント** について進める準備ができましたら、お知らせください。次のステップでは、HTTPメソッド、パスパラメータ、クエリパラメータなど、ルーティングとエンドポイントの詳細について学びます。

---

引き続き、実践的なプロジェクトを通じてFastAPIの理解を深めていきましょう。何か質問や不明点があれば、いつでもお知らせください。頑張ってください！