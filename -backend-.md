## Laravelのディレクトリ構成

ひとまず頭に入れておくのは以下5つのディレクトリとファイルでOK

### .envファイル
環境設定やDatabaseの設定を行うファイル。
Database接続時の環境変数もこのファイルで定義する


### /config/app.php
アプリケーションの基本設定を行うところ

### /routes/web.php
Routingの定義はここに書く
api.phpもここに書く

### /resource/views/...
Web ViewやHtmlなど要素を設定するところ
`.blade.php`ファイルをよく使う

### /app/Http/Controllers/...
Controllerやmodelを設定するところ




