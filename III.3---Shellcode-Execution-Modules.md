DropEngine uses payload encryption to make droppers resistant to both reverse engineering efforts and signature-based detections. This capability is facilitated by the following module types:

* Crypters - Used to encrypt shellcode before it included in the rendered payload. All Crypters correspond to at least one Decrypter module.
* EKeys - Used to derive encryption keys that can be used by Crypter modules
* Decrypters - Subroutines that are rendered into the generated payload that can be used to reverse the encryption provided by one or more Crypter modules.
* DKeys - Used to derive decryption keys that can be used by Decrypter modules.

These module types are described in the sections that follow.