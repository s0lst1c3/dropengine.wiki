# EKeys and DKeys

![](https://raw.githubusercontent.com/s0lst1c3/readme-images/master/yay-keys.jpg)

## Overview

## Key Types

### Environmental

### Remote Keys

## Key Stacking

DropEngine supports the use of Key Stacking, which is the practice of combining the results of multiple keying methods to create a single combined key. For example, a key could be comprised of four parts - a hard drive serial number, an external IP address, a nonce stored in the payload file, and a one-time key (OTK) retrieved over HTTPS. Stacked keys can be advantageous in that they can be more difficult to guess.

The concept of Key Stacking is illustrated in the following diagram, which describes how DropEngine organizes stacked keys within generated payloads.

![](https://raw.githubusercontent.com/s0lst1c3/readme-images/master/Picture1.png)

The exact syntax required to use Key Stacking is described in the next section.

## Selecting EKeys and DKeys

You can select and stack an arbitrary number of EKey and DKey modules. The only limitation is that you must select Ekey and Dkey modules that are compatible with one another, and are compatible with the interface that you're using.

To list all EKeys and DKeys that are compatible with your interface, use the `--list`, `--compatible`, and `--interface` flags as described in __link to generalized guide here__.

Once you've chosen a set EKey and DKey modules, you can instruct DropEngine to run them using the `--ekeys` and `--dkeys` flags as shown in the following example.

Command:
```
python dropengine.py --build [..snip..] --dkeys dapples doranges dgrapes dpears --ekeys eapples, eoranges, egrapes, epears [..snip..]
```

**_Note: You must provide an EKey modules for every DKey module you pass to DropEngine, and vice versa._**

**_Note: EKey and DKey modules must be passed to DropEngine in the same order. For example, if you plan on using EKey modules A, B, and C, which correspond to DKey modules 1, 2, and 3 respectively, then you must pass them as follows: --ekeys A B C --dkeys 1 2 3._**