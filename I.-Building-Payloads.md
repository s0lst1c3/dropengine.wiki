DropEngine is built around the principal of identifying discrete payload components and turning them into modules. The tool also provides built-in obfuscation, encryption, and symbolic substitution capabilities for evading signature-based detections.

# Anatomy of a Basic Payload

At their core, initial access payloads are relatively simple, and involve two major operations:

1. Load shellcode into memory
2. Execute the shellcode

* Terminology - Throughout the rest of this document, we'll refer to the subroutine responsible for performing these two actions as the Executor.

Due to the widespread use of application whitelisting technologies such as AppLocker, the Executor function that loads and runs our shellcode needs to be wrapped in a script or file that can be called by a LOLBAS / LOLBIN (for more information about LOLBAS / LOLBINs, see: [https://github.com/LOLBAS-Project/LOLBAS](https://github.com/LOLBAS-Project/LOLBAS)).

This means that our initial access payload requires three basic components in order to run: 

* Shellcode Runner - the outer wrapper that can be executed using a LOLBAS / LOLBIN.
* Executor - loads our shellcode into memory and executes it
* Payload main - application entrypoint that calls our Executor function

This structure is illustrated in the following diagram:

![](https://raw.githubusercontent.com/s0lst1c3/readme-images/master/lolbas-runner-wrapper-thing.png)

Most modern initial access payloads either follow this pattern, or are structured in such a way that they can be modified to use it. The next example, which is an MSBuild payload template from [MoveKit](https://github.com/0xthirteen/MoveKit), does a good job of illustrating this concept.

![](https://raw.githubusercontent.com/s0lst1c3/readme-images/master/msbuild-payload.PNG)

# Adding Payload Encryption

It's typically a good idea to protect your payloads with some sort of encryption. This prevents signature-based detections from flagging the most important parts of your payload, and makes it more difficult for human analysts to reverse engineer your dropper. Recall the basic payload execution process that we discussed in the previous section. If we update this process to include support for encrypted payloads, we have the following four steps:

1. Derive the payload's encryption key
2. Load encrypted payload into memory
3. Decrypt payload using encryption key to obtain plaintext shellcode
4. Load plaintext shellcode into memory and execute it

We won't go over the specifics of payload decryption / encryption for now (although if you're curious, feel free to check out [_**IV.-Payload-Encryption-Modules**_](IV.-Payload-Encryption-Modules)). Just be aware that in order to add encryption and key derivation capabilities to our payload, we need to give it the following two additional components:

* Decryption key function - Obtains, derives, or returns the payload's decryption key
* Decrypter - Uses the decryption key to decrypt the shellcode into plaintext

# Building Payloads

At minimum, we need to run DropEngine with the following flags to generate a payload:

* **Build** (`--build`) - This flag tells DropEngine that we are building a payload
* **Shellcode** (`--shellcode <path/to/shellcode>`) - This flag is pass our raw shellcode to DropEngine via its file path.
* **Interface** (`--interface <interface module name>`) - Used to select which Interface module to use. Interface modules are used to coordinate the payload's build process, and are usually specific to the payload's technology stack (e.g. .NET C#, Python, etc).
* **EKeys** (`--ekeys <list of ekeys here>`) - Used to select the ekey module used to generated the payloads encryption key (you can specify more than one if you'd like to use compound keying).
* **Crypter** (`--crypter <name of crypter module>`) - Used to select a payload encryption method (i.e. AES or XOR) 
* **DKeys** (`--dkeys <list of dkeys here>`) - This flags is used to select one or more dkey modules, which add decryption key derivation functions to your payload. For each ekey you select, you must select a corresponding dkey.
* **Decrypter** (`--decrypter <name of decrypter module>`) - Used to select a decrypter module, which adds a decryption subroutine to your payload. You must use a decrypter module that corresponds to the crypter module you selected using the --crypter flag.
* **Executor** (`--executor <name of executor module>`) - Used to select an Executor module, which adds an executor subroutine to your payload.
* **Runner** (`--runner <name of runner module>)` - Used to select an outer shell for your payload (e.g. MSBuild)
* **Mutator** (`--mutator <name of mutator module>`) - Used to select a symbol mutation module for your payload (if you don't want to mutate symbols, select mutator_null).

Notice that the Payload Main component is missing from the list of flags above. There's a reason for this -- it's bundled with the Interface so that you don't have to worry about it.

Additionally, you can use the `-o` flag to write your payload to a file, and the `--premodule` and `--postmodule` flags to add subroutines to your payload that execute before or after your shellcode (although we won't cover them in detail here). These flags are all optional.

The following example command shows the actual syntax for generating a payload:

**Command:**
```
python dropengine.py --shellcode shell.bin \
--interface csharp_runner_interface \
--ekeys ekey_static \
--dkeys dkey_csharp_static \
--crypter crypter_aes  \
--decrypter decrypter_csharp_rijndael_aes \
--executor executor_csharp_virtual_alloc_thread \
--runner msbuild_csharp_runner \
-o example.csproj
```

Of course, you'll need to select payload components that are compatible with one another, which is covered in the next section [II.-Listing-Modules](II.-Listing-Modules).

Detailed descriptions of all module types are provided in [Module-Types](Module-Types).


