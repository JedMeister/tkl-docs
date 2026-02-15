Server Security
===============

Security is one of the most important considerations when administering a
server. TurnKey Linux includes a number of applications and pre-configurations
intended to "harden" the default security of TurnKey servers - i.e. to make
TurnKey more secure OOTB (out-of-the-box).

However it is important to understanding that security is not an on/off switch
you just click to make your server secure. Server security is a continuum and
there are almost always usability trade-offs. To give an extreme (and silly)
example, you could make a physical server really secure by disconnecting it from
the internet and locking it in a safe. That would make it really hard for it to
be hacked - but also wouldn't make for a very useful server!

Also different server functionality has different potential attack vectors and
different usage patterns. One "hardened" config that reduces attack surface may
not interfere with your usage of one server. But that same config in another use
case (e.g. different server, different webapp, more users, remote vs local
users, etc) might make the server unusable in a particular usage scenario. So
security is not a "one size fits all" and will often require tweaks to balance
trouble free operation while maximizing security.

We aim to provide "sane" defaults that balance security with usability but that
means appealing to a "common denominator". There are often things that can be
tightened to match your use case without any difference perceivable by the user
but it's also possible to "tighten the screws" too much when "locking down" a
server. And even though we try to test our servers, as a small team with a
large range of appliances it's never possible to do exhaustive testing and
we've got it wrong a few times.

With all that in mind, the doc pages provided here should be considered a
starting point rather than the final word. They are also a "work in progress".
There will always be gaps and the ground is always shifting. Please see TODO.md
for things that we hope to cover. If you have ideas, or better still specific
info to add/update your contributions are warmly welcome.

The canonical source of these docs can be found on
[GitHub](https://github.com/turnkeylinux/tkl-docs/security/readme.md).
