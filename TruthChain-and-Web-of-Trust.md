Part of the purpose of TruthChain is to store information in its purest form (witness claims). But there must be more to the equation. How do you know who the witness is, and how can others discuss the details of the claim?

A witness claim has a few elements:
- An observation (what was observed?)
- A date (when?)
- A location (where?)
- Who is making the claim (says who?)

That fourth bit of information is the most important, because it really matters who is making the claim. A reliable person making a passing claim is worth more than a fool swearing on his mother's grave. If a person is honest, you can weigh and measure their statements. But if a person is dishonest, anything they say could be a lie or exaggeration.

In a distributed system like TruthChain, the identity of the witness is a _public key_ — a string of characters that can be publicly shared, but that corresponds (cryptographically) to a _private key_ that is only known by one person. Only the holder of the private key can correctly sign messages that match the public key. It's because of math, or something. A public key is publicly visible on a signed message, so that is an identifier of the person who signed the message.

But the problem is: how do you know who belongs to which public key? Anyone can generate a public-private key pair using openssl, and sign messages claiming "I am he". Impersonation is trivial. Any internet troll can grab your first and last name and your picture from online, and claim they are you, just with a new public key. There is no blue checkmark next to a public key ... or can there be?

This is where Web of Trust (WoT) steps in.

# Web of Trust

In a decentralized world, we must build a network of attestations saying "this is a real person I know", i.e. "I know that this public key is the one that belongs to this person that I know". It starts from you. You need to trust your immediate network — whether you meet in person and exchange keys like the old PGP signing parties (do they still do that?) — or whether you put trust in a "supernode" that curates trust professionally. In the end, you trust a set of public keys, and those public keys may vouch for other public keys, which vouch for others — forming a web. To become a part of a web of trust, someone needs to trust you, saying "I know this person in real life and this is their public key".

The web of trust will grow until it covers the whole world. If a public key is part of the web of trust, you can look up the public key to see how it connects to you — who vouches for it, who vouches for them, etc, etc, until you reach the people you directly trust.

There are interesting problems with this, however. If a node is in the Web of Trust, do you trust them? Should you trust those who vouched for them, along the chain of vouching? Should there be attenuation? What if there's a bad actor, or a compromised private key? Should trust be grayscale instead of black-and-white?

Perhaps a good algorithm can resolve all of these concerns, but there is a most basic option that also solves them: the manual option. It should be possible to configure your web of trust to trust no one, but manually assign your own trust. The web of trust will be consulted, but you will decide who is trusted and who is not.

# Vouching

There is a difference between saying "I know him" and "I trust him". Similarly, to say "he is a real person" is not the same as saying "he knows who the real people are".

In a Web of Trust, there must be two types of attestations:
1. attesting that a public key is a real person you know
2. attesting that this person's word is reliable.

A keen observer will notice that #2 is missing a key part: context — "reliable for what?" For everything? Perhaps, yes, because "a reliable witness does not lie" (Proverbs 14:5). We'll get back to that. But for our immediate purposes we can say the person needs to be reliable in the area of #1 (reliably asserting personhood). But what about being reliable in #2 also (reliably asserting who is reliable...). You'll notice this is recursive: "reliable for what?". It's recursive because you can say "I trust Jim when he says he trusts John when he says he trusts Pete when he says Sam is a real person".

# Attenuation

A person can be honest but still be wrong, so trust should never be assigned at 100%. Everybody is wrong sometimes. Besides, the web of trust needs to attenuate somehow, or else an assertion from 50 steps away would be the same as if it were one hop away. Trust is multiplied, so the farther away an assertion is, the less trusted it is.

Here's an example:
- I trust Jim at 99%
- Jim trusts John at 5%
- John trusts Pete at 99%
- Pete says Sam is a real person.

What should be my reliability that Sam is a real person? It's `0.99 × 0.05 × 0.99 = 0.049005`, or about 5%.

Perhaps a threshold can be applied at 50% (or 70% or 90%) to filter out unreliables. The exact threshold value is TBD, and perhaps user-defined.

# Ranking claims

So far we've talked about trusting _people_, but what about the claims themselves? There are two ways to approach this: opinion-voting, and counterclaims.

Voting based on opinion _may_ be useful, but it's not ideal because it's the Bandwagon fallacy. Just because many people believe a claim doesn't make it true. However, voting does have a place for promoting useful and insightful content, which is _otherwise_ ranked (ranked by the algorithm, not by votes)