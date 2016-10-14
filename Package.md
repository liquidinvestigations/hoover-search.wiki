This is a proposal for creating an easy-to-install package for Hoover. It's modelled after [mac homebrew](http://brew.sh).

* Create a `package` repository that contains installation helper scripts
* Initial installation: run a command like `bash -c "$(curl https://raw.githubusercontent.com/hoover/package/master/install)"`. It asks a few simple questions and clones the `package` repo.
* For updates and configuration, we create a `hoover` shell command, to be used like this:

   ```shell
   hoover update
   hoover snoop create my_collection_name path/to/data/dump
   hoover search register my_collection_name
   ```
* To run snoop commands on a given collection: `hoover snoop run my_collection_name worker digest`
* The packager probably needs to keep some state about which snoop instances are set up. This can be a json file that is updated by the `hoover` command.
