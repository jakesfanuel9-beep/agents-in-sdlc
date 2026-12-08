---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルタリング機能を作成しました。プルリクエストを開く前に、ブラウザーで正しく動作することを確認しましょう。自分でアプリを操作する代わりに、**Playwright MCP server** を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) とは何か、MCP server が新しいツールで Copilot を拡張する方法を学びます。
- Playwright MCP server をワークスペースに追加します。
- Copilot に Playwright MCP server を使って、ブラウザーでフィルタリング機能を手動テストするよう依頼します。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成します。

## Model Context Protocol (MCP) とは

エージェントモードは、エディターの外部にあるツールを利用すると、さらに強力になります。Model Context Protocol (MCP) はそのための標準で、Copilot が外部のツールやサービスと通信できるようにします。

![エージェントモードの内部動作と、コンテキスト、LLM、MCP server や VS Code 拡張機能が提供するツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部のツールやサービスと通信する方法を提供します。MCP を使うと、AI エージェントは外部のツールやサービスとリアルタイムにやり取りできます。これにより、最新の情報にアクセスしたり (resource を使う)、ユーザーに代わって操作を実行したり (tool を使う) できます。

これらのツールや resource は、AI エージェントと外部のツールやサービスの橋渡しをする MCP server を通じて利用します。MCP server は、AI エージェントと外部ツール (既存の API や NPM package などのローカルツール) 間の通信を管理します。各 MCP server は、AI エージェントがアクセスできる異なるツールと resource のセットを提供します。

広く使われている MCP server の例を紹介します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API にアクセスできます。AI エージェントに、新しいリポジトリの作成、既存リポジトリの更新、Issue やプルリクエストの管理などを実行させられます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化機能を提供します。AI エージェントに、Web ページへの移動、フォームへの入力、ボタンの選択などを実行させられます。

ほかにも、さまざまなツールや resource にアクセスする多くの MCP server があります。GitHub は、エコシステム内の発見や貢献を促すため、[MCP registry](https://github.com/mcp) を公開しています。

> [!CAUTION]
> セキュリティの観点では、MCP server をプロジェクト内のほかの依存関係と同じように扱ってください。利用する前に、ソースコードを慎重に確認し、公開元を検証して、セキュリティへの影響を検討します。信頼できる MCP server のみを使い、機密性の高い resource や操作へのアクセスを許可する際は慎重に判断してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースで利用する MCP server を設定します。

1. codespace で `.vscode/mcp.json` を開きます。
2. `github` server がすでに設定されています。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

`github` のエントリはプロジェクトテンプレートに含まれています。そのため、前の演習で Copilot が Issue のバックログを読み取れました。[リモート GitHub MCP server][remote-github-mcp-server]を使うため、ローカルにインストールする必要はありません。VS Code は HTTP 経由で接続し、Copilot がツールを初めて使うときに GitHub で認証します。

## Playwright MCP server を追加する

次に、2 つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できるブラウザーを提供します。今回の機能テストに最適です。

1. `.vscode/mcp.json` で `github` と並べて `playwright` エントリを追加し、ファイルを次のようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` server と異なり、`playwright` は**ローカル** server です。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` フラグを指定すると、ウィンドウを表示せずに Playwright がブラウザーを実行します。デスクトップ画面がない codespace では、この設定が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトはエンドツーエンドテストに Playwright を使っているため、必要なブラウザーはすでにインストールされていることがほとんどです。後で Copilot がブラウザーがないと報告した場合は、`npx playwright install chromium` を実行して、もう一度試すよう依頼してください。

## server を起動して信頼する

VS Code は必要に応じて MCP server を起動します。つまり、Copilot が server のツールを初めて必要としたときに、VS Code が server を起動し、信頼するか確認します。

1. `.vscode/mcp.json` で `playwright` エントリの上に **Start** が表示されます。選択して server を起動し、構成が正しいことを確認します。
2. VS Code から server を信頼するか尋ねられた場合は、構成を確認して、起動できるよう信頼することを選択します。

手動で起動する必要はありません。ここで起動しない場合は、次の手順で Copilot がツールを初めて必要としたときに、VS Code が server を起動し、信頼するか確認します。

## フィルタリング機能をテストする

[Playwright MCP server][playwright-mcp-server] を使うと、Copilot が実際のブラウザーを操作できます。自分でアプリを操作して確認する代わりに、エージェントがページを開き、移動し、フィルターを適用して、その結果を読み取って説明します。会話を離れずに機能の動作を確認できます。

Playwright MCP server は、スクリーンショットではなくページの[アクセシビリティツリー][playwright-mcp-server]を使います。つまり、エージェントは支援技術と同じように、ボタン、リンク、リスト項目などの構造化されたラベル付き要素を基に動作を推論します。機能の簡易テストが、アクセシビリティの基本確認にもなります。

server を接続し、アプリケーションを起動した状態で、次のプロンプトを Copilot に送信してフィルタリング機能をテストします。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server を通じてブラウザーを起動し、各手順を実行して、確認結果を報告します。Issue の受け入れ基準と照らし合わせて報告を確認してください。問題があれば、プルリクエストを作成する前に追加の質問をしたり、コードを修正するよう依頼したりします。

> [!NOTE]
> このテストには、`http://localhost:4321` でアプリが実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送る前にもう一度起動してください。Copilot が Playwright MCP server を初めて使うとき、ブラウザーのダウンロードが必要になる場合があります。ブラウザーがないと報告された場合は、`npx playwright install chromium` を実行して再試行するよう依頼してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認したので、チームがレビューできるようプルリクエスト (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. codespace で **Source Control** パネルに移動し、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを使ってコミットメッセージを生成します。

   ![Copilot が変更したファイルを表示する Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択して、ブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub コマンドラインインターフェイス (CLI) を使うなど、プルリクエストを作成する方法はいくつかあります。GitHub Copilot を使っているので、PR の作成も依頼しましょう。Copilot は関連する Issue を見つけ、PR と関連付けられます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを始めます。
2. エージェント選択メニューで **Agent** が選択されていることを確認し、Copilot が GitHub のツールを使えるようにします。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、情報の取得や操作を Copilot に許可します。GitHub のツールを初めて使うときは、GitHub への認証を求められる場合があります。画面の指示に従ってください。
5. Copilot が Issue を検索し、正しい Issue を見つけて PR を作成することを確認します。
6. Copilot が作成したリンクを選択してプルリクエストを確認します。ただし、**まだマージしないでください**。

## まとめと次のステップ

お疲れさまでした。この演習では、次のことを行いました。

- Model Context Protocol (MCP) とは何か、MCP server が新しいツールで Copilot を拡張する方法を学びました。
- Playwright MCP server をワークスペースに追加しました。
- ブラウザーでフィルタリング機能を手動テストするために使いました。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成しました。

MCP server を使って機能を*テスト*しましたが、Copilot を拡張する方法は MCP だけではありません。次は、アクセシビリティレビューなど、特定の作業を効率化する[カスタムエージェント][next-lesson]を作成します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
