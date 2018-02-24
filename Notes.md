# Eda Notes

## CSV

```smalltalk
syntaxes := 'https://raw.githubusercontent.com/shpakovski/syntaxmate.tmbundle/master/Syntaxes/'.
url := syntaxes, 'CSV.tmLanguage'.
xmlContents := url asZnUrl retrieveContents.
grammar := (SyntaxParser new parse: xmlContents) grammar.

result := grammar newParser parse: 'aa,bb,"cc",dd'.
```

![](figures/notes/csv.png)

![](figures/notes/csv-ods.png)

* only the first comma (at 3:3), is detected as punctuation
* 3.,5.,7., scope seems to be unnamed (intentional?)
* first field (1:2) is not recognized as `meta.tabular.field.csv`

## XML

```smalltalk
syntaxes := 'https://raw.githubusercontent.com/shpakovski/syntaxmate.tmbundle/master/Syntaxes/'.
url := syntaxes, 'XML.tmLanguage'.
xmlContents := url asZnUrl retrieveContents.
grammar := (SyntaxParser new parse: xmlContents) grammar.

result := grammar newParser parse: '<tag key="value">string</tag>'.
```

![](figures/notes/xml.png)

![](figures/notes/xml-ods.png)

* no key/value detected
* no string value between nodes
* `^6` `beg > end`

## Theme

```smalltalk
baseUrl := 'https://raw.githubusercontent.com/shpakovski/syntaxmate.tmbundle/master/Themes/'.
url := baseUrl, 'Monokai.tmTheme'.

xmlDoc := url asZnUrl retrieveContents parseXML.

theme := EdaThemeReader new readTheme: xmlDoc.
theme beCurrent.
```

![](figures/notes/theme.png)

* `beCurrent` sets the theme as the current (default) one
* `scope` can contain multiple subscopes; both in themes and syntax definitions (in the XML they are separated by space)

## Styling

```smalltalk
syntaxes := 'https://raw.githubusercontent.com/shpakovski/syntaxmate.tmbundle/master/Syntaxes/'.
url := syntaxes, 'CSV.tmLanguage'.
xmlContents := url asZnUrl retrieveContents.
grammar := (SyntaxParser new parse: xmlContents) grammar.

styler := EdaRubTextStyler new.
styler grammar: grammar.

styler privateStyle: 'aa,bb,"cc",dd'
```

![](figures/notes/styling.png)

(a theme defined earlier must be set as current)

* no styling is being applied, even though at least some symbols were recognized (see CSV section)
