
* Start Solr, Fedora, and web servers **hydra:server**
    1. Open a separate terminal where you can leave the servers running
    1. From the root of your Hyrax project, run `rails hydra:server` to start Solr, Fedora, and the Web server

* Start Solr, Fedora servers for you test environment *hydra:test_server*
    1. Open a separate terminal where you can leave the servers running
    1. From the root of your Hyrax project, run `rails hydra:test_server` to start Solr, Fedora, and the Web server
       >*ALTERNATE* Instead of leaving your test servers running using the command in 3.
       You can start your servers each time using `rails ci` and Solr and Fedora will start
       before running the tests and then shut down automatically after the test suite has run

* Editing files
    1. This tutorial assumes that you run the examples within your virtual machine from the `/vagrant/ohsu2018` directory
    1. The entire `/vagrant` directory in your virtual machine (guest) is shared to your laptop (host),
       so you can use your favorite [editor or IDE](Additional-Resources#editors-and-integrated-development-environments)
       to edit files easily at `path-you-copied-to-on-your-host-system/vagrant/ohsu2018`
    1. Inside the guest machine, you can also use common Linux editors like `vim` and `nano` to edit files.

* Start a Rails console
    1. Make sure you're connected to the VM
    1. Type `cd /vagrant/ohsu2018` to change directory to the root of your Rails application
    1. Type `rails console` to enter the console (or `rails c` for shorthand)
    1. Type `exit` when you're done to return to the command line

* Fix Solr if you get an error like `ERROR: Core 'hydra-test' already exists!`
    1. Clear the test solr instance using `rm -rf tmp/solr-test/server/solr/hydra-test`
    1. *ALTERNATE* Try `solr_wrapper --config config/solr_wrapper_test.yml clean`
    1. Try `rails ci` again and things should work; if not, *ask for help*!

* Wipe out everything and start over
    1. On your host system, open a terminal window and switch to your vagrant directory
    `cd [path-on-your-local-system]/vagrant`
    1. Kill the Vagrant virtual machine
    `vagrant destroy` - *answer 'y' when prompted*
    1. *OPTIONAL WITH FIRE*
    Remove the base virtual machine
    `vagrant box remove --all camper`
    1. Follow the [Initial Vagrant Setup](Initial-Vagrant-Setup) instructions again