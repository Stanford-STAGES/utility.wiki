# Description

This Ruby script will randomize the start date by +/- 5 days for of all EDFs in the same directory and subdirectories as it.  

## Executing
Copy the script to the folder containing EDFs to deidentify and run the following command:

`ruby deidentify_edf.rb`

## Modifying

Modify the script variables `new_patient_id` and `new_recording_id` as appropriate.  Currently, these fields are replaced with empty strings, but a new name can be given instead.


# Attribution

This utility program is a modified version of an [NSRR tutorial](https://sleepdata.org/community/tools/ruby-script-tutorial-03) describing the edfize gem.


## Required Gems
   
    gem install colorize nsrr edfize --no-document

- [edfize](http://www.rubydoc.info/gems/edfize)
- [nssr](http://www.rubydoc.info/gems/nsrr)