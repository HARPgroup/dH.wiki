#### Debugging module Code
- Sometimes a module with bad code, particularly fatal php syntax errors, causes a silent failure with no log of any sort.
  - Use drush: `drush scr plugins/dh_variables/dHVariablePluginAppRates.class.php`
