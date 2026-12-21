---
title: Unity 6.5で GetInstanceID() がコンパイルエラーになる原因と、EntityIdへの移行方法
tags:
  - Unity
  - Unity6
  - C#
  - EntityId
private: false
updated_at: '2026-12-21T09:34:11+09:00'
id: 24a199381d9ea46c15a9
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## 症状

Unity 6.5 以降では、`GetInstanceID()` を呼んでいる箇所がコンパイルエラーになります。

```csharp
int id = target.GetInstanceID(); // Unity 6.5 以降ではエラー
```

## 原因

Unity公式ドキュメント「Migrate from InstanceID to EntityId」には、次の流れが書かれています。

- Unity 6.4 から、32bitの `int` だった `InstanceID` が、64bitの `EntityId` 構造体に置き換わった。
- Unity 6.5 から、古い `InstanceID` 系のAPIは obsolete 扱いでコンパイルエラーになる。

つまり「6.5で突然消えた」のではなく、6.4で `EntityId` が入り、6.5でエラーに格上げされた、という順番です。`EntityId` は8バイトなので、IDを `int` に入れて持ち回っているコードは、型を変えないと直りません。

## 直し方

### 1. まず対応表で置き換える

公式の対応表から、よく使うものだけ抜粋します(表は網羅ではないと公式に書かれています)。

| 旧 | 新 |
|---|---|
| `Object.GetInstanceID()` | `Object.GetEntityId()` |
| `Resources.InstanceIDToObject(int)` | `Resources.EntityIdToObject(EntityId)` |
| `Resources.InstanceIDIsValid(int)` | `Resources.EntityIdIsValid(EntityId)` |
| `Selection.instanceIDs` / `Selection.activeInstanceID` | `Selection.entityIds` / `Selection.activeEntityId` |
| `EditorUtility.InstanceIDToObject(int)` | `EditorUtility.EntityIdToObject(EntityId)`(Editorのみ) |
| `SerializedProperty.objectReferenceInstanceIDValue` | `SerializedProperty.objectReferenceEntityIdValue` |
| `EditorApplication.hierarchyWindowItemOnGUI` | `EditorApplication.hierarchyWindowItemByEntityIdOnGUI` |

### 2. IDを持つ変数・引数・Dictionaryのキーを `EntityId` にする

```csharp
// Before
Dictionary<int, ObjectState> states = new();
int id = target.GetInstanceID();
states[id] = state;

// After
Dictionary<EntityId, ObjectState> states = new();
EntityId id = target.GetEntityId();
states[id] = state;
```

エラーの出た行だけ直して `int` に戻す、という直し方は避けます。公式ドキュメントは、次のような `int` への変換を例として挙げ、やらないよう書いています。

```csharp
int id = (int)target.GetEntityId();
int id = target.GetEntityId().GetHashCode();
```

### 3. 数値で保存するときは `ulong`

IDを数値として保存・受け渡ししたいときは、`int` ではなく `ulong` を使います。

```csharp
EntityId id = target.GetEntityId();
ulong raw = EntityId.ToULong(id);
EntityId restored = EntityId.FromULong(raw);
```

`int` を経由すると上位32bitが切り捨てられます。公式のアップグレードガイドには、`int` 経由で戻した場合に次の趣旨のエラーが出る例があります(版情報の部分は抜粋)。

```
Unexpected EntityId(...) version value: ... Did you accidentally downcast the EntityId and upcast it afterwards, losing the version number?
```

### 4. 数値の大小や符号に意味を持たせない

公式ドキュメントによると、`EntityId` の数値から作成順やシーン順は読み取れません。`instanceID < 0` という判定も、全ての `EntityId` が正の値になったため意味を持ちません。IDで並べ替えていた処理は、名前や `Transform.GetSiblingIndex()` など、意味のあるキーで並べ替えます。

```csharp
// Before
var ordered = objects.OrderBy(o => o.GetInstanceID());
// After
var ordered = objects.OrderBy(o => o.name);
```

`ToString()` で文字列にして保存し、あとで `int.Parse` で戻す書き方も、上の理由で壊れます。

### 5. 検索で取りこぼしを探す

公式の移行手順では、次の語句をプロジェクトと埋め込みパッケージ全体で検索するよう勧められています。

- `GetInstanceID` / `InstanceID` / `instanceID` / `instanceIDs`
- `FindObjectsSortMode`
- `int.Parse` / `int.TryParse`(ID文字列の近く)
- `Object` や `EntityId` に対する `GetHashCode`

エラーにならないのに、`int` に押し込めている箇所や、文字列で受け渡している箇所が残りやすいためです。また、自動のスクリプトアップデータは `GetInstanceID` などの主要なAPIは自動変換しない、と書かれているので、手で直す必要があります。

サードパーティのアセットが `GetInstanceID` を使っている場合は、`EntityId` 対応版が出ているか確認します。

## 参考

- [Migrate from InstanceID to EntityId(Unity 6000.5 マニュアル)](https://docs.unity.com/en-us/engine/6000.5/manual/scripting/fundamental-unity-types/instanceid-to-entityid-migration)
- [Upgrade to Unity 6.5(Unity 6000.5 マニュアル)](https://docs.unity.com/en-us/engine/6000.5/manual/upgrade-guides/upgrade-guide-unity65)

## 補足

Asset Storeで、InstanceIDからEntityIdへの移行箇所を洗い出す点検ツール「Rulvare EntityId Migration Scanner」を公開しています(自作です)。 https://assetstore.unity.com/packages/tools/utilities/rulvare-entityid-migration-scanner-435254

この記事はAI(Claude)の補助で下書きし、事実は公式資料で確認したうえで、筆者が内容を確認しています。
