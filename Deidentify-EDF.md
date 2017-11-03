# Description

This Ruby script will randomize the start date by +/- 5 days for of all EDFs in the same directory and subdirectories as it.  

Copy the script to the folder containing EDFs to deidentify and run the following command:

`ruby deidentify_edf.rb`


# Attribution

This utility program is a modified version of an [NSRR tutorial](https://sleepdata.org/community/tools/ruby-script-tutorial-03) describing the edfize gem.


## Required Gems
   
    gem install colorize nsrr edfize --no-document

- [edfize](http://www.rubydoc.info/gems/edfize)
- [nssr](http://www.rubydoc.info/gems/nsrr)