> [!IMPORTANT]
> Before making API calls, client must be [initialized](https://github.com/Lazco-Studio/VirtFusion/wiki/Initialization).

## Add
[Official documentation](https://docs.virtfusion.com/api/#api-SSH_Keys-Add)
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

## Delete
[Official documentation](https://docs.virtfusion.com/api/#api-SSH_Keys-Delete)
```ts
const sshKeyId = 1;  // Replace with your SSH key ID

const deleteSshKey = await virtfusion.sshKeys.delete(sshKeyId);
```

## Retrieve a users SSH keys
[Official documentation](https://docs.virtfusion.com/api/#api-SSH_Keys-Retrieve_a_users_SSH_Keys)
```ts
const userId = 1;  // Replace with your user ID

const retrieveSshKeysByUser = await virtfusion.sshKeys.retrieveUser(userId);
```