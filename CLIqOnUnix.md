**This has been tested on Apple OS X and Linux.  Your feedback from testing on other platforms is appreciated!**


# Instructions #
  1. Download and install Salesforce Data Loader https://github.com/forcedotcom/dataloader and build it.
```
vijay-swamidasss-imac:~ vijayswamidass$ mkdir /Users/vijayswamidass/dataloader
```
  1. Copy `dataloader-xx.0-uber.jar` (from step #1) to the dataloader directory
  1. [Download and install CLIq](http://code.google.com/p/dataloadercliq/wiki/Installation) into the dataloader directory.  You should see:
```
vijay-swamidasss-imac:dataloader vijayswamidass$ pwd
/Users/vijayswamidass/dataloader
vijay-swamidasss-imac:dataloader vijayswamidass$ ls
DataLoader.jar	cliq
```
  1. Change to the cliq directory:
```
vijay-swamidasss-imac:dataloader vijayswamidass$ cd cliq
```
  1. Run CLIq:
```
vijay-swamidasss-imac:cliq vijayswamidass$ ./cliq.sh
Loading GUI...
```

You are now running CLIq on UNIX!  See [UsingCLIq](UsingCLIq.md) for help using CLIq.