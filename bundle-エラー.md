## バージョン
ruby 2.1.2
rails 3216

## やってみる
```code
$ cd kanban-list
$ bundle
```

```
Gem files will remain installed in /Users/kodama/.rvm/gems/ruby-2.1.2/gems/bcrypt-ruby-3.1.2 for inspection.
Results logged to /Users/kodama/.rvm/gems/ruby-2.1.2/extensions/x86_64-darwin-13/2.1.0-static/bcrypt-ruby-3.1.2/gem_make.out
An error occurred while installing bcrypt-ruby (3.1.2), and Bundler cannot continue.
Make sure that `gem install bcrypt-ruby -v '3.1.2'` succeeds before bundling.
```

ググってみたら以下をしろと
http://stackoverflow.com/questions/37602947/bcrypt-ruby-3-1-2-gemextbuilderror-error-failed-to-build-gem-native-extens
```code
$ brew install coreutils
```

Xcodeのライセンスがなんたらって言われたので
```code
$ sudo xcodebuild -license
```

改めて
```code
$ brew install coreutils
```

通った！

再び
```code
$ bundle
```

通った。DB作って起動
```code
$ rake db:migrate
$ rails s
```

http://localhost:3000 

ruby 2.1.2 が入っている環境では上記で動く。

## ruby 2.2.2 でやってみる
rvm などで ruby 2.2.2 をインストールしとく
Gemfile の ruby のところを 2.2.2 にする

```
ruby '2.2.2'
```

bundle してみる

エラーになっちゃった

あった
http://qiita.com/ooyabuh/items/32e7086917e29356b532

```code
$ gem install libv8 -v '3.16.14.3' -- --with-system-v8
```

次は sqlite でエラー

https://gist.github.com/zzak/695d1e25ec13d62ca671
```code
$ bundle update sqlite3
```

次は therubyracer でエラー

おっと、下のサイトを見ると v8との絡みらしい。
http://qiita.com/ganta/items/53f616b48e94d989952f

```code
$ bundle update libv8
```

sqlite で再びエラーになったので アップデートしてみる
```code
$ bundle update sqlite3
```

通った！

```code
$ rake db:migrate
```

おっと、予想外にエラー

以下によると Gemfile に gem 'test-unit' が必要らしい
http://stackoverflow.com/questions/13828889/rails-3-heroku-cannot-load-such-file-test-unit-testcase-loaderror

適当な箇所に入れてリトライ
```code
gem 'jpmobile-terminfo'
gem 'test-unit'

group :development, :test do
```

警告は残るけどとりあえず通った！

```code
$ rails s
```

動作も問題なさそう


## heroku で試す
```
$ heroku create hogehoge
```

heroku に push 後、 heroku run rake db:migrate したけど、アクセスしてみるとエラー。

heroku logs で見てみる

pgのエラーっぽい。以下を試してみる
http://stackoverflow.com/questions/5450930/heroku-postgres-error-pgerror-error-relation-organizations-does-not-exist

```
$ heroku run rake db:reset
$ heroku run rake db:migrate
$ heroku restart
```

動いた！ 