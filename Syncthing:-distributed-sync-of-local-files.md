## Introduction

[Syncthing](https://syncthing.net/) is a file-focused synchronization app that allows to sync files in different user devices.

Some important characteristics:

- Open source (Mozilla Public License 2.0)

- Fully multiplatform (desktop and mobile). The less-supported seems to be IOS, though.

- Device-based, no user-based (detailed below).

- Distributed, i.e., there are no central servers that store the data, but all devices store the data themselves according to their configurations. The only central servers that are required for Syncthing to work are a set of [discovery servers](https://docs.syncthing.net/users/stdiscosrv.html) that allow devices to find each other (one can also host their own discovery servers if desired).

- Very very [configurable](https://docs.syncthing.net/users/config.html). It may even bee too configurable for the average user. Fortunately, XML configuration files could be initialized for these users if necessary.

## What Syncthing can do

### Sync files across mutually accepted devices

In Syncthing, there is no concept of "user", but of "device". Every device has an ID, which is publicly broadcasted so other devices might find it. Publicly showing this ID has no [security implications](https://docs.syncthing.net/users/security.html) other than allowing others to know your IP address and that you are using Syncthing.

Only two devices that have accepted each other can start sharing information. Then, what information is shared is configurable, allowing for instance to have devices that own "master folders", i.e., only changes belonging certain device(s) are propagated among the nodes, among other things. As I said, it is very very configurable.

## What Syncthing cannot do

### Sharing folders with "other users"

Syncthing is thought to be a personal file sharing service. There is no notion of "user" in syncthing, only devices identified by an ID, so there is no special support to share individual files between users of syncthing. 

Although it might be possible to configure special folders to be shared between users by following certain conventions, it is probably a tedious process for each time we would like to share some file with someone and, if this process is too complex, it might be prone to manual misconfiguration which may cause extra unwanted data to be exposed in the synchronization.

### Encrypt data locally

Syncthing allows to securely transmit data between devices - but it does not encrypt data in local disks. If that functionality is required (and I think for the purposes of Fairnet it probably is), then another third party tool should be used in conjunction with Syncthing. This tool should be able to provide vaults that contain user's personal data, and access to these vaults should be controlled, e.g. user login into its vault. [Cryptomator](https://cryptomator.org/) is an example of a multi-platform tool for that (update: it has a [wiki](https://github.com/alfayohannis/rdbd/wiki/Cryptomator:-encrypted-local-vaults) entry now!).

## What Syncthing could be good for in Fairnet

As discussed, Syncthing could be used for sharing personal data across the devices of each single user. Also, it offers two main advantages over other synchronization mechanisms:

- It is distributed, e.g., all connected devices share the information with each other without depending on a central server (apart from the discovery servers mentioned in the introduction). This can be considered better than centralized solutions such as Nextcloud, Dropbox, Google Drive, etc.

- It is open source, so the protocol used by Syncthing is visible and analyzable in the source code. This puts Synchting in a better position when compared with other distributed options such as Bittorrent/Resilio Sync, where the protocol is not visible and may have security flaws.

