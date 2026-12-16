---
title: Docker × SpringBoot 環境構築
tags:
  - Java
  - SpringBoot
  - Docker
private: false
updated_at: '2026-12-16T11:31:05+09:00'
id: 7327d2d4bab3deadcadf
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

Dockerを利用したSpring Bootの開発環境を構築したので、その手順をまとめました。\
Spring Initializrで作成したSpring BootプロジェクトをDocker上で動作させ、データベースとの接続やコード変更時の自動反映を確認するところまで紹介します。

## 1. 開発環境

| 項目 | 技術 |
| --- | --- |
| OS | macOS |
| 言語 | Java 21 |
| フレームワーク | Spring Boot 4.2.0 |
| ビルドツール | Gradle |
| コンテナ環境 | Docker |
| コンテナ管理 | Docker Compose |
| データベース | PostgreSQL |

※ Docker Desktopがインストールされ、Docker Composeを利用できる状態であることを前提とします。

## 2. Spring Bootプロジェクトの作成

### 2.1. Spring Initializrを開く

まずは、Spring Initializrを使用してSpring Bootの初期プロジェクトを作成します。

Spring Initializrは、Spring Bootアプリケーションのひな形を生成できるWebサービスです。\
Javaのバージョンやビルドツール、プロジェクト名、使用するライブラリなどを指定できます。

