# Silverstripe dropdown2autocomplete module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-dropdown2autocomplete.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-dropdown2autocomplete)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-dropdown2autocomplete/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-dropdown2autocomplete/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-dropdown2autocomplete/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-dropdown2autocomplete?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/dropdown2autocomplete/version)](https://packagist.org/packages/sunnysideup/dropdown2autocomplete)
[![License](https://poser.pugx.org/sunnysideup/dropdown2autocomplete/license)](https://packagist.org/packages/sunnysideup/dropdown2autocomplete)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/dropdown2autocomplete/d/monthly)](https://packagist.org/packages/sunnysideup/dropdown2autocomplete)


## TL;DR

### How to use
This module replaces a bunch of Dropdown-esque fields in Framework:

 - DropdownField
 - GroupedDropdownField
 - ListBoxField
Using the chosen jQuery extension; see: https://github.com/harvesthq/chosen

```php
    $field = Dropdown2AutocompleteField::create(/* same __construct variables as DropdownField */);

    // OR 
    $field = GroupedDropdown2AutocompleteField::create(/* same __construct variables as GroupedDropdownField */);

    // OR
    $field = Listbox2AutocompleteField::create(/* same __construct variables as ListboxField */)

```

In the chosen demo you can see what will happen.


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/dropdown2autocomplete
```

### Configuration



In the `_config` folder you will find the `dropdown2autocomplete.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `dropdown2autocomplete.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
