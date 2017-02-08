## hostnameを変える

    % scutil --set HostName oppara-macbook

## キーリピート

https://github.com/markandrewj/Karabiner-Elements/blob/391b860aa4e4091c2617024ef2afef4da75fcefe/examples/key_repeat.md

    % defaults write -g InitialKeyRepeat -int 10 # normal minimum is 15 (225 ms)
    % defaults write -g KeyRepeat -int 1 # normal minimum is 2 (30 ms)

El Capitanの場合

    % defaults write NSGlobalDomain InitialKeyRepeat -int 12
    % defaults write NSGlobalDomain KeyRepeat -int 3
    % defaults write -g ApplePressAndHoldEnabled -bool false

## QuickLookウィンドウ内のテキストを選択できるようにする

    % defaults write com.apple.finder QLEnableTextSelection -bool TRUE; killall Finder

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

|レスポンスコード|説明|
|---|---|
|200|正常|
|500|エラー|

全部の設定値をダンプするワンライナー

    % echo $(defaults domains) | tr -s ',' '\n' | while read domain; do; defaults read $domain; done;