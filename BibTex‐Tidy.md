## Modify settings in VSCode `settings.json` file.

```json
    "bibtex-tidy.options": {
        "omit": ["abstract","annote","file","howpublished","issn","isbn","mendeley-groups","mendeley-tags","keywords"],
        "tab": true,
        "align": 13,
        "blankLines": true,
        "sort": ["author","editor"],
        "duplicates": ["key", "citation"],
        "noEscape": true,
        "sortFields": ["author","editor","title","shorttitle","year","month","day","journal","booktitle","location","on","publisher","address","series","volume","number","pages","doi","isbn","issn","url","urldate","copyright","category","note","metadata"],
        "trailingCommas": true,
        "removeEmptyFields": true,
        "removeBraces": ["title","translator"],
        "bibtex-tidy.sort": true,
        "bibtex-tidy.removeDuplicateFields": false,
        "bibtex-tidy.sortFields": true,
    }
```