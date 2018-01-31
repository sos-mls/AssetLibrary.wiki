# Installation with Composer

To include the AssetLibrary in your composer file add the repo directory into your repositories section in the composer file and add the name of the module into the require section of the composer file. 

Also include [ReflectionClass](https://github.com/fufu70/ReflectionClass), and [FileClass](https://github.com/fufu70/FileClass) repositories. They are required by the AssetLibrary.

```
"repositories": {
    ...
    { 
      "type": "vcs", 
      "url": "https://bitbucket.org/scooblyboo/assetlibrary.git"
    },
    {
      "type": "vcs",
      "url": "https://github.com/fufu70/ReflectionClass.git"
    },
    {
      "type": "vcs",
      "url": "https://github.com/fufu70/FileClass.git"
    }
    ...
}

...

"require": {
    ...
    "milf/asset-library": "dev-master",
    "fufu70/file-class": "dev-master",
    "fufu70/reflection-class": "dev-master"
    ...
}
```
