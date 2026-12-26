# 記事の題材リスト(上から順に1本ずつ)

状態は「未着手」「下書き中(ブランチ名)」「公開済み(日付)」のどれか。
実際に解いた問題が元の題材だけを載せる。記事の中身は問題の解き方。自作品の紹介は末尾の数行だけ。

1. Unity 6.5以降で GetInstanceID() がコンパイルエラーになる件と、EntityIdへの移行 — 公開済み(2026-12-21)
   - 元の体験: 点検ツールの作成中、わざと罠を入れたサンプルが6.5以降でコンパイルエラーになり、.cs.txt の形で同梱した。
2. Domain Reloadを無効にしたとき、staticな状態が残って壊れる件の対策 — 下書き中(draft/unity-domain-reload-static-reset)
   - 元の体験: 6.6以降はDomain Reload無効への対応が求められ、staticな可変状態を持たない・[SerializeField]・EditorApplication.delayCall を使う形で作った。
3. Unityを起動せずに、UnityのC#コードをコンパイル確認する方法(.NET SDK+自作スタブ、-warnaserror) — 未着手
   - 元の体験: クラウド環境でUnityなしに、警告をエラー扱いでコンパイルを通した。限界(スタブと実APIの食い違い)も書く。
4. Unityの版ごとにAPIが違うときの #if の分け方(UNITY_6000_3_OR_NEWER、FindObjectsOfType と FindObjectsByType) — 未着手
   - 元の体験: 2022.3と6.xの両対応で、版でAPIを分けた。
