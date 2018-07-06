# SonarQube, Code Cracker, FxCop

1. Install local [SonarQube](https://www.sonarqube.org/downloads)
1. Install *SonarC#*, *CodeCracker for C#* and *FxCop* plugins.
1. Go to *Rules* section, mark *C#* as *Language* and *SonarAnalyzer C#* as *Repository*, expand the list until all rules are visible. Restart SonarQube if needed.
1. [jQueryfy](https://www.learningjquery.com/2006/12/jquerify-bookmarklet) the page.
1. Run the following script and copy the extracted rules from the console (there may be some trash at the begining of each line - nothing that simple text replace couldn't handle).
```
jQuery('.coding-rule').each(function() {
  var id = jQuery(this).data('rule').replace(/csharpsquid:/, '');
  var name = jQuery(this).find('a').text().replace(/"/g, '').replace(/  /g, ' ').replace(/  {...}/g, '{...}').trim();
  console.log('public const string ' + id + ' = "' + id + ':' + name + '";')
});
```