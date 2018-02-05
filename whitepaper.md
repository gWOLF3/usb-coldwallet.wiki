## General: 

For most people, crypto currency remains little understood and therefore, the security standards and best practices for how to securely store crypto assets are concurrently misunderstood. 2017 saw an enormous amount increased attention and investment in the crypto currency space— most people continuing to hold their investments in online exchanges. While this model in coincident with traditional the thought processes for investments which rely on the exchanges to secure and back their investments, most crypto exchanges remain without FDIC insurance standards or ability to recoup stolen funds. Because an exchange typically holds all the users private keys, if the security or accessibility of that exchange is compromised for any reason, the user may loose their assets without any means of repercussion. 

While the cold wallet market leaders such as Trezor or Ledger nano provide excellent solutions for cold wallet storage, many people who may only have small amounts invested and choose not to spend the extra $70-$100 remain unprotected. Therefore, I am proposing an cost efficient alternative to purchasing a specialized cold wallet by utilizing a USB drives unique UUID along with cryptographic proofing. By providing an everyday, easily understandable open source alternative to offline wallet storage, I hope to provide the ability for newcomers and microinvestors a low cost, relatively secure solution to storing their crypto assets. 

## Overview:

Most USB drives are produced with a unique UUID tag. UUID stands for universally unique identifier— a 128 bit number used to identify information in computer systems. According to wikipedia "The term globally unique identifier (GUID) is also used.

When generated according to the standard methods, UUIDs are for practical purposes unique, without depending for their uniqueness on a central registration authority or coordination between the parties generating them, unlike most other numbering schemes. While the probability that a UUID will be duplicated is not zero, it is close enough to zero to be negligible.

Thus, anyone can create a UUID and use it to identify something with near certainty that the identifier does not duplicate one that has already been, or will be, created to identify something else. Information labeled with UUIDs by independent parties can therefore be later combined into a single database, or transmitted on the same channel, without needing to resolve conflicts between identifiers." 

The general idea is that these UUIDs can only be called by a local machine, so we can use them as an additional security protocol for private key generation. By using a local command line tool to call this UUID and hashing it together with a unique passphrase using a SHA-256 to generate a private key, we can create a highly simplistic yet secure methodology for accessing an online wallet. This is because, rather than needing to write down our public key, or storing in browser, we can divide the security risk into two factors 1) an offline 128 bit key tagged to our USB drive and 2) an user generated password, which are never stored online. 










