Github wikis are themselves git repositories. It is strongly advised that github not be relied upon as the only source for this information, and that you clone this wiki or otherwise export it from Github into your preferred format. Many of the reseed guides rely on the docker image of this repository, which you can build yourself via the Dockerfile in this repository, or pull from the [Docker Hub](https://hub.docker.com/r/eyedeekay/reseed).

General Reseed Guides
---------------------

### The old guide

I am critical of this guide for several reasons. It suffers from the same problem that many I2P guides suffer from, which is that it tries to create a general guide which covers several specific pieces of software. That makes it appear more complex than it actually is. It also assumes things about the environment people use that are not easy to rely upon, and implies that the operator needs to create scripts that are not really necessary on many platforms, or which can be improved or replaced with easier alternatives. However, for posterity, this guide is available in-i2p here: http://i2p-projekt.i2p/en/get-involved/guides/reseed or on the web here: https://geti2p.net/en/get-involved/guides/reseed.

### Running Services

 * [Reseed guide for Self-Signed Certificates](Self-Signed-Reseed)
 * [Reseed guide for a pre-existing Certificate](Reseed-with-an-Existing-Certificate)

### Bootstrap a router

 * [Manual reseed guide](Reseeding-from-a-File)
 * [Reseeding with a Proxy](Reseeding-with-a-Proxy)
 * [Generating a reseed bundle for a friend](Help-a-Friend-Reseed)

Reseed Guides by Platform
-------------------------

### Running Services

 * [Reseed guide for nginx/Let's Encrypt users](Reseed-for-nginx-docker-and-certbot)
 * [Reseed guide for Apache2/Let's Encrypt users](Reseed-for-Apache2-docker-and-certbot)
 * [Reseed guide for OnionV3 services with HTTPS for authentication](Reseed-for-OnionV3+HTTPS)
 * External: [Phong's Cloudflare Guide](https://homepage.np-tokumei.net/post/notes-i2p-reseed-over-cloudflare/)
 * External: [Phong's IPFS/Cloud Guide](https://homepage.np-tokumei.net/post/notes-censorship-resistant-i2p-reseeding/)

### Bootstrap a router

 * [Reseeding over Tor](Reseed-over-Tor-Proxy)
 * [Adding a new reseed to your router locally for testing](Test-a-new-Reseed)

Participating in the Wiki
-------------------------

 * [Guidelines for Participants](rules)
 * [Universal Guides/Reusable Parts](Universal-Guides-and-Re-Usable-Parts)
 * [Periodically exporting this wiki locally](export)
 * [Adding pages from this wiki to I2P MediaWiki](wiki)
