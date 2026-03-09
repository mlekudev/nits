Bitcoin Nits
============

8 bugs fixed. That's it. That's the fork.

![Bitcoin Nits](logo.png)

What is Bitcoin Nits?
---------------------

Bitcoin Nits is a fork of [Bitcoin Knots](https://bitcoinknots.org), which is a fork of [Bitcoin Core](https://github.com/bitcoin/bitcoin). It's forks all the way down.

We fixed 8 bugs. We changed the default to 2GB pruned. We gave it a louse for a logo. If any of this bothers you, the door is right there.

Bitcoin Nits connects to the Bitcoin peer-to-peer network to download and fully validate blocks and transactions. It does exactly what Knots does, except it does it with fewer bugs and less disk space. It also includes a wallet and graphical user interface, which can be optionally built.

Further information is available in the [doc folder](/doc), but honestly, it's the same docs. We fixed bugs, not prose.

Why "Nits"?
-----------

Knots → Nits. The logo is a louse. We fix bugs. *Bugs.* Come on.

If a parasitic insect on a black background scared you away from running your own node, you were never going to run your own node.

Why 2GB Pruned?
---------------

Because Bitcoin Nits is designed to be part of a full sovereign Lightning stack that runs on hardware you might forget about:

- A $5/month VPS
- A Raspberry Pi in a drawer
- Whatever you've got lying around — *na štapiću* (on a stick)

A pruned node validates everything a full node validates. It just doesn't hoard every block since 2009 like a digital packrat. 2GB is enough. You're enough.

The Stack
---------

Nits is the foundation layer of an integrated deployment:

| Component | What | Fork of |
|-----------|------|---------|
| **Nits** | Bitcoin node | Bitcoin Knots |
| **Luk** | Lightning routing | LND |
| **Strela** | Lightning hub | Alby Hub |
| **Hvat** | Mobile client | Alby Go |

Luk je luk. Strela je strela. Hvat hvata. (The bow is a bow. The arrow is an arrow. The catch catches.)

One `docker compose up` and you have your own node, your own Lightning, your own relay. No rendezvous through someone else's infrastructure. Sovereignty is not a feature request — suverenitet je zadana postavka (sovereignty is the default).

The hub requires active unlock from the Hvat client. A compromised server without you present cannot spend your funds. Your keys, your coins — not a slogan, an architecture decision.

Infestation
-----------

The goal is not one node. The goal is thousands of nodes that people actually run because the barrier to entry is a cheap VPS and five minutes. Nits spread. That's what they do.

Infestacija je plan. (Infestation is the plan.)

License
-------

Bitcoin Nits is released under the terms of the MIT license. See [COPYING](COPYING) for more information or see https://opensource.org/licenses/MIT.

Same license as Knots. Same license as Core. We're parasites, not pirates.

Development Process
-------------------

Upstream development takes place as part of [Bitcoin Knots](https://github.com/bitcoinknots/bitcoin) and [Bitcoin Core](https://github.com/bitcoin/bitcoin). We merge from Knots, Knots merges from Core. The chain of custody is clear.

If you find a bug — a real one, not the kind on our logo — open a pull request. If it's good, we'll merge it. If it's great, we'll push it upstream to Knots too.

Bug fixes only. We are not here to innovate. We are here to exterminate.

Samo popravci grešaka. Nismo tu da inoviramo. Tu smo da istrijebimo.

Testing
-------

Testing and code review is the bottleneck for development. Please be patient and help out by testing other people's pull requests. This is a security-critical project where any mistake might cost people lots of money.

Yes, the project with the louse logo is security-critical. Deal with it.

### Automated Testing

Developers are strongly encouraged to write [unit tests](src/test/README.md) for new code, and to submit new unit tests for old code. Unit tests can be compiled and run with: `ctest`. Further details on running and extending unit tests can be found in [/src/test/README.md](/src/test/README.md).

There are also [regression and integration tests](/test), written in Python. These tests can be run (if the [test dependencies](/test) are installed) with: `build/test/functional/test_runner.py` (assuming `build` is your build directory).

### Manual Quality Assurance (QA) Testing

Changes should be tested by somebody other than the developer who wrote the code. This is especially important for large or high-risk changes. It is useful to add a test plan to the pull request description if testing the changes is not straightforward.

Ozbiljno shvaćamo QA. Vrlo malo drugoga shvaćamo ozbiljno. (We take QA seriously. We take very little else seriously.)

Translations
------------

Translations can be submitted to [Bitcoin Core's Transifex page](https://explore.transifex.com/bitcoin/bitcoin/).

Or just learn Croatian. It's good for you.

---

*Nits. Luk. Strela. Hvat. Infestacija.*

*Fix bugs. Prune nodes. Spread everywhere.*
