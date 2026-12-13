---
title: "演習 4 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、ユーザー体験の改善や機能追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。GitHub.com の[エージェントページ][agents-page]もそのひとつです。この Mission control では、オープンなプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。実行された操作を確認し、進行中のセッションを誘導することもできます。

このレッスンでは、次の操作を行います。

- エージェントページで cloud agent のタスクを監視します。
- 進行中のセッションを誘導し、機能の追加を依頼します。

## シナリオ

エージェントにハイコントラストモードを作成させた後、チームはライトモードも追加するとよいと考えました。サイトのスタイル更新と切り替え機能をすでに作業しているため、同時に追加するのが合理的です。ハイコントラストだけでなくライトモードも追加するよう、エージェントを誘導します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メインペインと左側のペインに表示されるタスク一覧を確認します。割り当てた次のタスクが表示されます。
   - コードベースのドキュメントの更新
   - ゲーム変更用 API の生成
   - Web サイトへのハイコントラストモードの追加
3. 実行中のタスクを選択し、Copilot が実行した操作を確認します。次のような操作があります。
   - リポジトリからのコードのチェックアウト
   - Copilot が作業する環境の作成
   - MCP サーバーのセットアップ
   - 割り当てられたタスクを完了するための各種手順

> [!NOTE]
> 表示される手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。ここでは、PR と変更されたファイルを監視できます。

## Cloud agent を誘導する

実行中のタスクを確認したので、Copilot がハイコントラストモードに取り組んでいる間に、ライトモードのトグルも追加するよう依頼します。

1. ハイコントラストモードの追加に関連するセッションを選択します。Copilot が付けた名前や作業状況によって、タイトルは異なります。

    ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェントページのタスクで、Copilot の作業中にアクティブなセッションを誘導するダイアログが選択されている画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に含めることを確認します。

## Copilot に作業を任せる

前と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順を終えると、新しい依頼が作業の流れに反映されます。

ここでも数分かかります。これまでに学んだことや確認したことを振り返りましょう。

## まとめと次のステップ

Copilot agents ページについて学びました。このページは、GitHub Copilot cloud agent のタスクを監視し、方向を示すための中心的な場所です。Mission control では、進行中または完了したすべてのタスクを追跡し、実行された作業を確認し、進行中のタスクの範囲を変更したり、追加ガイダンスを与えたりできます。

このレッスンでは、次の操作を行いました。

- Mission control とエージェントページで cloud agent のタスクを監視しました。
- 進行中のセッションを誘導し、機能の追加を依頼しました。

Copilot がアクセシビリティ機能の作業を完了したら、次は Copilot が作成したプルリクエストを[反復的に改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
