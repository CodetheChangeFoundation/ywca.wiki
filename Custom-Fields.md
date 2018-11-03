## Custom Fields Used

### Paragraph (ACF)
This ACF has 4 fields. 
The fields are as follows
* Enable Paragraph (True/False)
    * Whether or not to display this paragraph
* Paragraph (Text)
    * The text in the body of the paragraph
* Title (Text)
    * The text in the title. If left blank, no title will appear.
* Title Size (Select)
    * The size of the title.
        * "Extremely Large" corresponds to h1
        * "Large" corresponds to h2
        * etc.


<details><summary>To add this paragraph to a page, insert the following code block</summary>
<p>

#### 

```php
<?php
  $paraEnabled = get_field("paragraph-enabled");
  if ($paraEnabled) { // Set up varialbes if the paragraph was enabled
    $para = get_field("paragraph");
    $title = get_field("title");
    $title_size = get_field("title_size");
    if($title) { // If the title was not left blank, then display it
      echo "<${title_size}> ${title} </${title_size}>";
    }
    if ($para) { // If there is something in paragraph, display it
      echo "<p>${para}</p>";
    }
  }
 ?>
```

</p>
</details>
