# Group

The group application that I had to pentest can be found at the link: [here](https://github.com/SimonGschnell/InformationSecurityProject)

# Report

Overall the application were secured in the most basic methods, such as SQL injection and XSS attacks. The solutions were strong enough in order not to be broken by a second attacker. 

For the CSRF attack, I was able to send an email from an unauthorized party such as another page of the browser, just by exploiting the fact that no security tokens were used, or any kind of authentication method.

The second big pitfall that I found was in the implementation of the cryptography algorithm. The fact that the public and private key were not of an adequate size were the attack vector to find the private key, and therefore to be able to decrypt any message that could be intercepted.

_NOTE:_ 
Since the bad implementation of the generation of the keys, it is a consequences that also the digital signature is exposed. Since the key for encrypting is exposed, someone does not even need to use the birthday attack. One can just change the message, change the message digest and then encrypt with the discovered private key and then pretend to be the real sender.

This 2 successfully attacks are explained better in the folder ./cracking_server_group_Simon_Gschnell

# Result

Some suggestions having read the code, would be to use a bigger salt value in order to slow down even more the attacker at the cost of basically just a couple more bytes of memory.

Another suggestion would be to put a stronger password as the database and never use the root user as the interactor to the database. Just for testing purposes is fine, but for production is very risky.



