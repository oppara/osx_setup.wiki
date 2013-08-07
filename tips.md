## hostnameを変える

    % scutil --set HostName oohara-macbook

## Mailの添付ファイルプレビューをOFFにする

    % defaults write com.apple.mail DisableInlineAttachmentViewing -bool yes

元に戻す場合

    % defaults write com.apple.mail DisableInlineAttachmentViewing -bool no


## Vimで挿入モードから抜ける時に英数入力に切り替える

https://gist.github.com/oppara/2849380