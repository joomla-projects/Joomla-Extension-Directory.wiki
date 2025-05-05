This is an example of $this->items for a category, it's basically just a list of extensions within the selected category.
Each extension is stored as an array. Remember that in JED 4 each extension can have varied data depending on its supply type, i.e. Free Version / Paid Version. The data below is the 'parent' extension details that in turn can have variations.
```php
Array
(
    [0] => stdClass Object
        (
            [id] => 805
            [joomla_versions] => ["30","40"]
            [popular] => 0
            [requires_registration] => 0
            [gpl_license_type] => LGPL
            [jed_internal_note] => 
            [can_update] => 1
            [video] => https://player.vimeo.com/external/394806469.sd.mp4?s=c37c062e3fbcc3585057f03b132e9541237790ef&profile_id=139&oauth2_token_id=57447761
            [version] =>  3  4 
            [uses_updater] => Yes
            [includes] => ["mod"]
            [approved] => 1
            [approved_time] => 2023-04-28 10:00:46
            [second_contact_email] => claud.dickens@hotmail.com
            [jed_checked] => 1
            [uses_third_party] => 0
            [primary_category_id] => 202
            [logo] => https://extensions.joomla.org/cache/fab_image//images/jed_logos/ff6cadc20d5829c95cbcbbd6ba9d3e0a_resizeDown400px175px16.png
            [approved_notes] => All good
            [approved_reason] => All good
            [published_notes] => 
            [published_reason] => 
            [published] => 1
            [checked_out] => 0
            [checked_out_time] => 
            [created_by] => 459
            [modified_by] => 459
            [created_on] => 2023-04-19 10:59:18
            [modified_on] => 2023-04-19 10:59:18
            [state] => 1
            [category_title] => Joomla Migration
            [uEditor] => 
            [developer] => Eric Brown
            [description] => Which brought them back again to the door, staring stupidly up into the garden. Then she went round the rosetree; for, you see, as well say, added the Dormouse, who was beginning to get her head.
            [title] => Self-assured Walk
            [alias] => self-assured-walk
            [category_hierarchy] => 
                Migration & Conversion        
                Joomla Migration        
            [scores] => Array
                (
                    [0] => stdClass Object
                        (
                            [id] => 610
                            [extension_id] => 805
                            [supply_option_id] => 1
                            [functionality_score] => 8
                            [ease_of_use_score] => 54
                            [support_score] => 82
                            [value_for_money_score] => 68
                            [documentation_score] => 37
                            [number_of_reviews] => 2
                            [state] => 1
                            [ordering] => 0
                            [checked_out] => 
                            [checked_out_time] => 
                            [created_by] => 
                            [modified_by] => 
                        )

                )

            [number_of_reviews] => 2
            [type] => Free
            [score] => 49
            [score_string] => 

            [review_string] => 2 reviews
        )

)

```
To loop through the items, we use 
```php
foreach ($this->items as $e) : 
   echo $e->title;
   echo $e->developer;
endforeach;
````
