## Quick Lookのキャッシュクリアとリセット

    % qlmanage -r cache
    % qlmanage -r

## hostnameを変える

    % scutil --set HostName oppara-macbook

## キーリピート

### High Sierra, El Capitan

    % defaults write NSGlobalDomain InitialKeyRepeat -int 12
    % defaults write NSGlobalDomain KeyRepeat -int 1
    % defaults write -g ApplePressAndHoldEnabled -bool false

### Sierra


    % defaults write -g InitialKeyRepeat -int 12 # normal minimum is 15 (225 ms)
    % defaults write -g KeyRepeat -int 2 # normal minimum is 2 (30 ms)

現在の速度を表示

    % defaults read -g KeyRepeat
    % defaults read -g InitialKeyRepeat

速度をデフォルトに戻す

    % defaults delete -g KeyRepeat
    % defaults delete -g InitialKeyRepeat



## Mailの添付ファイルプレビューをOFFにする

    % defaults write com.apple.mail DisableInlineAttachmentViewing -bool yes

元に戻す場合

    % defaults write com.apple.mail DisableInlineAttachmentViewing -bool no


## Vimで挿入モードから抜ける時に英数入力に切り替える

http://qiita.com/oppara/items/5f70c9e67415a0a16979


## locateを有効化

    % sudo launchctl load -w /System/Library/LaunchDaemons/com.apple.locate.plist

# misc

    % cd /
    % sudo find . -name '.localized'|xargs sudo rm


全部の設定値をダンプするワンライナー

    % echo $(defaults domains) | tr -s ',' '\n' | while read domain; do; defaults read $domain; done;

## defaultsコマンドで設定できる値の調べ方

```
$ defaults read > defaults_bef.txt
$ defaults -currentHost read > defaults_currentHost_bef.txt
```

設定値を変更後

```
$ defaults read > defaults_aft.txt
$ defaults -currentHost read > defaults_currentHost_aft.txt
```

```
$ diff -uBb defaults_bef.txt defaults_aft.txt
$ diff -uBb defaults_currentHost_bef.txt defaults_currentHost_aft.txt
```


## QuickLookウィンドウ内のテキストを選択できるようにする

    % defaults write com.apple.finder QLEnableTextSelection -bool TRUE; killall Finder