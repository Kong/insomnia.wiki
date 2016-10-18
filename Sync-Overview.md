# Insomnia Sync

## Where are Keys Stored

- Symmetric key to encrypt/decrypt resources are stored encrypted on `ResourceGroup`
- Symmetric key (above) can be decrypted with `Account` private key or `Team` private key

## Encryption/Description

**Get keys as individual**

- Look up `ResourceGroup` by `id`
- Decrypt symmetric key that was included in `ResourceGroup`
- Decrypt `Resource`

**Get keys as team member**

- Look up `Team` by `id`
- Look up `ResourceGroup` by `id`
- Decrypt `Team` private key with `Account` private key
- Decrypt `ResourceGroup` symmetric key with `Team` private key
- Decrypt `Resource`