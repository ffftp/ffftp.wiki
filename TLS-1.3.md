# TLS 1.3対応について

TLS 1.3は[Windows 10ではテスト目的で搭載](https://devblogs.microsoft.com/premier-developer/microsoft-tls-1-3-support-reference/)されています。[Windows 11では正式サポートされる見込み](https://docs.microsoft.com/en-us/windows/win32/secauthn/protocols-in-tls-ssl--schannel-ssp-)です。

現在、TLS 1.3を有効化すると（たとえTLS 1.2を使用したとしても）Session reuseが行われなくなることが判明しています。このため、Session reuseを要求するFTPサーバーには接続できなくなります。
この点を踏まえ、ffftpでは明示的にTLS 1.3を有効化していません。ただし、Windowsの設定を変更することでTLS 1.3を有効化することは可能です（一部バグがあり、次バージョンで修正します）。以降に設定方法を説明します。

## Windows 11

テスト目的で搭載されているものの、無効となっています。管理者用コマンドプロンプトで次のコマンドを実行することで有効化できます。

```
REG ADD "HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.3\Client" /v DisabledByDefault /t REG_DWORD /d 0
REG ADD "HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.3\Client" /v Enabled /t REG_DWORD /d 1
```

## Windows 10

テスト目的で搭載されているものの、無効となっています。管理者用コマンドプロンプトで次のコマンドを実行することで有効化できます。

```
REG ADD "HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.3\Client" /v DisabledByDefault /t REG_DWORD /d 0
REG ADD "HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.3\Client" /v Enabled /t REG_DWORD /d 1
```
