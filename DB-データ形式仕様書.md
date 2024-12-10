# ForgottenKnowledge データ形式仕様書

## **概要**

本仕様書では、`ForgottenKnowledge` アプリケーションで使用されるデータ形式を定義します。本データ形式は、Firebase Realtime Database に格納され、辞書の項目情報を管理します。

---

## **データ構造**

- データは`dictionary`キー配下に保存されます。
- 各項目は配列形式で格納され、以下のフィールドを持ちます。

### **トップレベル構造**
~~~json
{
  "dictionary": [
    {
      "id": "term1",
      "term": "活版印刷",
      "shortDescription": "古い印刷技術",
      "detailedDescription": {
        "freeText": "鉛製の文字を組み合わせて印刷する古い技術の始まりは...",
        "premiumText": "古代から近代まで多くの改良が加えられ、特に19世紀には大きな進化を遂げました。"
      },
      "category": "印刷",
      "relatedImages": [
        "https://example.com/image1.png",
        "https://example.com/image2.png"
      ],
      "searchSuggestions": [
        "活版印刷の歴史",
        "活版印刷の仕組み"
      ],
      "isPremium": true
    }
  ]
}
~~~

---

## **各フィールドの定義**

### **1. id**
- **型**: `String`
- **説明**: 項目の一意識別子。
- **例**: `"term1"`

### **2. term**
- **型**: `String`
- **説明**: 項目名（タイトル）。
- **例**: `"活版印刷"`

### **3. shortDescription**
- **型**: `String`
- **説明**: 項目の概要を簡潔に説明する短文。
- **例**: `"古い印刷技術"`

### **4. detailedDescription**
- **型**: `Object`
- **説明**: 項目の詳細説明。以下の2つのフィールドを含む。
  - **freeText**: 無料で公開されるテキスト。
  - **premiumText**: 課金後に公開される詳細テキスト。

#### **例**
~~~json
"detailedDescription": {
  "freeText": "鉛製の文字を組み合わせて印刷する古い技術の始まりは...",
  "premiumText": "古代から近代まで多くの改良が加えられ、特に19世紀には大きな進化を遂げました。"
}
~~~

### **5. category**
- **型**: `String`
- **説明**: 項目のカテゴリ。
- **例**: `"印刷"`

### **6. relatedImages**
- **型**: `Array<String>`
- **説明**: 項目に関連する画像URLのリスト。
- **例**
~~~json
"relatedImages": [
  "https://example.com/image1.png",
  "https://example.com/image2.png"
]
~~~

### **7. searchSuggestions**
- **型**: `Array<String>`
- **説明**: 項目に関連する検索サジェストワードのリスト。
- **例**
~~~json
"searchSuggestions": [
  "活版印刷の歴史",
  "活版印刷の仕組み"
]
~~~

### **8. isPremium**
- **型**: `Boolean`
- **説明**: 項目がプレミアム（課金コンテンツ）であるかどうかを示すフラグ。
- **例**: `true`

---

## **例: データ形式**

~~~json
{
  "dictionary": [
    {
      "id": "term1",
      "term": "活版印刷",
      "shortDescription": "古い印刷技術",
      "detailedDescription": {
        "freeText": "鉛製の文字を組み合わせて印刷する古い技術の始まりは...",
        "premiumText": "古代から近代まで多くの改良が加えられ、特に19世紀には大きな進化を遂げました。"
      },
      "category": "印刷",
      "relatedImages": [
        "https://example.com/image1.png",
        "https://example.com/image2.png"
      ],
      "searchSuggestions": [
        "活版印刷の歴史",
        "活版印刷の仕組み"
      ],
      "isPremium": true
    },
    {
      "id": "term2",
      "term": "ラジアルエンジン",
      "shortDescription": "航空機の星型エンジン",
      "detailedDescription": {
        "freeText": "航空機に使用される星形に配置されたエンジンは...",
        "premiumText": "その構造は冷却効率を最大化するために設計されており、20世紀の航空技術を支えました。"
      },
      "category": "航空機",
      "relatedImages": [],
      "searchSuggestions": [
        "ラジアルエンジンの仕組み",
        "ラジアルエンジン 構造"
      ],
      "isPremium": false
    }
  ]
}
~~~

---

## **備考**
- **拡張性**: 項目の追加やフィールドの拡張が容易です。
- **配列の採用理由**: 順序保証と標準的なデータ操作（フィルタリング、検索など）が容易になるため。