[Spring Initializr](https://start.spring.io/)

### 2.2. Project（ビルドツール）

Projectでは、プロジェクトで使用するビルドツールを選択します。

| ツール | 用途 |
| --- | --- |
| Maven | Mavenを使ってビルドする |
| Gradle - Groovy | GradleをGroovy形式で設定する |
| Gradle - Kotlin | GradleをKotlin形式で設定する |

ビルドツールとは、Javaのソースコードのコンパイルやライブラリの取得、依存関係の管理、テストの実行、JARファイルの作成などを自動化するツールです。

今回は **Gradle - Groovy** を選択します。

### 2.3. Language（言語）

Spring Bootでは、主にJava・Kotlin・Groovyを利用できます。

| 項目 | 意味 |
| --- | --- |
| Java | 業務システムやWebアプリケーションなど、幅広い開発で使われるプログラミング言語 |
| Kotlin | Javaとの相互運用性があり、簡潔な記述ができるプログラミング言語 |
| Groovy | Javaと親和性があり、柔軟な記述ができるプログラミング言語 |

今回は **Java** を選択します。

### 2.4. Spring Boot（バージョン）

Spring Bootのバージョンを選択します。

Spring Bootには、JavaのLTSのように「LTS」と明示されたバージョン区分はありません。利用する際は、サポート状況や利用するJavaのバージョン、ライブラリとの互換性を確認したうえで、安定版を選択してください。

本記事では、プロジェクト作成時に使用した **4.2.0** を例として説明します。

### 2.5. Project Metadata

Project Metadataでは、プロジェクトの基本情報を設定します。

#### Group（グループID）

プロジェクトを識別するための名前空間です。一般的には、組織のドメイン名を逆順にした形式を使用します。

例えば、ドメインが `example.co.jp` の場合は、次のように設定します。

```text
jp.co.example
```

今回は `com.example` とします。

#### Artifact（アーティファクトID）

プロジェクトそのものを識別する名前です。

例えば、Todoアプリケーションであれば、`todoapp` のように設定します。

今回は `demo` とします。

#### Package name（パッケージ名）

Javaのクラスを分類・管理するための名前です。

例えば、`com.example.todoapp` と設定すると、ソースコードは次のようなディレクトリ構成になります。

```text
src/
└── main/
    └── java/
        └── com/
            └── example/
                └── todoapp/
                    └── TodoAppApplication.java
```

Javaのパッケージ名は、通常すべて小文字で記述します。

また、Spring Bootでは、メインクラスのパッケージを基準にコンポーネントスキャンなどが行われます。そのため、ControllerやServiceなどのクラスも、メインクラスのパッケージ配下に配置するのが基本です。

今回は `com.example.demo` とします。

#### Packaging（パッケージ形式）

アプリケーションをどの形式でビルドするかを選択します。

| 項目 | 説明 |
| --- | --- |
| JAR | JavaアプリケーションをJAR形式にする |
| WAR | WebアプリケーションをWAR形式にする |

JARとWARは、どちらもZIP形式をベースとしたアーカイブ形式です。\
JARはJavaアプリケーションやライブラリなどに広く使われ、Spring Bootでは実行可能なJARとして単体起動できます。\
WARはWebアプリケーションの配布形式で、アプリケーションサーバーにデプロイする構成などで利用されます。

今回は **JAR** を選択します。

#### Configuration（設定ファイル形式）

Spring Bootの設定ファイル形式を選択します。

| 項目 | ファイル名 | 説明 |
| --- | --- | --- |
| Properties | `application.properties` | キーと値で設定を記述する |
| YAML | `application.yml` | 階層構造で設定を記述できる |

例えば、同じ設定をそれぞれの形式で記述すると、次のようになります。

```properties:application.properties
server.port=8080

spring.datasource.url=jdbc:postgresql://localhost:5432/test
spring.datasource.username=postgres
```

```yaml:application.yml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/test
    username: postgres
```

今回は、階層構造を把握しやすい **YAML** を選択します。

### 2.6. Java Version

使用するJavaのバージョンを選択します。

Javaには長期サポート（LTS）対象のバージョンがあります。利用するSpring Bootのバージョンとの互換性を確認したうえで選択してください。

今回は **Java 21** を使用します。

### 2.7. プロジェクトの生成

設定が完了したら、GENERATEボタンをクリックします。設定内容を反映したプロジェクトがZIP形式でダウンロードされます。

## 3. Docker環境の構築

ここからは、Spring BootアプリケーションをDockerコンテナ上で実行するための環境を構築します。

今回は、次の3つをそれぞれ独立したコンテナとして管理します。

| コンテナ | 役割 |
| --- | --- |
| app | Spring Bootアプリケーションの実行 |
| compiler | Gradleによる継続的なコンパイル |
| db | PostgreSQLデータベース |

`app` と `compiler` を分ける理由は、開発中のコンパイル処理とアプリケーションの実行を別々に管理するためです。\
後述するGradleのContinuous Buildを利用し、ソースコードの変更をコンパイル結果に反映させます。

### 3.1. プロジェクト用ディレクトリの作成

ターミナルを開き、プロジェクトを管理するディレクトリを作成します。

```sh
mkdir spring-boot-demo
cd spring-boot-demo
```

以降のファイルは、このディレクトリを起点に作成します。

### 3.2. Spring Bootプロジェクトを配置する

この操作は、`spring-boot-demo`ディレクトリに移動した状態で実行してください。

Spring InitializrからダウンロードしたZIPファイルを解凍し、生成されたプロジェクトのディレクトリ名を`app`に変更します。

例えば、ZIPファイルが`~/Downloads/demo.zip`にある場合は、次のように操作します。

```sh
unzip ~/Downloads/demo.zip -d ~/Downloads/
mv ~/Downloads/demo ./app
```

### 3.3. compose.ymlの作成

プロジェクトのルートディレクトリに`compose.yml`を作成します。

```sh
touch compose.yml
```

作成したファイルに、以下を記述します。

```yaml
services:
  app:
    build:
      context: ./app
      dockerfile: Dockerfile
    container_name: spring-boot-demo
    ports:
      - "8080:8080"
    volumes:
      - ./app:/app
      - gradle_cache:/root/.gradle
    environment:
      SPRING_DATASOURCE_URL: ${DB_URL}
      SPRING_DATASOURCE_USERNAME: ${DB_USER}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 60s
    depends_on:
      db:
        condition: service_healthy

  compiler:
    build:
      context: ./app
      dockerfile: Dockerfile
    container_name: spring-boot-demo-compiler
    command:
      ["./gradlew", "--project-cache-dir", "/tmp/gradle-project-cache", "--continuous", "classes"]
    volumes:
      - ./app:/app
      - build_gradle_cache:/root/.gradle

  db:
    image: postgres:17
    container_name: spring-boot-demo-db
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      TZ: Asia/Tokyo
    volumes:
      - postgres_db:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "${DB_USER}", "-d", "${DB_NAME}"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  gradle_cache:
  build_gradle_cache:
  postgres_db:
```

この設定では、`app`・`compiler`・`db`の3つのサービスを定義しています。

- `app`：Spring Bootアプリケーションを起動します。
- `compiler`：GradleのContinuous Buildを利用して、ソースコードの変更を検知し、コンパイルします。
- `db`：PostgreSQLを起動し、データを名前付きボリュームに保存します。

`depends_on`では、`db`のヘルスチェックが正常になってから`app`を起動するようにしています。

なお、このComposeファイルは開発環境向けの設定です。\
本番環境では、開発用のボリュームマウントやContinuous Buildなどを分離して管理することをおすすめします。

### 3.4. 環境変数の設定

続いて、コンテナで使用する環境変数を設定します。

プロジェクトのルートディレクトリに`.env`ファイルを作成します。

```sh
touch .env
```

以下の内容を記述します。

```env
DB_URL=jdbc:postgresql://db:5432/spring-boot-demo
DB_NAME=spring-boot-demo
DB_USER=postgres
DB_PASSWORD=password
```

これらは、PostgreSQLの初期設定とSpring Bootからの接続に使用する値です。

`DB_URL`のホスト名には`localhost`ではなく`db`を指定しています。これは、Composeネットワーク内ではサービス名を使ってコンテナ間通信ができるためです。

なお、ここで設定しているパスワードは開発用のサンプルです。実際のパスワードを使用する場合は、Gitなどのバージョン管理システムに`.env`をコミットしないようにしてください。

### 3.5. Dockerfileの作成

次に、Spring Bootプロジェクトの`app`ディレクトリ直下にDockerfileを作成します。

```sh
touch app/Dockerfile
```

以下の内容を記述します。

```dockerfile
FROM eclipse-temurin:21-jdk

WORKDIR /app

COPY . .

RUN chmod +x gradlew

EXPOSE 8080

CMD ["./gradlew", "bootRun", "--no-daemon"]
```

このDockerfileでは、Java 21の実行環境をベースに、Gradle Wrapperを利用してSpring Bootアプリケーションを起動します。

## 4. Spring Bootの設定

### 4.1. build.gradleの変更

続いて、`app`ディレクトリ直下にある`build.gradle`を開きます。

Spring Initializrで生成した初期状態では、依存関係は次のようになっています。

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}
```

Spring BootでWebアプリケーションを開発し、データベースと連携するためには、用途に応じたライブラリを追加する必要があります。

Gradleでは、`dependencies`ブロックに必要なライブラリを記述することで依存関係を管理できます。

今回は、Webアプリケーションの開発、データベースとの連携、開発時の利便性向上などを目的として、`dependencies`ブロックを以下のように変更します。

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-webmvc'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    developmentOnly 'org.springframework.boot:spring-boot-devtools'
    runtimeOnly 'org.postgresql:postgresql'
    testImplementation 'org.springframework.boot:spring-boot-starter-webmvc-test'
    testImplementation 'org.springframework.boot:spring-boot-starter-data-jpa-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}
```

