# Эрудит-подсказчик

A move finder for the Russian word game Эрудит that runs entirely in the browser and works offline.

**Open it:** https://ssm57.github.io/erudit-helper/

On iPhone (Chrome or Safari): open the link once while online, tap Share, then "Add to Home Screen". It then opens from its own icon with no internet connection.

- **Screenshot:** take a screenshot in the game and tap «Скриншот». The board and your tiles are read from the image on the phone (no upload anywhere), the opponent's last move (darker orange) stays on the board, tiles you laid out this turn but haven't played (lighter orange) go back to your hand, jokers are recognised by the star, and moves are found right away. Letters it is unsure of get a red frame; fixing one teaches it, so reading improves with use.
- Or enter the board by tapping squares and typing; enter your tiles on the rack; press «Найти ходы».
- **Several words per turn** (Эрудит rules): it combines independent words that use different tiles, shows the turn's total with each word's points and the 15-point bonus for using all 7 tiles.
- Moves are ranked by score using the standard board premiums and Эрудит letter values (editable in «Настройки»), with a 15-point bonus for using all 7 tiles.
- Options matching the game's settings: two-letter words, taking a joker from the board with your own letter (обмен звёздочки), and no repeated words.
- Words the game rejects can be excluded with one tap; missing words can be added in settings.

The noun list comes from [Russian-Nouns](https://github.com/Harrix/Russian-Nouns) by Anton Sergienko (MIT License, see `DICTIONARY-LICENSE.md`). About 400 nouns missing from it were added from the headwords of Ozhegov's dictionary (as published in [ozhegov-dict](https://github.com/Layerex/ozhegov-dict)), since the game uses Ozhegov.
