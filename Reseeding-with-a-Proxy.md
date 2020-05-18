Because I2P reseeds are fairly simple to block, I2P users who have issues can re-seed through a proxy. This procedure is very simple, if you have a proxy to re-seed through. For the purposes of this tutorial, we can use Tor, but if you do not have Tor or the ability to connect to Tor, you may need to set up a proxy somewhere on a network you control, find an open web proxy to use, or ask a friend to help you by setting one up on your behalf. Each of these procedures will require modeling threats against the proxy that you use to reseed, which will be able to tell that you are using it to bootstrap your I2P router.

## Identify that a reseed has failed

If a reseed has failed, your I2P router will show an error in the sidebar on [http://127.0.0.1:7657/home](http://127.0.0.1:7657/home) reading that a reseed had failed.

## Configure your I2P router to reseed via a proxy

Visit [http://127.0.0.1:7657/configreseed](http://127.0.0.1:7657/configreseed) in your browser and scroll to the bottom. You should see a large box titled "Reseed Configuration" and a number of text boxes and radio buttons.

![Regular Reseed](https://raw.githubusercontent.com/eyedeekay/reseed/master/reseedconfig-0.png)

 * Find the text box labeled 'HTTPS Proxy Host' and change the value to ```127.0.0.1``` or your preferred proxy host.
 * Find the text box labeled 'HTTPS Proxy Port' and change the value to ```9050``` or your preferred proxy address.
 * Find the radio button labeled 'SOCKS5 Proxy' and click it to activate it. If you are using a web proxy, use HTTP or HTTPS instead as appropriate.

![Reseed with Tor](https://raw.githubusercontent.com/eyedeekay/reseed/master/reseedconfig-1.png)

## Reseed again

Click the button that says "Save Changes and Reseed Now" to re-attempt a reseed.