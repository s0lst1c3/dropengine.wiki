# Technical FAQ

## Who is this guide for?

This guide is for anyone who wants to develop their own DropEngine modules.

## Are there any prerequisites to reading this guide?

It is highly recommended that you familiarize yourself with DropEngine both at an operational and conceptual level prior to working through this guide. If you haven't read the rest of the docs yet, start there.

## What is a module?

From a developer's perspective, a module is dynamically loaded Python code that is executed by DropEngine during the payload creation process to accomplish one of the following tasks:

* generate payload components
* obfuscate or encrypt the payload
* generate dependencies for other module types (e.g. generating encryption keys for crypter modules)

## How are modules structured?
Modules fall into one of the following abstract categories:

* input modules
* output modules
* mutators

For descriptions of each of these modules types, please refer to __link to section__.

The subsections that follow will describe how these core modules types are structured.

### Input Modules

Input modules are 

#### Crypter Modules



Below is a template for creating a Crypter module.

**Template:**

```python
import base64
import hashlib
import config
import core.helpers.crypto

from base.input.crypter.crypter import Crypter  

class MCrypter(Crypter):

    def __init__(self):

        self.name = ''
        self.mtype = 'crypter'
        self.author = ''
        self.description = ''  

        self.compatible_interfaces = [
        ]

        self.compatible_omodules = [
        ]

    def add_arguments(self):
        #self.parser.add_argument(...
        pass

    def encrypt(self, pt, ekey_val):

        if type(pt) != bytes:
            pt = pt.encode()

        # encryption happens here
        return {

            'pt' : pt,
            'ekey' : ekey_val,
            #'ct' : ct,
            'options' : self.args.__dict__,     
        }
```

**Required Structure:**

Crypter modules meet the following requirements:

* Must be of type MCrypter
* Must inherit from type Crypter
* As with all modules, must make a call to `super().__init__()` at the start of the constructor
* Must have an `encrypt()` function (defined in the following subsection)

**Required Function: `encrypt()`**

All Crypter modules must have an `encrypt()` function that accepts plaintext shellcode and an encryption key as input, performs some action, and then returns a dictionary containing the plaintext, encryption key, ciphertext, as well as any command line arguments passed to the module.

* **Required inputs (positional arguments, in order):** plaintext, ekey_val
* **Required output (dictionary with the following minimum structure):** `{ 'pt' : plaintext, 'ekey' : ekey_val, 'options' : self.args.__dict__ }`

**Required Attributes:**

As with all modules, must make a call to `super().__init__()` at the start of the

* `name` - the name of the module
* `mtype` - the module type (must be set to 'crypter')
* `author`- the name of the module author
* `description` - a brief description of what the module does

* `compatible_interfaces` - a list of interface modules that are compatible with the module
* `compatible_omodules` - a list of compatible output modules (for example, a ekey module will have a list of compatible dkey modules)




## How can I create modules by hand?

## Can I automate the module creation process?

## What kind of source code does module maker support?

How to use module maker to convert code into 