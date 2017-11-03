# Ruby

8/14/2017

## Linux 
- Followed [online instructions](https://tecadmin.net/install-ruby-2-3-centos-with-rvm/) to upgrade Centos server to Ruby version 2.3.
- Did not build instructions.  
- To build instructions: `rvm docs generate-ri`

### Instructions from text file

    curl -sSL https://rvm.io/mpapis.asc | gpg --import -
    curl -L get.rvm.io | bash -s stable

    # setup rvm environment - this part gets strange.
    #source /etc/profile.d/rvm.sh # not found
    #rvm reload # environment already loaded
    # Try this if the above fails
    # cd ~/.rvm/bin/  #and then run the commands as ./rvm

    # Verify dependencies
    rvm requirements run
 
    # Install Ruby
    rvm install 2.3

## Gems
[NSRR tutorial](https://sleepdata.org/community/tools/ruby-script-tutorial-03)  
   
    gem install colorize nsrr edfize --no-document

- [edfize](http://www.rubydoc.info/gems/edfize)
- [nssr](http://www.rubydoc.info/gems/nsrr)