# How to freeze
1. open the object editor on a morph you want to bundle
2. click on the snowflake in the middle top
3. if you want you can now change the path to where to save your bundled morph
4. click ok

# What can happen to go wrong
- the standard bundler is the bundler of google
- It is used since it creates as big as possible files which are better for browsers to load then the many small files the lively bundler would create. Browsers are good in loading big files but not are slow in loading many small files. This is the reason things might be saveable but not bundlable
- Even though at runtime it might not be problem to have cyclic imports for the bundler it is. Be careful that two files don't import each other. Maybe this can even be done with dynamic imports.
- The bundler is also not able to correctly take classes which are not lively core modules and not classes created with the object editor. Therefor it might break them into small pieces in the default case as classes. Not all classes are able to take that and the inheritance might break.
- Do NOT use anonymous functions. Those won't survive saving nor bundling. They will be just thrown away if you don't care for restoring them while deserializing or using a closure