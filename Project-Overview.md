#1. Project overview
This work was a personal project to try and understand how the cryptography, often referred to as Mikey Sakke,  described in RFCs [6507](https://tools.ietf.org/html/rfc6507), [6508](https://tools.ietf.org/html/rfc6508) and (parts of) [6509](https://tools.ietf.org/html/rfc6509) worked. I had a few personal goals for this development:

* Produce a simple (as possible), easy to build, 'C' implementation using OpenSSL for the maths.

* To make it as clear as possible, by reference out to the RFCs (6507-6509), where specific calculations were described and expected results were indicated, so that these could be checked i.e. A learning exercise/ tool, useful to others trying to understand what is going on internally.

* To only implement ECCSI and SAKKE. As shown in 'High Level System View" (below) my personal view is that there are many potential uses in various technologies and applications, not just for Multimedia where Mikey could be used for peer interaction. Isolating this part (the cryptography) from _Key distribution_ and _Peer interaction_ would allow others to build, not just Secure Multimedia solutions but also other applications using this core Crypto.

  As such, naming this project anything like __Mikey-Sakke-X__ _could_ be considered a bit of a misnomer as Mikey is about Key Management (distribution) in real time environments. This does __not__ in any way mean you can't take the output of this code and put it into I_Messages, as described in [RFC 6509](https://tools.ietf.org/html/rfc6509), I'm just not limiting you to that implementation (for Peer interaction) by bundling it all together.

  Additionally, this goal set sensible bounds for this project; As an individual I could not possibly hope to implement this Cryptography and a secure media application (possibly on several platforms) and a Key Management mechanism (e.g. KMS) within the timescale available to me whilst I took a break (~2-3 months). 

##1.1. Restrictions on use
None that I know of; You can use this code for free following the Apache 2.0 License. 

##1.2. Other implementations
There was an existing PoC (Proof of Concept) implementations which was invaluable to me in this project, for cross checking expected values. I have **a great deal** of respect for the people who worked on this. If you get the chance to check out that version, you can find it here [Secollab's Mikey-Sakke implementation](https://bitbucket.org/secollab/libmikey-sakke/wiki/Home).

I have recently heard of another implementation [Secure Chorus](https://bitbucket.org/securechorus). I do not know for sure if this is the product of the Secure Chorus Group _per se_. Also, I have not checked it out to have a look as I've been to busy doing this.

If you're investigating Mikey Sakke you might want to have a look at either or both of these two as well (or others, if you can find them) and decide, with respect to what you are trying to achieve, what works for you. The other two look to me like they are trying to provide a more complete solution, whereas this project solely concerns itself with the core ECCSI/ SAKKE crypto i.e. no peer interaction with Mikey, or, KMS interaction using the Secure Chorus specifications. Pick what's right for you.

If you know of any other freely implementations please let me know and I'll add them here (see Contact Details below).