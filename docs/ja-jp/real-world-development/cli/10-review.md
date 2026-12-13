---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、関連リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使用しました。このレッスンでは、次の操作を行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、登録済みのフィルタリング issue を見つけました。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルタリング issue を起点に、Plan モードで進め方を定義し、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム指示でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリング機能を確認しました。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、テスト範囲、スキルの結果、ブラウザーでの根拠を評価しました。
- フィルタリングの変更全体をレビューし、フィルタリング PR で Agent Merge を有効にしました。
- コンテキスト、モデル、共有、任意のクラウドへの委任に使うスラッシュコマンドを確認しました。

## 提出した成果

このワークショップには、更新済みの `main` からそれぞれ別のブランチで作成する、2 つの PR があります。

1. **星評価**: 既存の `starRating` と未評価であることを示す表示をゲームカードに追加します。
2. **フィルタリングと品質ワークフロー**: フィルタリングを実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加します。

フィルタリングの計画から PR の作成まで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、その作業を 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分で行うブラウザーの確認、MCP を使った Copilot のブラウザー操作など、複数の方法でコードを確認しました。`quality-checks` スキルは、単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA はこれらの結果と、要件やテスト範囲のレビューをまとめて PR の前に確認しました。

追加するテストは、実際に不足している範囲を補うものでなければなりません。新しいテストを追加しなくても QA が正しく完了する場合もあります。マージを承認する前に、コードと検証の根拠を確認し、変更後は影響する根拠を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストやツールが、作業の内容を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。こうしたカスタマイズを会話間で再利用し、チームのニーズに合わせて調整してください。指示は規約を設定し、スキルは繰り返し実行できるタスクを説明し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。構築前に進め方を検討するには **Plan**、範囲を絞った変更に関与し続けるには **Interactive**、範囲が明確なタスクには **Autopilot** を使います。定型的な編集には高速なモデルを選び、複雑な作業には高性能なモデルを選びます。

ツールの種類に関係なく、コンテキストも重要です。何を、なぜ、どのように構築したいかを明確に説明すると、結果が大きく変わります。

## さらに確認する

主要なワークフローを学びました。Copilot CLI の機能として、次のコマンドも確認してみてください。

- `/review` は、コードレビューエージェントに変更を分析するよう依頼します。
- `/rubber-duck` は、問題について対話し、別の視点を得るために使います。
- `/fleet` は、独立したサブタスクを並行して実行します。
- `/worktree` は、別のタスクを分離します。
- `/delegate` は、Copilot cloud agent にタスクを送信します。

## 次のステップ

どのツールも、使い続けることが上達への近道です。プロダクションコード、趣味のコード、何年も作りたいと思いながら手をつけていなかった小さなアプリなどで活用しましょう。チームと学んだことを共有し、互いの経験から学んでください。そして、ドキュメントも確認しましょう。

ターミナルから Tailspin Toys をさらに拡張したい場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進んでください。別の環境も確認するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
