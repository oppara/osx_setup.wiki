## hostnameを変える

    % scutil --set HostName oppara-macbook

## QuickLookウィンドウ内のテキストを選択できるようにする

    % defaults write com.apple.finder QLEnableTextSelection -bool TRUE; killall Finder

## Mailの添付ファイルプレビューをOFFにする

    % defaults write com.apple.mail DisableInlineAttachmentViewing -bool yes

元に戻す場合

    % defaults write com.apple.mail DisableInlineAttachmentViewing -bool no


## Vimで挿入モードから抜ける時に英数入力に切り替える

https://gist.github.com/oppara/2849380

## locateを有効化

    % sudo launchctl load -w /System/Library/LaunchDaemons/com.apple.locate.plist

# misc

    % cd /
    % sudo find . -name '.localized'|xargs sudo rm

|レスポンスコード|説明|
|---|---|
|200|正常|
|500|エラー|
