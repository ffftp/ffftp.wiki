# ffftpのビルド方法

## 環境
- Windows 8.1以降
  - .NET Framework 3.5
- Visual Studio 2019
  - Workloads
    - Desktop development with C++
      - MSVC v142 - VS 2019 C++ x64/x86 build tools (v14.28+) (except xp)
      - MSVC v142 - VS 2019 C++ x64/x86 build tools (v14.26) (xp only)
      - Windows 10 SDK (10.0.19041.0)
  - Individual components
    - Git for Windows
    - MSBuild
  - Language packs
    - English
- Boost.Regex
  - vcpkg (xp only)
- Wix Toolset Visual Studio 2019 Extension

### Windowsについて
x64版ffftpをビルドするためにはx64版Windowsが必要です。boostが原因です。

インストーラープロジェクトのビルドには[.NET Framework 3.5が必要](https://github.com/wixtoolset/issues/issues/5523)です。標準でインストールされていないので注意してください。ただし、.NET Framework 3.5が未インストールであってもビルドに支障ない場合もあるようです。

### Visual Studio 2019について
v14.28以降が必要です。Updateを適用し最新版を使用してください。

MSVC v142 - VS 2019 C++ x64/x86 build toolsとWindows 10 SDKは順次バージョンが上がるため、記載のものでなく最新のものを選択してください。

Updateを適用し最新版を使用してください。大事なことなので二回言いました。

なお、xpブランチは最新版でもビルドは可能ですが、xpで動作させるためには最新版を削除し、v14.26を選択する必要があります。

### Boost.Regex
正規表現エンジンとしてBoost.Regexを使用しています。これは標準ライブラリ`<regex>`にパフォーマンス上の問題があるためです。

masterブランチでは、git submoduleにより統合されているため、特別な手順は不要です。

xpブランチでは、Boost.Regexの組み込みにvcpkgを使用します。[vcpkg](https://github.com/microsoft/vcpkg)のドキュメントに従い導入してください。boost.regexを利用するためにffftp用にコンパイルオプションを指定する必要があります。次章ビルド方法に従ってください。

## ビルド方法
ffftpのリポジトリが`C:\Path\to\ffftp`、vcpkgのリポジトリが`C:\Path\to\vcpkg`と仮定します。適宜読み替えてください。
**Developper PowerShell for VS 2019** 上で次のコマンドを実行します。
```
PS C:> git clone --recursive https://github.com/ffftp/ffftp.git C:/Path/to/ffftp
PS C:> cd C:\Path\to\ffftp
```
xpブランチではvcpkgでboost-regexのインストールを行います。
```
PS C:\Path\to\ffftp> C:\Path\to\vcpkg\vcpkg.exe integrate install
PS C:\Path\to\ffftp> C:\Path\to\vcpkg\vcpkg.exe --overlay-triplets=vcpkg/triplets install boost-regex:x86-windows-ffftp boost-regex:x64-windows-ffftp
```
ffftpをビルドします。
```
PS C:\Path\to\ffftp> MSBuild ffftp.sln /p:Configuration=Release /p:Platform=Win32
PS C:\Path\to\ffftp> MSBuild ffftp.sln /p:Configuration=Release /p:Platform=x64
```

コンパイルの後、インストーラーが作成されます。`Release`ディレクトリに`ffftp-x86.msi`、`ffftp-x86.zip`、`ffftp-x64.msi`、`ffftp-x64.zip`が生成されます。

## 開発
Visual Studioで`ffftp.sln`を開いてください。

インストーラープロジェクトを参照するためには拡張機能の[Wix Toolset Visual Studio 2019 Extension](https://marketplace.visualstudio.com/items?itemName=WixToolset.WixToolsetVisualStudio2019Extension)をインストールする必要があります。

`char*`の文字コードはWindows標準のANSI（日本語ではShift-JIS）ではなくUTF-8となっています。現在、`char8_t`は使われておらず、UTF-8文字列は順次`std::wstring`に移行中です。