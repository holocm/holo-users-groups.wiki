Versions 1.2 and 1.3 tracked which users and groups have been provisioned by holo-users-groups, by writing a single file like this:

```
$ cat /var/lib/holo/users-groups/state.toml
ProvisionedGroups = ["firstgroup", "secondgroup"]
ProvisionedUsers = ["firstuser", "seconduser", "thirduser"]
```

Version 2.0 abandons this format and uses **base images** and **provisioned images** instead. The main difference is the base image, which records the state of the user or group just before the first provisioning. This change allows holo-users-groups to make more competent decisions when cleaning up an entity that is not needed anymore.

When migrating to version 2.0, ...