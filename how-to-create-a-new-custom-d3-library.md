Instructions on how to create a new custom d3 library:
- In your sites libraries folder (e.g. `sites/all/libraries`) create a new directory for your library with the prefix d3. (e.g. `d3.mylibrary`).
- Create your `.info` file. @see `libraries.api.php` for information on parameters.
- Use javascript enclosure around your js code, and extend the global Drupal.d3
  variable using your unique library name. E.g.
  ```
    (function($) {

      Drupal.d3.mylibraryname = function (select, settings) {
        // javascript code
      }
    })(jQuery);
  ```
- In your `d3_draw` API call, set `'type' => 'libraryname'`.
- Any variable you include in the `d3_draw()` arguments, will be included in
  the settings variable. For example:
  ```
    $args = array(
      'type' => 'myviz',
      'id' => 'testvis',
      'foo' => 'bar',
    );
    return d3_draw($args);
  ```

  Inside your js function, 'foo' will be available as `settings.foo`.