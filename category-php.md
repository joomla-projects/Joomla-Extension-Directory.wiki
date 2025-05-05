This is an example of $this->items
Each category is stored as an indexed array sorted by number of children descending.
```php
Array
(
    [Miscellaneous] => stdClass Object
        (
            [extension] => com_jed
            [title] => Miscellaneous
            [alias] => miscellaneous
            [slug] => 9:miscellaneous
            [parent_id] => root
            [id] => 9
            [children] => Array
                (
                    [Fake data] => stdClass Object
                        (
                            [extension] => com_jed
                            [title] => Fake data
                            [alias] => fake-data
                            [slug] => 264:fake-data
                            [parent_id] => 9
                            [id] => 264
                            [children] => Array
                                (
                                )

                            [numitems] => 19
                        )

                    [Mass Content] => stdClass Object
                        (
                            [extension] => com_jed
                            [title] => Mass Content
                            [alias] => mass-content
                            [slug] => 50:mass-content
                            [parent_id] => 9
                            [id] => 50
                            [children] => Array
                                (
                                )

                            [numitems] => 16
                        )

                    [Tutorials] => stdClass Object
                        (
                            [extension] => com_jed
                            [title] => Tutorials
                            [alias] => tutorials
                            [slug] => 250:tutorials
                            [parent_id] => 9
                            [id] => 250
                            [children] => Array
                                (
                                )

                            [numitems] => 11
                        )

                    [Offline] => stdClass Object
                        (
                            [extension] => com_jed
                            [title] => Offline
                            [alias] => offline
                            [slug] => 291:offline
                            [parent_id] => 9
                            [id] => 291
                            [children] => Array
                                (
                                )

                            [numitems] => 9
                        )

                    [Miscellaneous Bridges] => stdClass Object
                        (
                            [extension] => com_jed
                            [title] => Miscellaneous Bridges
                            [alias] => miscellaneous-bridges
                            [slug] => 213:miscellaneous-bridges
                            [parent_id] => 9
                            [id] => 213
                            [children] => Array
                                (
                                )

                            [numitems] => 7
                        )

                    [Development] => stdClass Object
                        (
                            [extension] => com_jed
                            [title] => Development
                            [alias] => development
                            [slug] => 93:development
                            [parent_id] => 9
                            [id] => 93
                            [children] => Array
                                (
                                )

                            [numitems] => 4
                        )

                )

            [numitems] => 16
        )

    [Migration & Conversion] => stdClass Object
        (
            [extension] => com_jed
            [title] => Migration & Conversion
            [alias] => migration-conversion
            [slug] => 37:migration-conversion
            [parent_id] => root
            [id] => 37
            [children] => Array
                (
                    [Joomla Migration] => stdClass Object
                        (
                            [extension] => com_jed
                            [title] => Joomla Migration
                            [alias] => joomla-migration
                            [slug] => 202:joomla-migration
                            [parent_id] => 37
                            [id] => 202
                            [children] => Array
                                (
                                )

                            [numitems] => 14
                        )

                    [Data Import & Export] => stdClass Object
                        (
                            [extension] => com_jed
                            [title] => Data Import & Export
                            [alias] => data-import-export
                            [slug] => 48:data-import-export
                            [parent_id] => 37
                            [id] => 48
                            [children] => Array
                                (
                                )

                            [numitems] => 10
                        )

                    [Users Import & Export] => stdClass Object
                        (
                            [extension] => com_jed
                            [title] => Users Import & Export
                            [alias] => users-import-export
                            [slug] => 203:users-import-export
                            [parent_id] => 37
                            [id] => 203
                            [children] => Array
                                (
                                )

                            [numitems] => 9
                        )

                    [Extensions Migration] => stdClass Object
                        (
                            [extension] => com_jed
                            [title] => Extensions Migration
                            [alias] => extensions-migration
                            [slug] => 201:extensions-migration
                            [parent_id] => 37
                            [id] => 201
                            [children] => Array
                                (
                                )

                            [numitems] => 8
                        )

                )

            [numitems] => 14
        )

)
```
To loop through the items, we use 
```php
foreach ($this->items as $c) : 
   echo $c->title;
   echo $c->numitems;

   foreach ($c->children as $sc) {
       echo $sc->title;
       echo $sc->numitems;
   }
  
endforeach;
````

To create a link to the parent category we can use 
```php
echo Route::_('index.php?option=com_jed&view=category&id=' . $c->id);
```
or for the child category
```php
echo Route::_('index.php?option=com_jed&view=category&id=' . $sc->id);
```
