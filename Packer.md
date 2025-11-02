# Packer

To automate the build, there are [packer] (https://developer.hashicorp.com/packer) files.

## macOS

You'll need a 'golden image' for packer to use. Create a Debian 13 VM called `debian13-base` with 2 x 5GB disks and 2 x 10GB disks. Save the VM into your Parallels directory in a directory called GoldenImages. Create a local user called `debian` with the password `debian`.

### Dependencies

You'll need `packer` and `ansible`.

You can use `brew` on macOS to install these Dependencies:

```
brew install ansible
brew tap hashicorp/tap
brew install hashicorp/tap/packer
```

## Variables

In the `zfs.pkr.hcl` file, you'll need to find:

```
# -------- Variables (top-level only) --------
variable "username" {
  type    = string
  default = "put your username here"
}
```

Change `put your username here` to the username on your mac.

## Build

Once the above is done run

`packer init .`

and

`packer validate .`

To make sure everything is happy.

Then run `packer build zfs.pkr.hcl`

## What Happens

When you run the packer build, the golden image is cloned and given the hardware resources of 6GB memory with 2 CPU cores and will name the VM `zfs`.

Packer will wait for SSH. Once ready, packer will SSH into the VM and will set the `debian` user to run sudo commands without having to enter a password.

Packer will then disable IPv6. This will make life a little easier when SSHing into the VM later (see last part of this doc).

Packer will then run the `son-of-anton` Ansible playbook. This playbook will make sure `git` is installed. Then will clone the son-of-anton repo to the VM. Once that's done, the playbook will run the `bootStrap.sh` script. Once the script has been run packer will shut down the VM.

The packer file will then register the VM in Parallels.

Once you're ready to jump into the VM simply start it up and you'll be in to a fully built file server.

Why not start and SSH into your newly created VM using cli?

Start the VM with

```
prlctl start zfs
```

Once the VM has booted SSH in with:

```
ssh debian@$(prlctl list -i zfs | grep -i 'ip address' | awk {'print $3'})
```
