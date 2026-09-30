---
title: 【Android】PWA版SpotifyがPCレイアウトになる問題の解決法
date: 2026-09-30 18:30 0900
categories: [Android]
tags: [Spotify,PWA]
---

AndroidでSpotifyをPWAで使おうとすると、デスクトップ版のレイアウトで表示されてしまいます。

![PWA PC mode](/assets/articles/2026-09-30-pwa-pc.jpg){: w="200" h="400" }

これは、PWAとしてインストールする際に付与されるクエリパラメータ `utm_source=pwa_install` が原因のようです。
[Web Player/PWA no longer responsive - doesn't render in car mode/mobile layout on Phone](https://community.spotify.com/t5/Other-Podcasts-Partners-etc/Web-Player-PWA-no-longer-responsive-doesn-t-render-in-car-mode/td-p/7117493)

以下の方法により、スマホ用のレイアウトで表示できるようになったので紹介します。

![PWA phone mode](/assets/articles/2026-09-30-pwa.jpg){: w="200" h="400" }

## 解決法
### Google Chrome
1. ChromeでSpotifyを開き、`ホーム画面に追加`でPWAをインストール
2. [Shortcut Maker](https://play.google.com/store/apps/details?id=rk.android.app.shortcutmaker)というアプリをインストール 
3. アプリを開き、アクティビティで`H2OTransparentLauncherActivity`を検索し、Spotifyを選択
4. 詳細オプションで以下を設定  
    データ
    ```text
    https://open.spotify.com
    ```
5. ショートカットを作成


### Firefox
1. FirefoxでSpotifyを開き、`ホーム画面にアプリを追加`でPWAをインストール  
2. [Shortcut Maker](https://play.google.com/store/apps/details?id=rk.android.app.shortcutmaker)というアプリをインストール  
3. アプリを開き、アクティビティで`org.mozilla.fenix.IntentReceiverActivity`を検索、Firefoxを選択
4. 詳細オプションで以下を設定
    - アクション
    ```text
    mozilla.components.feature.pwa.VIEW_PWA
    ```
    - パッケージ名
    ```text
    org.mozilla.firefox
    ```
    - クラス名
    ```text
    org.mozilla.fenix.IntentReceiverActivity
    ```
    - データ
    ```text
    https://open.spotify.com/?utm_source=pwa_install
    ```
    - 追加を編集から
        - キー
        ```text
        mozilla.components.feature.pwa.EXTRA_URL_OVERRIDE
        ```
        - 値
        ```text
        https://open.spotify.com/
        ```
        - データ型 `String`
    - ウィジェットショートカットをON  
5. ショートカットを作成

