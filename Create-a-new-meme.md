ここでは新しいmemeを追加する手順を記載します。

### 1. `src/service/command/meme` 配下にtsファイルを作成し、memeの処理を書く

```ts
import type { MemeTemplate } from '../../../model/meme-template.js';

export const lolicon: MemeTemplate<never, never> = {
  commandNames: ['lolicon'],
  description: 'だから僕は〜を辞めた',
  flagsKeys: [],
  optionsKeys: [],
  errorMessage: 'こるくはロリコンをやめられなかった。',
  generate(args, author) {
    return `だから僕は${args.body}を辞めた - ${author} (Music Video)`;
  }
};
```

- `commandNames`: コマンドを指定します。配列にはエイリアスも指定できます。(必須)
- `description`: ヘルプコマンドで表示される説明を指定します。(必須)
- `flagsKeys`: フラグを登録できます。(例: `-f`, `-d`)
-- 記述中