# [Help] adding your site

To add your site, we need access to the API for this you need to install "[XENFORO RESET API](https://github.com/Contex/XenAPI)" in the directory of your site

Also you will need to line [117](https://github.com/Contex/XenAPI/blob/master/net/xenapi/XenAPI/api.php#L117) to change the value from:
`'getresources'             => 'administrator',`
In:
`'getresources'             => 'public',`
Next you will need to create their own [Issues](https://github.com/INFOMCPE/PluginDownloader/issues) or to make changes to the file [PluginDownloader.php](https://github.com/INFOMCPE/PluginDownloader/blob/master/src/infomcpe/PluginDownloader.php)