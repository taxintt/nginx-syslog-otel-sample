# nginx log → OpenTelemetry Collector (syslog exporter) sample

## 構成

```
nginx (access.log)
  │  shared volume (/var/log/nginx)
  ▼
otel-agent  (filelog receiver → syslog exporter / RFC5424 over TCP)
  │  tcp: otel-backend:54527
  ▼
otel-backend (syslog receiver → debug exporter)
  │
  ▼
stdout (docker compose logs otel-backend で確認)
```

- `otel-agent`: nginx の `access.log` を filelog receiver で読み、syslog exporter で `otel-backend` に送信する
- `otel-backend`: syslog receiver (TCP/54527) で受け取り、debug exporter で中身を stdout に出す

実環境では `otel-backend` の代わりに rsyslog / syslog-ng / Papertrail などの syslog エンドポイントに送る。

## 起動

```bash
docker compose up -d
```

## 動作確認

リクエストを投げて nginx のアクセスログを生成する。

```bash
curl http://localhost:8080/
curl http://localhost:8080/foo
```

otel-agent 側で filelog が読み取り、syslog exporter に流している様子を確認する。

```bash
docker compose logs -f otel-agent
```

otel-backend 側で syslog receiver が受け取ったログを確認する。

```bash
docker compose logs -f otel-backend
```

`debug` exporter (`verbosity: detailed`) によって、受信したログレコードの `body` に nginx アクセスログ 1 行が格納されていることが見える。

## 片付け

```bash
docker compose down -v
```

## ポイント

- syslog exporter は `endpoint` / `port` / `network` / `protocol` が主要設定。今回は `rfc5424` + `tcp` を使用。
- syslog exporter は送信するログの `appname` / `hostname` などを log attributes から読む。未設定だと空になるため、`attributes` processor で `nginx` / `nginx-agent` を注入している。
- `filelog` receiver はデフォルトで読み取った行を log record の `body` に入れるので、そのまま syslog `MSG` として送られる。
- **nginx 公式イメージは `/var/log/nginx/access.log` を `/dev/stdout` への symlink にしている**ため、そのパスに volume を被せても実ファイルは共有されない。本サンプルでは `/var/log/nginx-otel/` という別ディレクトリに書かせて bind mount (`./logs`) で otel-agent と共有している。
- **syslog exporter の `tls.insecure` はデフォルト `false` (TLS 有効)**。本サンプルの syslog receiver は平文 TCP なので `tls.insecure: true` で無効化している。忘れると受信側は TLS ClientHello のバイト列を syslog として解釈しようとして `expecting a priority value within angle brackets [col 0]` エラーが出続ける。
- **syslog exporter は RFC5424 の `MSG` 部を `attributes["message"]` からのみ取得する** (log record の `body` は見ない)。filelog receiver はデフォルトで読み取った行を `body` に入れるので、`copy` operator で `body` → `attributes.message` にコピーしないと syslog ヘッダだけで本文が空の出力になる。
