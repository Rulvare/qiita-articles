---
title: Unity で Domain Reload を無効にすると static の値が残って壊れる原因と、リセットの書き方
tags:
  - Unity
  - Unity6
  - C#
  - DomainReload
  - EnterPlayMode
private: false
updated_at: '2026-12-26T21:07:41+09:00'
id: d775ba66a659d461f369
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## 症状

Enter Play Mode の設定で Domain Reload を無効にすると、次のようなことが起きます。

- 2回目以降の再生で、`static` なカウンターやキャッシュが前回の値のまま始まる
- `static event` に、前回の再生で登録した購読者が残っていて、破棄済みのオブジェクトのメソッドが呼ばれる
- Domain Reload が有効なときは再現しない

## 原因

Unity公式マニュアル(Enter Play mode with domain reload disabled)には、Domain Reload を無効にしたときの挙動として、次のことが書かれています。

- `static` 変数は、Play mode をまたいで値を保持する
- `static` イベントは、登録された購読者を保持したままになる
- シリアライズされていないフィールドは、MonoBehaviour・ScriptableObject・自作のC#型を問わず、Play mode の終了時点の値を保持する

つまり、Domain Reload が「毎回 static を初期化してくれていた」ことに頼っているコードは、無効にした途端に壊れます。

Domain Reload を無効にするかどうかは、`Edit > Project Settings > Editor` の Enter Play Mode Settings にある **When entering Play Mode** で選びます(「Do not reload Domain or Scene」などの選択肢があります)。

Unity 6.6 のマニュアルでは、反復開発を速くするため、またUnityが将来採用を進めるCoreCLRランタイムには Domain Reload という概念がないため、Domain Reload は無効のままにすることが推奨されています。無効でも壊れないコードにしておく価値があります。

## 直し方

### 1. 実行時のコードの static は SubsystemRegistration でリセットする

公式の推奨は、`[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]` を付けたメソッドで、Play mode に入るたびにリセットする方法です。

```csharp
using UnityEngine;

public static class ScoreCounter
{
    public static int Value;

    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    static void ResetStatics()
    {
        Value = 0;
    }
}
```

`static` を増やしたら、リセットのメソッドも同じクラスに足す、と決めておくと抜けにくくなります。

### 2. static event は購読者ごとリセットする

```csharp
using System;
using UnityEngine;

public static class GameEvents
{
    public static event Action OnScoreChanged;

    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    static void ResetStatics()
    {
        OnScoreChanged = null; // 前回の再生で残った購読者を外す
    }
}
```

公式は、`static` イベントのハンドラは Play mode を抜けるときに解除するのがよいとも書いています。次の再生まで待つと、オブジェクト参照の問題が起きることがあるためです。自分で購読したものは `OnDisable` / `OnDestroy` で必ず解除してください。

### 3. static に持たない設計に寄せる

いちばん確実なのは、リセットが必要な可変の `static` を持たないことです。状態はコンポーネントや ScriptableObject のインスタンスに持たせ、`static` は定数や読み取り専用の値だけにします。

なお、公式の記述にあるとおり、シリアライズされていないインスタンスのフィールドも前回の値を保持します。インスタンスに移しただけで初期化が不要になるわけではなく、初期値を `Awake` や `OnEnable` で明示的に設定する前提で書きます。

### 4. Editor 専用スクリプトの static は InitializeOnEnterPlayMode

カスタムウィンドウやインスペクターなど、Editor専用のスクリプトにある `static` は、`[InitializeOnEnterPlayMode]` でリセットできます。メソッドは `static` で、引数に `EnterPlayModeOptions` を取ります。

```csharp
#if UNITY_EDITOR
using UnityEditor;

public static class MyEditorState
{
    static int s_CachedCount;

    [InitializeOnEnterPlayMode]
    static void OnEnterPlayMode(EnterPlayModeOptions options)
    {
        s_CachedCount = 0;
    }
}
#endif
```

もう1つの方法として、`[InitializeOnLoad]` で `EditorApplication.playModeStateChanged` を購読し、`PlayModeStateChange.ExitingPlayMode` などで片付けることもできます。ただし `playModeStateChanged` は `UnityEditor` の API なので、ビルドしたPlayerでは使えません。コード全体を `#if UNITY_EDITOR` で囲んでください。

### 5. Edit mode でも動くスクリプトは OnDisable / OnDestroy に頼らない

Edit mode で動くスクリプト(`[ExecuteAlways]` など)では、Domain Reload を無効にすると `MonoBehaviour.OnDisable` が呼ばれず、Scene Reload を無効にすると `OnDestroy` が呼ばれません。公式はこの2つを状態のリセットに使えないとしています。上の 1〜4 の方法でリセットしてください。

## 動作確認のしかた

1. `Edit > Project Settings > Editor` で、When entering Play Mode を「Do not reload Domain or Scene」にする
2. 再生して `static` の値を変え、停止する
3. もう一度再生して、値が初期値に戻っていることを確認する

## 補足

自作のアセットとして、InstanceID から EntityId への移行を点検する [Rulvare EntityId Migration Scanner](https://assetstore.unity.com/packages/tools/utilities/rulvare-entityid-migration-scanner-435254) を Asset Store で公開しています。

## 参考

- Unity Manual: Enter Play mode with domain reload disabled(6000.3)
- Unity Manual: Configuring how Unity enters Play mode(6000.6)
- Unity Scripting API: InitializeOnEnterPlayModeAttribute(6000.6)

この記事はAI(Claude)の補助で下書きし、事実は公式資料で確認したうえで、筆者が内容を確認しています。
