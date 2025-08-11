TODO: Add credits section to `README.md`.

- https://marketplace.visualstudio.com/items?itemName=moalamri.inline-fold
- https://marketplace.visualstudio.com/items?itemName=stivo.tailwind-fold
- https://marketplace.visualstudio.com/items?itemName=Etsi0.class-collapse

TODO: remove the `foldy.after` option.

---

```json
// Extension: Foldy
"foldy.regex": [
    {
        "pattern": "(class|className)=(({(`|))|(['\"`]))(.*?)(\\2|(\\4)})",
        "flags": "g",
        "group": 6
    }
    // {
    //     "pattern": "(class|className)(?:=|:|:\\s)((({\\s*?.*?\\()([\\s\\S]*?)(\\)\\s*?}))|(({?\\s*?(['\"`]))([\\s\\S]*?)(\\8|\\9\\s*?})))",
    //     "flags": "g",
    //     "group": 2,
    //     "languageId": "typescript"
    // }
    // {
    //     "pattern": "class=\"(.*?)\"",
    //     "flags": "g",
    //     "group": 1,
    //     "languageId": "typescript"
    // }
    //   {
    //     "pattern": "(class)=\"(.*?)\"",
    //     "flags": "g",
    //     "group": 2
    // }
],

// ---

// "inlineFold.before": "<<",
// "inlineFold.after": "<<",
// "inlineFold.togglePerFile": true,
// "inlineFold.useGlobal": false,
// "tailwind-fold.autoFold": true,
// "tailwind-fold.foldedText": "...",
// "tailwind-fold.foldedTextBackgroundColor": "#52b7ee09",
// "tailwind-fold.foldedTextColor": "#7cdbfe7e",
// "tailwind-fold.unfoldedTextOpacity": 1,
// "tailwind-fold.foldLengthThreshold": 0,
// "tailwind-fold.foldStyle": "ALL" /**/,
// "tailwind-fold.showTailwindImage": true,
// "tailwind-fold.supportedLanguages": [""],
// "tailwind-fold.unfoldIfLineSelected": false,
// "inlineFold.unfoldOnLineSelect": true,
// "inlineFold.disableInDiffEditor": true,
// "inlineFold.regex": "(class)=\"(.*?)\"",
// "inlineFold.regexFlags": "g",
// "inlineFold.regexGroup": "2",
// "captureGroup": {
//     "1": {
//         // options... like foldedText
//     }
// },
// ---
```