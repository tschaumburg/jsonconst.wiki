#What is config?
All systems have *choices* that all parts of the system must agree on - which encryption algorithm to use, what key length, whether to encode text data as UTF-8 or UTF-16, the address of the map server etc.

Some of these choices are made implicitly in the source code, others are explicitly factored out into *config files*, where they can be more easily changed. Every platform has its own preferred mechanism for defining and loading config:

- **Microsoft .NET web servers** use XML-based *web.config* files

   ```XML
   ...
      <setting name="key" serializeAs="String">
        <value>8</value>
      </setting>
   ...
   ```

   along with an API 

   ```c#
   int value = (int)Properties.Settings.Default["key"];
   ```

   This *web.config* mechanism is characterized by being

   + **Weakly typed**: when *editing* `web.config`, you can put any string in `<value>...</value>`, and when *reading* using the API, you have to typecast to the right value (although the Visual Studio IDE will auto-generate the typecasting code)
   
   + **Unstructured**: you can only specify a flat list of key-value pairs (although there is a more complicated way of allowing structured XML).

   + **Dynamically loaded**: when reading using the API, you will always get the current value in the file - i.e. no need to restart the server to reload a changed config file.

- **Microsoft .NET applications** use *app.config* files, which work a lot like web.configs

   ```XML
   ...
      <setting name="key" serializeAs="String">
        <value>8</value>
      </setting>
   ...
   ```

   as does the API

   ```c#
   int value = (int)Properties.Settings.Default["key"];
   ```

   *However*, unlike web.configs, app.configs are not dynamically loaded - if you edit the app.config, the application will remain unaffected until restarted.

- **Javascript web applications** often leave the decisions involving config to server-side code - but when client-side configuration is used, JSON files are preferred.

   Using JSON files for config is characterized by

   + **Strongly typed editing** if you have a *JSON schema* associated with the file,and your editor enforces it

   + **Weakly typed** in all other cases

   + **Structured**

   + Whether the JSON file is dynamically loaded is entirely up to the application - there's no dominant config management API.

- **Javascript single-page apps (SPAs)**, including Phonegap/Cordova apps, often don't have a backend to rely on - so they *have* to use their own config. Again, JSON files are the preferred mechanism
   

There are many different approaches to managing these settings - some like settings that are immutably baked into the executable, some prefer external settings files that are loaded at startup, and some use external settings files that are constantly monitored for changes.
But especially in multi-platform systems there are many different kinds of settings, each with different requirements, it is useful to categorize these choices further, since each category has different persistence requirements
 
 
- **Facts-of-life:** Some choices are a matter of basic, early design, which you don't expect to change, at least not without accepting a development and testing cost.
 
   The choice of authentication mechanism could be an example - once the design settles on eg. OAuth2 using JWT bearer tokens, the team starts coding. Changing to
   Windows/AD authenticationwill require (probably significant) code changes and regression testing.
 
   That doesn't mean that fact-of-life choices can't (or shouldn't) be changed - it's just a development task, not something configuration can or should handle.
 
 
- **Static system config:** Some choices are known to be subject to (long-term) change, but the choice must still be consistent across the system.
 
   The URL of the authentication server is an example - everyone must know the correct value, but it will only change as part of a system deploy.
 
- **Deployment environment config:** Sometimes a choice depends on where the system is in the development cycle - is it under development, test or production?
 
   Often the choice of server addresses fall into this category: you don't want your system to use the live payment gateway when you're running automated performance tests.
 
 
- **Dynamic configuration:** Finally, there are parameters which you'd like to change dynamically, i.e. without restarting or rebuilding anything.
 
   Changing the logging verbosity of a system configuration could be an example - when faced with an intermittent error in production, this is *very* useful.
 
 
There are two important drivers when choosing a config system: flexibility and immutability
 
 
##The case for flexibility
If you have a serious, intermittent error in production, it would be soo nice to just increase the debug level using the admin console, and then examine the logs when the error next occurs.
 
But if, unfortunately, the debug level is hardcoded, you'll have to recompile, and get permission to deploy to production.
 
Conclusion: flexibility is good!
 
 
##The case for immutability
Some settings are so fundamental that you really *want* them to keep their value.
 
For instance, the deployment environment doesn't suddenly change from test to production - in fact, that would be a serious error (imagine your
testers suddenly entering trades on the production system...)
 
Making things configurable is expensive in development, and even more in testing - if you introduce 4 parameters with 3 possible values each, you have just multiplied the test effort by 81!
 
And though it's really neat that you can make your ray tracing algorithm handle *any* number of spatial dimensions, is it really necessary?
 
Conclusion: Immutability is good! (or: just make up your mind!)
 