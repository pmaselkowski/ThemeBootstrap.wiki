Issues:

1. Need to put all styles in separate namespace, as they clash with existing styles. 
For instance, all should be under `.apigen` and in html under div with `apigen` class.

2. @elementslist should skip first two ns levels, ie skip "Maslosoft\Mangan", as it's vendor/package and it's same for all api - this will increase readability. There is some variable `$namespace` in tempates, maybe it will suffoice to provide namespace...

2. Add tooltip with fully qualified name 