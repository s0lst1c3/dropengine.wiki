# Interfaces

Interface modules are used to orchestrate the payload creation process and facilitate data transfer between individual payload components. Interfaces typically implement the following workflow:

1. **Mutate symbols** - the Interface systematically mutates the symbols of all Output Modules using the selected Mutator module
2. **Merge Imports** - the Interface consolidates all Output Module dependencies into a single list, eliminating any duplicates
3. **Run Input Modules** - the Interfaces runs all Input Modules. The results of all EKey modules are combined into a single encryption key. The selected crypter module is used to convert the shellcode into ciphertext.
4. **Transfer data to Output Modules** - The Interface facilitates the transfer of any data that needs to be sent between output / input modules.
5. **Payload rendering** - all output modules are rendered and combined into a single payload

The exact steps involved with this process may differ depending on the target programming language or environment.

## Selecting Interfaces

You should try to select an interface that matches the programming language or environment that your payload will be written in. For example, if you are creating a .NET payload written in C#, you need to select the interface module that corresponds to that format.

To list all available interfaces, use the `--list` flag as shown in the following example.

**Command:**
```
python dropengine.py --list interfaces
```

To instruct DropEngine to use a specific interface, use the `--interface` flag as shown below.

**Command:**
```
python dropengine.py --build [..snip..] --interface some_interface_type [..snip..]
```

# Runners
Runners are outer wrappers that encapsulate the entirety of the payload. These are typically LOLBAS / LOLBIN specific formats such MSBuild or HTA files. In essence, runners are the "type" of payload that you are building.

## Selecting Runners
You can only select one Runner per payload, and the Runner you select must be compatible with the Interface you are using.

To list all Runners that are compatible with your interface, use the `--list`, `--compatible`, and `--interface` flags as described in __link to generalized guide here__.

Once you've chosen a Runner, you can use the `--runner` flag to instruct DropEngine to use it, as shown in the following example.

**Command:**
```
python dropengine.py --build [..snip..] --runner msbuild_runner [..snip..]
```
# Payload Encryption

DropEngine uses payload encryption to make droppers resistant to both reverse engineering efforts and signature-based detections. This capability is facilitated by the following module types:

* **Crypters** - Used to encrypt shellcode before it included in the rendered payload. All Crypters correspond to at least one Decrypter module.
* **EKeys** - Used to derive encryption keys that can be used by Crypter modules
* **Decrypters** - Subroutines that are rendered into the generated payload that can be used to reverse the encryption provided by one or more Crypter modules.
* **DKeys** - Used to derive decryption keys that can be used by Decrypter modules.

These module types are described in the sections that follow.

# Crypters and Decrypters

Crypters are Input Modules that convert plaintext shellcode into ciphertext. Decrypters are Output Modules that generate a payload component that can be used to reverse the effects of a Crypter module.

## Selecting Crypters and Decrypters

You can only select one Crypter and one Decrypter per generated payload. The Crypter and Decrypter you select must be compatible with one another, as well as the interface module that you are using.

To list all Crypter and Decrypter modules that are compatible with your interface, use the `--list`, `--compatible`, and `--interface` flags as described in __link to generalized guide here__.

Once you've chosen a set of Crypter and Decrypter modules, you can instruct DropEngine to run them using the `--crypter` and `--decrypter` flags as shown in the following example.

**Command:**
```
python dropengine.py --build [..snip..] --crypter do_some_crypto --decrypter undo_some_crypto [..snip..]
```

# EKeys and DKeys

EKey modules are executed prior to payload generation, and are used to derive encryption keys that can be used by DropEngine's Crypter module to encrypt the payload. DKey modules are rendered into the payload itself, and are used to derive the keys used by the payload Decrypter component to convert the encrypted shellcode into plaintext.

## Key Types

DropEngine currently supports three basic key types:

* **Static**
* **Environmental**
* **Remote**

These key types are described in the subsections that follow.

### Static

Static keys are the most basic key type offered by DropEngine, and consist of a hard-coded encryption key that is stored within the payload itself. These keys can be advantageous in that they are highly simplistic and don't require a lot of moving parts. However, they offer no expectation of payload privacy in the event that your dropper is compromised.

### Environmental

