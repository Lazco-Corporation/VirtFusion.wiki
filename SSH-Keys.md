> [!IMPORTANT]
> Before making API calls, client must be [initialized](https://github.com/Lazco-Studio/VirtFusion/wiki/Initialization).


## Retrieve a users SSH keys
```ts
const userId = 1;  // Replace with your user ID

const retrieveSshKeysByUser = await virtfusion.sshKeys.retrieveUser(userId);
```

## Delete
```ts
const sshKeyId = 1;  // Replace with your SSH key ID

const deleteSshKey = await virtfusion.sshKeys.delete(sshKeyId);
```

## Add
```ts
const userId = 1;  // Replace with your user ID
const name = "My SSH Key";  // Replace with your SSH key name
const publicKey = "ssh-** ********";  // Replace with your SSH key public key

const addSshKey = await virtfusion.sshKeys.add({
  userId,
  name,
  publicKey,
});
```