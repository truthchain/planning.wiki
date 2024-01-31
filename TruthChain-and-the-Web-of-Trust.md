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

So far we've talked about trusting _people_, but what about the claims themselves? There are two ways to approach this: counterclaims and voting.

It must only be possible to vote on rebuttals or critiques of claims, to the effect of "this is a good point", or "that's a good distinction to make". Voting also has a place for promoting claims as interesting, current, or relevant content.

However, the truth of a claim must **never** be based on _number of votes_. Because relying on "number of votes" for truth is literally the definition of the [Bandwagon fallacy](https://en.wikipedia.org/wiki/Argumentum_ad_populum).

Using counterclaims is more robust, but requires the introduction of logic. Logic processing (automated reasoning) is a planned part of the TruthChain system, but its details are outside the scope of this page.

Let's start with an example:
- Bob: an alien spacecraft landed in my backyard last night.
  - TruthChain: how do you know? what did you see? where were you when it happened? were you sober and alert? how did you know it wasn't... etc.
  - Bob: (provides details). 
  - TruthChain: stores claim f00b45 "Bob said he saw an alien ...".
- Carol: that's not possible
  - TruthChain: That's not a claim. A negative claim commits the fallacy of "argument from silence" unless you can prove it's not possible.
- Steve: Bob's a liar.
  - TruthChain: how do you know?
    - Steve: I just feel like it's true.
    - TruthChain: this is not a valid claim. Ignored.
- Ann: Bob's a liar.
  - TruthChain: how do you know?
    - Ann: last year Bob asked me to collude with him to make up a story in order to get himself on the news.
    - TruthChain: now that's a claim! Please tell me details: (... asks when / where / what / etc).
    - Ann: (provides details).
    - TruthChain: stores claim a6613 "Ann said she witnessed Bob colluding to lie ...".
  - TruthChain: it sounds like you're applying reasoning principle 19f8 "a person who colludes to lie is a liar", and reasoning principle 0001: "a liar should not be trusted as a witness". Is that right?
  - Ann: yes.
- Scott: Bob does mushrooms.
  - TruthChain: how do you know?
  - Scott: he buys them from ... my friend.
    - TruthChain: how do you know?
      - Scott: ok he buys them from me.
        - TruthChain: when?
        - Scott: recently, like last month.
    - TruthChain: stores claim f5a70 "Bob bought mushrooms last month"
    - TruthChain: did you see him take the mushrooms?
    - Steve: yes
    - TruthChain: (asks where / when / etc).
    - TruthChain: stores claim 9af7 "Bob took mushrooms last month"
  - TruthChain: It sounds like you're applying the reasoning principle 92ff "people who do mushrooms should not be trusted as eyewitnesses". Is that right?
  - Scott: yes.
- Larry: I am a septic system technician and I saw Bob's backyard today and it looks normal.
  - TruthChain: what did you look for? (... and other questions)
  - Larry: I looked for divots in the ground from landing pads, and for objects and grass blown by the wind, and found none of that.
  - TruthChain: stores claim 0628e "Larry saw no evidence ..."

From this discourse, the TruthChain processes rough statements from normal people into refined and precise claims, and uncovers relevant reasoning principles.

The TruthChain system will attempt to summarize the claims and related claims, but not try to say whether the claim is true or not. It might look like this:

> Bob claims he saw an alien in his backyard. We don't know much about Bob, and we shouldn't trust this claim based on the testimony of one person alone. If more witnesses come forward, this claim might have some weight.
> Ann came forward and claimed that Bob was a liar. If true, then if we accept reasoning principle 0001 "a liar should not be trusted", then we must not trust Bob's claim. 
> Steve also claimed ...


Each of these claims (from Bob, Ann, and Steve) can be commented on by others who might make counter those claims. For example, someone might claim that Ann is a liar.

Through this web of claims, the hope is that an algorithm can identify the liars by comparing their claims with the consensus. In plain words: if a person lies, and later it comes out that it was a lie, then they are known to be a liar. In the terms of a claim graph, it's harder to understand: if a person makes a claim, and later, more reliable people contradict that claim, then a new claim can get entered, saying "this person lied in this claim, and here's why". And people can either trust that or not, and it becomes part of their trusted knowledge corpus. ... but this is straying off-topic into the topic of knowledge graphs.

Is there an algorithm that can determine what's true, or who is lying and who is not? Maybe. Or maybe people can do it manually at first. But TruthChain's primary aim is to distill and document the claims themselves, so that _if it is possible_, the data is there in pure form. 

 