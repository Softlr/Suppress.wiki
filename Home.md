# Extracting rule IDs and names
## SonarQube, Code Cracker, FxCop

1. Install local [SonarQube](https://www.sonarqube.org/downloads)
1. Install *SonarC#*, *CodeCracker for C#* and *FxCop* plugins.
1. Go to *Rules* section, mark *C#* as *Language* and specific analyzer as *Repository*, expand the list until all rules are visible. Restart SonarQube if needed.
1. [jQueryfy](https://www.learningjquery.com/2006/12/jquerify-bookmarklet) the page.
1. Run the following script and copy the extracted rules from the console (there may be some trash at the begining of each line - nothing that simple text replace couldn't handle).

### SonarQube
```ps
cls
$res = Invoke-RestMethod 'https://sonarcloud.io/api/rules/search?languages=cs&organization=sonarsource&ps=500&s=key'
$res.rules | ? { $_.key -notlike 'common-cs*' } | % {
  $key = (($_.key -replace 'csharpsquid:', '') -replace 'roslyn.sonaranalyzer.security.cs:', '')
  $name = '{0}:{1}' -f $key, (($_.name -replace '"', ''), -replace '  ', ' ')
  'public const string {0} = "{1}";' -f $key, $name
}
```

### FxCop
```js
jQuery('.coding-rule').each(function() {
  var text = jQuery(this).find('a').text().replace(/"/g, '').replace(/  /g, ' ')
    .replace(/  {...}/g, '{...}').trim();
  var regex = /(CA\d+): (.*)/
  if (regex.test(text)) {
    var textMatch = text.match(regex);
    var id = textMatch[1];
    var name = textMatch[2];
    console.log('public const string ' + id + ' = "' + id + ':' + name + '";');
  }
});
```

### CodeCracker
```js
jQuery('.coding-rule').each(function() {
  var id = jQuery(this).data('rule').replace(/roslyn.codecracker.csharp.cs:/, '');
  var name = jQuery(this).find('a').text().replace(/"/g, '').replace(/  /g, ' ')
    .replace(/  {...}/g, '{...}').trim();
  console.log('public const string ' + id + ' = "' + id + ':' + name + '";');
});
```

## StyleCop.Analyzers
1. Go to [StyleCopAnalyzers Status page](https://dotnetanalyzers.github.io/StyleCopAnalyzers/)
1. Run the following script and copy the extracted rules from the console (there may be some trash at the begining of each line - nothing that simple text replace couldn't handle).

```js
jQuery('#renderedDiagnostics tr').each(function() {
  var id = $(this).children('td:eq(1)').text().trim();
  var name = $(this).children('td:eq(2)').text().trim();
  console.log('public const string ' + id + ' = "' + id + ':' + name + '";');
});
```