# Testing with PHPUnit #

To test the AssetLibrary it is assumed that PHPUnit is installed along with imagick for PHP.

## Run TestCases ##

To run the test cases simply run the script below in the root folder of the project.

```shell
$ phpunit -c build/phpunit.xml
```

## Install PHPUnit ##

To install PHPUnit it is assumed that a OSX machine is used and wget is installed, if not then use [brew to install](https://brew.sh/) wget (`brew install wget`)

```shell
$ wget https://phar.phpunit.de/phpunit-4.8.phar
$ sudo chmod +x phpunit-4.8.phar
$ sudo mv phpunit-4.8.phar /usr/local/bin/phpunit
```

## Install Imagemagick ##

Image magick is used to manipulate given images in the AssetLibrary.

```shell
$ brew install php56-imagick
```