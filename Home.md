# Introduction

Mordor is a tool helps you to deploy your python project.

# Config

mordor reads config from `~/.mordor/config.json` or if you specify `-c` option to override it, for example if you have `-c /home/stonezhong/testmordor/.mordor` then mordor will read config from `/home/stonezhong/testmordor/.mordor/config.json`

## Config structure
Here is an example:
```json
{
    "hosts": {
        "mordortest": {
            "ssh_host"  : "mordortest",
            "env_home"  : "/root/mordor",
            "virtualenv": "/usr/bin/virtualenv",
            "python3"   : "/usr/bin/python3"
        }
    },
    "applications": {
        "sample_beta": {
            "name"        : "sample",
            "stage"       : "beta",
            "home_dir"    : "/home/stonezhong/DATA_DISK/projects/mordor/sample",
            "deploy_to"   : [ "mordortest" ],
            "use_python3" : true,
            "config"      : {
                "foo.json": "copy"
            }
        }
    }
}
```


