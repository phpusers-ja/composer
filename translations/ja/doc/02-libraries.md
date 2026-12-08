# ライブラリ

この章ではライブラリをComposerでインストールできるようにする方法を学びます。

## 全てのプロジェクトはパッケージである

`composer.json`をディレクトリに配置した時点で、そのディレクトリはパッケージとなります。
[`require`](04-schema.md#require)をプロジェクトに追加すると、他のパッケージに依存したパッケージを作っていることになります。
プロジェクトとライブラリの唯一の違いは、プロジェクトは名前のないパッケージだということです。

インストール可能なパッケージを作成するためには命名する必要があります。
`composer.json`に[`name`プロパティ](04-schema.md#name)を追加してください。

```json
{
    "name": "acme/hello-world",
    "require": {
        "monolog/monolog": "1.0.*"
    }
}
```

この例では、プロジェクト名は`acme/hello-world`です。
`acme`はベンダー名です。
ベンダー名を与えることは必須です。

> **注意：**
> もしベンダー名に何をつけていいか分からない場合は、大抵は自分のGitHubの利用者名をつけるといいでしょう。
> パッケージ名は全て小文字でなければならず、単語の区切りはダッシュにするのが慣習です。

## ライブラリのバージョン

まず間違いなくgit, svn, hg, fossilといった何らかの類のバージョン管理システムを使ってライブラリを管理することでしょう。
こうした場合、ComposerはVCSからバージョンを推定するので`composer.json`ファイルではバージョンを指定すべきでは**ありません**（ComposerがVCSのブランチとタグを使ってバージョン制約を解決する方法について学ぶためには[バージョンについての記事](articles/versions.md)を参照してください）。

パッケージの管理を手作業でしている（つまりVCS無しの）場合、`composer.json`ファイルに`version`値を加えて、バージョンを明示的に指定する必要があるでしょう。

```json
{
    "version": "1.0.0"
}
```

> **補足：** VCSに埋め込まれているバージョンを加えた場合、バージョンはタグ名と干渉することでしょう。
そうするとComposerはバージョン値を決定できなくなります。

### VCSのバージョン管理

ComposerはVCSのブランチとタグの機能を使って[`require`](04-schema.md#require)フィールドで指定したバージョン制約を特定のファイルの集まりに至るまで解決します。
利用できる妥当なバージョンを決定する際、Composerは全てのタグとブランチを見て、それらの名前を内部的なオプションの一覧に翻訳し、それから与えられたバージョン制約に対して照合します。

Composerがタグとブランチを扱う方法とパッケージのバージョン制約を解決する方法についての詳細は、[バージョン](articles/versions.md)の記事をお読みください。

## 固定ファイル

ご自身のライブラリについて、 **`composer.lock`ファイルをコミットすることが推奨されます。**
これにより、チームが常に同じ依存関係の版に対してテストする助けになり、伝播してくるサプライチェーン攻撃を防止することに役立つことがあります。
というのも、新しく公開された（悪意のある可能性のある）依存関係の版は、陽に更新しない限りは、CIや開発環境へ取り込まれないので。

この保護はライブラリ自体の作業のみを押さえるものです。
固定ファイルには、そのライブラリに依存するプロジェクトには効果がなく、制約の許す限りどんな版であれインストールします。
したがって`export-ignore`を使ってdistアーカイブから除外できるのですが、そのことは[軽量の配布パッケージ](#light-weight-distribution-packages)を参照。

利用者が固定された版を得ることはないので、固定ファイルを最新にし続け、また`composer update`（そして`composer update
--prefer-lowest`）つきでCIジョブを走らせて、新しいリリースから壊れるかどうかや、低すぎる下界条件を捕捉すること。
これらのジョブは固定されない版をインストールするので、[冷却期間](06-config.md#cooldown)を構成することを検討され、機密情報や（例えばリポジトリへの）書き込み許可へのアクセスを与えず、構築やリリースのどの工程でも`composer
update`を走らせないこと。

## VCSに公開する

`composer.json`ファイルを含むVCSリポジトリ（バージョン管理システム、例えばgit）があれば、ライブラリは既にcomposerでインストール可能です。
この例ではGitHubで`acme/hello-world`ライブラリを`github.com/username/hello-world`として公開するとしましょう。

それでは`acme/hello-world`パッケージのインストールを試すために、ローカルに新しいプロジェクトを作成しましょう。
私たちはそれを`acme/blog`と呼ぶことにします。
このブログは`acme/hello-world`に依存し、更に`monolog/monolog`に依存するとします。
以下の`composer.json`を含む新しい`blog`ディレクトリを作成することで達成されます。

```json
{
    "name": "acme/blog",
    "require": {
        "acme/hello-world": "dev-master"
    }
}
```

名前はこの場合必須ではありません。
このブログをライブラリとして公開することはないからです。
ここではどの`composer.json`が説明されているのかを明確にするために加えられています。

このブログアプリに依存物`hello-world`の所在を知らせる必要があります。
これにはパッケージのリポジトリ指定をこのブログの`composer.json`に追加します。

```json
{
    "name": "acme/blog",
    "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/username/hello-world"
        }
    ],
    "require": {
        "acme/hello-world": "dev-master"
    }
}
```

パッケージリポジトリの挙動や他にどのようなタイプが利用できるかについての詳細は、[リポジトリ](05-repositories.md)を参照してください。

以上です。
これでComposerの[`install`](03-cli.md#install--i)コマンドを実行すれば依存関係をインストールできます！

**まとめ：**
`composer.json`を含むあらゆるgit/svn/hg/fossilリポジトリは、[`require`](04-schema.md#require)フィールドでパッケージリポジトリを指定して依存関係を宣言することで、プロジェクトに追加できます。

## Packagistに公開する

よろしい、今やパッケージを公開できるようになりました。
しかし、毎回VCSリポジトリを指定するのは厄介なことです。
全ての利用者にそんなことはさせたくないでしょう。

`monolog/monolog`のためのパッケージリポジトリを指定しなかったこととにお気付きかもしれません。
どのような仕組みなのでしょうか？
答えはPackagistです。

[Packagist](https://packagist.org/)はComposerの主眼のパッケージリポジトリで、 既定で有効になっています。
Packagistで公開されている全てのものは自動的にComposerで利用可能です。
[monologはPackagistにある](https://packagist.org/packages/monolog/monolog)ので、追加のリポジトリ指定なくして依存できるのです。

`hello-world`を世界に共有したければ、同様にPackagistに公開するのが良いでしょう。

[Packagist](https://packagist.org)を開いて"Submit"ボタンを押します。
まだサインアップしていなかったらその旨の表示がされます。
それからVCSリポジトリのURLを送信できます。
送信した時点でPackagistはクローリングを始めます。
完了すると、パッケージは誰でも使えるようになります！

## 軽量配布パッケージ

有用でない情報は普通、配布パッケージに含めない方が良いでしょう。
これには`.github`ディレクトリ、嵩張る例、テストデータなどがあります。

`.gitattributes`ファイルは`.gitignore`のようなgit固有のファイルです。
またライブラリの根幹ディレクトリにあります。
これが存在してgitで追跡されているとき、局所的な構成と大域的な構成（それぞれ`.git/config`と`~/.gitconfig`）がオーバーライドされます。

zipの配布パッケージが肥大化させる望ましくないファイルが入らないようにするには、`.gitattributes`を使ってください。

```text
// .gitattributes
/demo export-ignore
phpunit.xml.dist export-ignore
/.github/ export-ignore
/composer.lock export-ignore
```

生成されたzipファイルを手作業で調べて確認するには、次のようにします。

```shell
git archive branchName --format zip -o file.zip
```

> **補足：**
> ファイルはgitで追跡されたままであり、zipの配布物に含まれていないだけです。
> これはdist（タグ付けされたリリース）でインストールしたパッケージでのみ機能します。
> 配布元はGitHub、GitLab、BitBucketがあります。

## セキュリティ勧告

脆弱性がご自身で管理するライブラリに存在するとき、その脆弱性を直して新しいリリースを公開できます。
リポジトリを見ている利用者はリリースに気づくかもしれませんが、ほとんどの人は、その潜んでいる脆弱性を直すために更新する必要があることを知らないでしょう。

### 勧告についてどう利用者は通知を受けるか

Composerはすべての依存関係についてのセキュリティ勧告を構成されたリポジトリから取得しますが、このリポジトリはほとんどのパッケージに関して[packagist.orgのAPI](https://packagist.org/apidoc#list-security-advisories)を意味します。
これが発生するのは利用者が`composer audit`を走らせるときですが、`composer
update`、`require`、`remove`の最中もそうであり、これらは既定で勧告で影響を受けるとされる版のインストールを拒否するものです（[方針](06-config.md#policy)の構成を参照）。

Packagistは複数の源泉からセキュリティ勧告を収集します。

- [GitHubセキュリティ勧告](#creating-and-publishing-an-advisory-on-github)
- [FriendsOfPHPのセキュリティ勧告](#registering-an-advisory-with-friendsofphp)

リポジトリ自体から公開された勧告は取得しません。

### GitHubでの勧告の作成と公開

GitHubを使ってライブラリのコードをホストしているなら、リポジトリのセキュリティのタブから[セキュリティ勧告を作成](https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/creating-a-repository-security-advisory)できます。

これにより結果として一意なurlとこの勧告を参照するために使えるGHSA-IDが得られます。
なお、ライブラリの使用者が直ちに通知を受けるわけでは「ない」ことにご留意ください。

### GitHubセキュリティ勧告がどう拾われるか

いったんGitHubでセキュリティ勧告を[作成して公開](#creating-and-publishing-an-advisory-on-github)したら、[GitHub勧告データベース](https://github.com/github/advisory-database)に自動で出現する「かも」しれません。
文書によれば、「GitHubは公開されたセキュリティ勧告を1つ1つ校閲します」とあり、[これには最大72時間掛かる可能性がある](https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/repository-security-advisories#dependabot-alerts-for-published-security-advisories)ことに言及していますが、こうした報告が手動で校閲されていることを考えれば、実際にはこれには著しく長く掛かるかもしれません。

`github/advisory-database`リポジトリにも`friendsofphp/security-advisories`リポジトリからの勧告が含まれます。
そうしたわけで、ご自身の勧告をそちらのリポジトリにも追加し、できるだけ早く確実に利用者の目に見える形にすることを推奨します。

### FriendsOfPHPで勧告を登録

`friendsofphp/security-advisories`[リポジトリ](https://github.com/FriendsOfPHP/security-advisories)に勧告を追加するには、README中の手引きを使ってプルリクエストを送ってください。
ひとたびこのプルリクエストがマージされれば、packagist.orgはそのすぐ後に新しい勧告を同期します。

またこれは、最終的な結果として、まだ`github/advisory-database`になければ、勧告はそのリポジトリに落ち着くことになります。

### packagist.orgでの勧告の発見可能性を検証

あるセキュリティ勧告がPackagist.orgで既知のものかどうかを見るには、[セキュリティ勧告の検索](https://packagist.org/security-advisories/)でPKSA、CVE、GHSA
IDで検索できます。

### どうしてGitHubのDependabotがライブラリの勧告の利用者に通知しないのですか？

Dependabotは現在、`github/advisory-database`のみを勧告の源泉として使います。
公開された勧告がそこになければ、dependabotの契機になりません。
これを解決するには、勧告を[`friendsofphp/security-advisories`](#registering-an-advisory-with-friendsofphp)リポジトリへ公開すること。
そうすれば少なくともComposerは必ず警告し、また直ちに[私有Packagist](https://packagist.com)のような他の勧告のサービスにより拾われることになります。

&larr; [基本的な使い方](01-basic-usage.md) |  [コマンドラインインターフェース](03-cli.md) &rarr;
