# Salt States

So what are these salt states I keep talking of?!

Salt states are like blueprints or recipes for how a computer should be set up.

Instead of manually installing software, editing files, or starting services on each machine, you write state files that describe what the machine should look like. Then Salt automatically makes it happen. Cos manually build out a ZFS system with SMB and NFS is a pain to do every time!

Our state files are YAML files with the `.sls` extension and we call these states when building our NAS and when changing the configuration by either individually calling a state or by using the `top.sls` meta state file.

In our `bootStrap.sh` script we run an individual state to build out ZFS with `salt '*' state.apply zfs.zfs` and later we run `salt '*' state.apply test=false` which uses the meta state.

If you want to create a new ZFS dataset with a SMB share then you'd edit the relevant `.sls` files and then run the meta state to apply those changes. Its recommended to run `salt '*' state.apply test=true` which will show all the stuff salt wants to change. Once happy run `salt '*' state.apply test=false` which will make your changes live.

## top

The `top.sls` file is our meta state. Inside you'll find:

```
base:
  '*':
    - zfs.dataSets
    - nfs.nfsPackages
    - nfs.exports
    - samba.smbPackages
    - samba.init
    - samba.user
    - samba.permissions
    - nfs.nfs
    - services.smb
```

So states are called `zfs.dataSets`. In this example `zfs` is the directory containing the states and `dataSets` is the state we are running. Note here the we don't put the `.sls` file extension at the end.

## ZFS

There are 3 states in the ZFS directory. Two, `zfs.sls` and `pool.sls`, are used to create ZFS and so are only used at build time. The third state, `dataSets.sls`, is called with the meta state. This state will create ZFS datasets. You can create more ZFS data sets by adding them to this state and then running `salt '*' state.apply`.

## Samba

In our Samba directory we have our `smbPackages.sls` state which will install all packages needed for Samba. If the packages are already installed they then get updated. The `user.sls` state will create a user called `test` and will create an smb user called `test` with the password `test`. As this NAS box is intended to be a play ground/testing tool I decided to handle the password in this way. We then have a directory called `files` containing our smb config file. You will use this file to add shares. It is applied by running the `init.sls` state.


## NFS

We have two states in this directory. Both are called by the meta state. The `nfsPackages` state will install all packages needed for NFS. If the packages are already installed they then get updated. The `exports` state defines our NFS exports. If this file has been changed then salt will run `exportfs -ar` to refresh exports. 


## Services

These states simply check that status of programs. When running `salt '*' state.apply` the state will check to see if the services defined in the state are running. If not then the state will attempt to start them.