Environmental keys are derived entirely or in part from one or more values in the target execution environment (e.g. active username, external IP, hard drive serial number). Environmental keys are advantageous in that they are difficult to guess (the actual encryption key is not stored in the payload), and that they allow highly targeted attacks (the shellcode will only be decrypted on machines with the key's required attributes). 

This is a topic that has already been covered in detail in other places, so this guide won't cover it in any level of depth. However, if you'd like to know more about environmental keying, this blog post (and the work it cites) is a good starting point:

* [https://adapt-and-attack.com/2017/11/15/keying-payloads-for-scripting-languages/](https://adapt-and-attack.com/2017/11/15/keying-payloads-for-scripting-languages/)

### Remote Keys

Remote keys are retrieved by the payload from a remote source over HTTP(S), DNS< or some other communication channel. Remote keys are particularly effective when combined with well-designed non-attributable attack infrastructure (e.g. placed behind a redirector). One advantage to using remote keys is that they are not stored in the payload file, and can be protected in transit using TLS. They are also less targeted than environmental keys, which could be advantageous in some situations. 

As with environmental keying, remote keying is a fairly old concept that has already been covered in detail elsewhere. Once again, I recommend using the following blog post (and the work it cites) as a starting point:

* [https://adapt-and-attack.com/2017/11/15/keying-payloads-for-scripting-languages/](https://adapt-and-attack.com/2017/11/15/keying-payloads-for-scripting-languages/)

DropEngine currently only supports one set remote key modules, which are `dkey_remote_csharp_otk_http` and `ekey_one_time_remote_http`. To use these keys, you'll need to select them as you would any other corresponding set of EKey and DKey modules (described in later sections).

When these modules are used as part of a payload, the encryption key is stored in a local SQLite database along with a unique identifier.

![](https://raw.githubusercontent.com/s0lst1c3/readme-images/c76dddcdd493a18866e975a721572ae8af13c3d3/Untitled%20Diagram.png)

The stored key can then be made available to the payload by running DropEngine's integrated key server, as shown in the following command:

**Command:**
```
# make otk available on port 443
python remote_otk_server.py --lport 443 --lhost 0.0.0.0
```

The unique identifier can then used by the payload to retrieve the encryption key from key server over HTTP(S). When the payload is successfully retrieved, the key server deletes it from the database.

![](https://raw.githubusercontent.com/s0lst1c3/readme-images/c76dddcdd493a18866e975a721572ae8af13c3d3/remote-keying-diagram.png)


## Key Stacking

DropEngine supports the use of Key Stacking, which is the practice of combining the results of multiple keying methods to create a single combined key. For example, a key could be comprised of four parts - a hard drive serial number, an external IP address, a nonce stored in the payload file, and a one-time key (OTK) retrieved over HTTPS. Stacked keys can be advantageous in that they can be more difficult to guess.

The concept of Key Stacking is illustrated in the following diagram, which describes how DropEngine organizes stacked keys within generated payloads.

![](https://raw.githubusercontent.com/s0lst1c3/readme-images/master/Picture1.png)

The exact syntax required to use Key Stacking is described in the next section.

## Selecting EKeys and DKeys

You can select and stack an arbitrary number of EKey and DKey modules. The only limitation is that you must select Ekey and Dkey modules that are compatible with one another, and are compatible with the interface that you're using.

To list all EKeys and DKeys that are compatible with your interface, use the `--list`, `--compatible`, and `--interface` flags as described in __link to generalized guide here__.

Once you've chosen a set EKey and DKey modules, you can instruct DropEngine to run them using the `--ekeys` and `--dkeys` flags as shown in the following example.

**Command:**
```
python dropengine.py --build [..snip..] --dkeys dapples doranges dgrapes dpears --ekeys eapples, eoranges, egrapes, epears [..snip..]
```

**_Note: You must provide an EKey modules for every DKey module you pass to DropEngine, and vice versa._**

**_Note: EKey and DKey modules must be passed to DropEngine in the same order. For example, if you plan on using EKey modules A, B, and C, which correspond to DKey modules 1, 2, and 3 respectively, then you must pass them as follows: --ekeys A B C --dkeys 1 2 3._**

# Mutators

DropEngine supports the use of Mutator modules to transform variable, function, and class names found within generated payloads. This allows generated payloads to circumvent signature-based detections.

![](https://raw.githubusercontent.com/s0lst1c3/readme-images/master/symbolic-mutation-diagram.png)

## Selecting Mutators

You can select a single mutator per payload. Additionally, mutators are Interface agnostic, which means you don't have to worry about finding one that is compatible with the rest of your payload.

To list all available mutator payloads, just use the `--list` flag as shown in the following example.

**Command:**
```
python dropengine.py --list mutators
```

To specify a mutator to use with the

To instruct DropEngine to use a specific mutator, use the `--mutator` flag as shown below.

**Command:**
```
python dropengine.py --build [..snip..] --mutator rot13 [..snip..]
```

# PreModules and PostModules

PreModules and PostModules are subroutines that execute before or after your payload's shellcode is executed. For example, it can sometimes be useful to perform sandbox checks or execute an AMSI bypass prior to executing the main portion of the payload. PreModules can be used for both of these tasks. Similarly, it sometimes makes sense to perform cleanup routines prior to terminating the payload process. PostModules can be used for this role.

![](https://raw.githubusercontent.com/s0lst1c3/readme-images/master/premodules-and-postmodules-diagram.png)

## Selecting PreModules and PostModules

You can select an arbitrary number of PreModules and PostModules to include in your payload, so long as they are compatible with the Interface module you selected. 

To list all PreModules or PostModules that are compatible with your interface, use the `--list`, `--compatible`, and `--interface` flags as described in __link to generalized guide here__.

Once you chosen a set of PreModules and PostModules, you can instruct DropEngine to run them using the `--premodules` and `--postmodules` flags as shown in the following example.

Command:
```
python dropengine.py [..snip..] --premodules pre1 pre2 --postmodules postA postB [..snip..]
```

PreModules and PostModules will be executed by your payload in the order they are listed as they are passed to DropEngine via the command line (in the example above, `pre1` would be executed before `pre2`).