各ライブラリの役割は以下のとおりです。

| ライブラリ | 役割 |
| --- | --- |
| `spring-boot-starter-webmvc` | Webアプリケーションの開発に使用 |
| `spring-boot-starter-data-jpa` | JPAを利用したデータベース操作に使用 |
| `spring-boot-devtools` | 開発時の自動再起動などをサポート |
| `postgresql` | PostgreSQLに接続するためのJDBCドライバ |
| `spring-boot-starter-webmvc-test` | Web関連のテストに使用 |
| `spring-boot-starter-data-jpa-test` | JPA関連のテストに使用 |

### 4.2. Dockerコンテナの起動

ここまで設定できたら、Dockerでアプリケーションを起動します。

プロジェクトのルートディレクトリで、以下のコマンドを実行してください。

```sh
docker compose up -d --build
```

コンテナの起動状態は、次のコマンドで確認できます。

```sh
docker compose ps
```

`app`と`db`が正常に起動し、`compiler`がコンパイル処理を待ち受けている状態になれば、基本的な環境構築は完了です。

起動ログを確認したい場合は、次のコマンドを実行します。

```sh
docker compose logs -f
```

## 5. 動作確認

最後に、Spring BootアプリケーションからPostgreSQLへ接続できることと、APIが正常に動作することを確認します。

### 5.1. APIの実装

`DemoApplication.java`を開きます。

初期状態では、次のようになっています。

```java:DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

  public static void main(String[] args) {
    SpringApplication.run(DemoApplication.class, args);
  }
}
```

このクラスに、データベース接続を確認するためのAPIを追加します。

```java:DemoApplication.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@SpringBootApplication
@RestController
public class DemoApplication {

  @PersistenceContext
  private EntityManager entityManager;

  public static void main(String[] args) {
    SpringApplication.run(DemoApplication.class, args);
  }

  @GetMapping("/health")
  public Map<String, String> health() {
    entityManager.createNativeQuery("SELECT 1").getSingleResult();

    return Map.of(
      "status", "UP",
      "database", "CONNECTED"
    );
  }
}
```

`/health`にGETリクエストを送ると、`JPA`を使ってPostgreSQLにSQLを実行します。

データベースへの接続に成功した場合は、ステータスと接続状態をJSON形式で返します。

### 5.2. APIの動作確認

コードを保存したら、次のコマンドを実行します。

```sh
curl http://localhost:8080/health
```

正常に動作していれば、以下のレスポンスが返されます。

```json
{
  "status": "UP",
  "database": "CONNECTED"
}
```

このレスポンスが確認できれば、Spring Bootアプリケーションの起動とPostgreSQLへの接続ができています。

### 5.3. ホットリロードの確認

最後に、コードの変更が自動的に反映されるか確認します。

今回の構成では、`compiler`コンテナがGradleのContinuous Buildによってソースコードの変更を検知し、コンパイルを実行します。

一方、`app`コンテナではSpring Boot DevToolsを利用しています。コンパイル後のクラスファイルの変更を検知すると、アプリケーションの再起動が行われます。

例えば、`/health`のレスポンスを一時的に変更して保存し、再度APIを呼び出してみてください。

```sh
curl http://localhost:8080/health
```

変更後のレスポンスが返ってくれば、ホットリロードの動作確認は完了です。

## さいごに

今回は、Dockerを利用したSpring Bootの開発環境を構築しました。\
今回の環境構築で特に苦労したのは、Docker上でのホットリロードの実現です。\
通常のローカル環境であればSpring Boot DevToolsを利用することで比較的簡単に実現できますが、Docker環境ではコンパイル処理やファイルの変更検知なども考慮する必要があります。\
今回は、アプリケーションの実行とコンパイル処理を別々のコンテナに分けることで、この問題に対応しました。\
DockerとSpring Bootを組み合わせた開発環境を構築する際の参考になれば幸いです。
