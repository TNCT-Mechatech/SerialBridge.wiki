## インストール
* プロジェクトでgit管理を既に用いている場合     
submoduleとして利用します
    1. プロジェクトディレクトリに移動します
    2. terminalで以下のコマンドを実行しsubmoduleとしてクローンします
    ```shell
    git submodule add https://github.com/TNCT-Mechatech/SerialBridge SerialBridge
    echo 'commit'
    git add SerialBridge
    git commit -m 'Add SerialBridge as a module'
    ```
* プロジェクトにgitを利用していない場合
    1. プロジェクトディレクトリに移動します
    2. terminalで以下のコマンドを実行しレポジトリをクローンします
    ```
    git clone https://github.com/TNCT-Mechatech/SerialBridge
    ```
* 最後にmake allをして静的ライブラリを生成して、リンクさせます
    1. SerialBridgeディレクトリに移動します
    2. makeコマンド(下記)により、静的ライブラリを生成します
    ```shell
    make all
    ```
    3. ビルド時
    * CMakeを用いる場合は、CMakeLists.txtに以下のコードを追加
    ```cmake
    target_link_libraries(YOUR_PROJECT_NAME ${CMAKE_SOURCE_DIR}/SerialBridge/bin/libSerialBridge.a)
    target_include_directories(YOUR_PROJECT_NAME KEYWORD ${CMAKE_SOURCE_DIR}/SerialBridge/bin/libSerialBridge.a)
    ```  
    KEYWORDにはPUBLIC/PRIVATE/INTERFACEが入る。  
    ターゲットのみが必要とするのならPRIVATE,ターゲットおよびターゲットに依存するターゲットが必要とする場合はPUBLIC,ターゲットに依存するターゲットが必要とする場合はINTERFACEを使う。
## 使う
READMEに書いてある方法で使うことが可能。