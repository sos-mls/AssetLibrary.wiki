# Usage #

The AssetLibrary contains a File and Action strategy. The file strategy dictates how to handle a file given a list of Actions. The action strategy dictates how to manipulate a given file. Currently there is only one Image Handling. The namespace for the AssetLibrary is Asset.

## Image Files ##

Image Manipuation needs a path of the original file, an array of valid types to ensure that the image given is manipulable, and a list of actions to manipulate the image and create new images based off of the given actions.

To Utilize the Image class:

```php
<?php
use Asset\Action\Image as Action_Image;
use Asset\File\Image as File_Image;

$path = '/path/to/my/image.png';

$valid_types = [
    IMAGETYPE_GIF,
    IMAGETYPE_JPEG,
    IMAGETYPE_PNG,
];

$actions = [
    [
        Action_Image::NAME_KEY   => "first_image",
        Action_Image::WIDTH_KEY  => 1920,
        Action_Image::HEIGHT_KEY => 1080
    ],
    [
        Action_Image::NAME_KEY              => "second_image",
        Action_Image::WIDTH_KEY             => 1920,
        Action_Image::HEIGHT_KEY            => 1080,
        Action_Image::KEEP_ASPECT_RATIO_KEY => false,
        Action_Image::PADDING_KEY           => true
    ]
];


$results = File_Image::forge($path, $valid_types, $actions)->act();
```

When parsing through the `$results` array:

```php
<?php
[
  [
    "path" => "tmp_action/usable-1495926317-51-first_image.jpg",
    "name" => "first_image"
  ],
  [
    "path" => "tmp_action/usable-1495926318-356-second_image.jpg",
    "name" => "second_image"
  ]
]
```

## Image Action ##

The action when given to an Image class simply contains how to manipulate an image. The asset information:

* Action_Image::NAME_KEY

    * The name of the Action, helpful when multiple actions are given for manipulation

    * The default is `default_name`

* Action_Image::WIDTH_KEY

    * The desired width of the resulting image

    * The default is `1000`

* Action_Image::HEIGHT_KEY

    * The desired height of the resulting image

    * The default is `1000`

* Action_Image::KEEP_ASPECT_RATIO_KEY

    * If the given image should keep the aspect ratio of the given image, if so then the image will reduce the size of the image until the image is contained inside of the given WIDTH and HEIGHT.

    * The default is `false`

* Action_Image::PADDING_KEY

    * If given and the KEEP_ASPECT_RATIO value is `true` then padding will be added to the given image to fill the WIDTH and HEIGHT of the contained image with black.

    * The default is `true`