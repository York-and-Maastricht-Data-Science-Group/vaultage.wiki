Based on this [table](https://en.wikipedia.org/wiki/Comparison_of_cryptography_libraries), not a lot of Java implementations seem to exist (the table could be outdated/imcomplete, though). The main ones are described below.

## Present in Java JDK ([Cipher](https://docs.oracle.com/javase/8/docs/api/javax/crypto/Cipher.html))

> Every implementation of the Java platform is required to support the following standard Cipher transformations with the keysizes in parentheses:

    AES/CBC/NoPadding (128) -> Symmetric
    [...]
    DES/CBC/NoPadding (56) -> Symmetric
    [...]
    DESede/CBC/NoPadding (168) -> Symmetric
    [...]
    RSA/ECB/PKCS1Padding (1024, 2048)
    RSA/ECB/OAEPWithSHA-1AndMGF1Padding (1024, 2048)
    RSA/ECB/OAEPWithSHA-256AndMGF1Padding (1024, 2048)

> These transformations are described in the [Cipher](https://docs.oracle.com/javase/8/docs/technotes/guides/security/StandardNames.html#Cipher) section of the Java Cryptography Architecture Standard Algorithm Name Documentation.

For Vaultage's current asymmetric needs, RSA seems to be the only supported one natively.

## BouncyCastle

This [library](https://www.bouncycastle.org) is MIT licensed, [maintained](https://www.bouncycastle.org/latest_releases.html), and provides Java and C# implementations.

### Supported Algorithms ([doc](https://downloads.bouncycastle.org/fips-java/BC-FJA-UserGuide-1.0.2.pdf))

> There are no direct public/private key ciphers available in approved mode. Available ciphers are restricted to use for key wrapping and key transport, see section 7 and section 8 for details.

The only ones that seem available for use without key agreement are:

- RSA
- ElGamal

Between these two, the recommendations ([r1](https://superuser.com/questions/541090/best-encryption-and-signing-algorithm-for-gnupg-rsa-rsa-or-dsa-elgamal/541162#541162), [r2](https://security.stackexchange.com/questions/72581/new-pgp-key-rsa-rsa-or-dsa-elgamal), may not be the best) show that the guarantees are similar with both, so they suggest using RSA with big key lengths (2K, 4K) (relevant [xkcd](https://xkcd.com/538/)).

With key agreement, the list of algorithms is longer, and it might be worth to review it ([see Section 5 of the documentation](https://downloads.bouncycastle.org/fips-java/BC-FJA-UserGuide-1.0.2.pdf))

## About RSA safety

It seems agreed that [textbook RSA is not safe](https://crypto.stackexchange.com/questions/1448/definition-of-textbook-rsa), but using an improved scheme that includes padding ([link1](https://crypto.stackexchange.com/questions/9106/rsa-padding-what-is-it-and-how-does-that-work), [link2](https://crypto.stackexchange.com/questions/8454/what-security-authorities-and-standards-reject-e-3-in-rsa-when-and-with-what)) improves this, and along with long keys it's the best RSA gets.

To select and appropriate RSA padding when using the Java Cipher implementation, [using "RSA" as algorithm selection should be avoided](https://stackoverflow.com/questions/32033804/which-padding-is-used-by-javax-crypto-cipher-for-rsa), because that would use the default of the java implementation, and could differ between two versions. As recommended in the link's answer, a fully qualified RSA Cipher string (one of the ones enumerated at the start of this page) should be selected.