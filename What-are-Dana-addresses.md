# What are Dana addresses

Although Dana is a silent payments wallet, you might be surprised that the Silent Payment address is actually fairly hidden.
Instead, the primary way a user can identify themselves to receive payments is by sharing their 'Dana address'.
Dana addresses have the form of `username@danawallet.app`.

Under the hood, Dana addresses are BIP353 addresses, also called ['Human-readable addresses'](https://bitcoin.design/guide/how-it-works/human-readable-addresses/).
We have opted to use the term 'Dana address' since we think this is a more user-friendly term than 'BIP353 address', but they are basically the same.

## Advantages of using Dana addresses

Unlike a regular silent payment address, which is a very long string of random-looking letters, a Dana address is much more easily readable.
It is also much shorter, meaning it can fit in places like a social media profile description.

We think these advantages dramatically increase the ease-of-use of using a Bitcoin wallet like Dana.
For this reason, we currently make it mandatory for new users of Dana to register their Dana address.

## Disadvantages of using Dana addresses

The biggest problem with using Dana addresses instead of the underlying silent payment address is that this puts an extra trust assumption on a domain owner.

When you make a new Dana address, for example `alice@danawallet.app` you are essentially trusting us, the owners of `danawallet.app`, to create a new record that points the username `alice` to your provided silent payment address.

Luckily, this step is relatively straightforward to verify.
After doing a registration request, the app will fetch the DNS record to make sure that the address is successfully registered.
Also, whenever the app re-launches, it will double-check that the known Dana address is still valid.

Another check that Dana performs to mitigate this risk is to double-check the validity of a Dana address whenever you try to send to a contact.

Say Alice added Bob as a contact, with Dana address `bob@danawallet.app`.
The first time that this contact is added, the app will store both the Dana address as well as the underlying silent payment address.
Every subsequent payment that Alice sends to Bob, the Dana address is checked to see if it is still pointing to the same underlying silent payment address.

If at any point the underlying address no longer matches, the app will display an error and refuse to allow Alice to send to this contact, as we can no longer be sure we are sending to the same person.
