Setting up a self-signed reseed on a hosting provider is very simple, requiring nothing more than properly configured DNS and the Go reseed software. You should already have DNS configured on your hosting provider, most provide this via an administrative panel which is specific to their platform.

Once you have DNS configured for your domain, download the reseed software. The easiest way to do this is with Docker. This command will work if you are running I2P as your own user, from your own home directory:

        docker run -itd \
            --name reseed \
            --user 1000 \
            --group-add 1000 \
            --publish 443:8443 \
            --restart=always \
            --volume $HOME/i2p/netDb:/var/lib/i2p/i2p-config/netDb:z \
            --volume reseed-keys:/var/lib/i2p/i2p-config/reseed:z \
            eyedeekay/reseed \
                --signer=user@example.com \
                --tlsHost=yourdomain.tld

However, if you are running I2P as installed by a Linux package manager, such as Debian or Ubuntu's dpkg/apt, then it will be running as a user called i2psvc and you will need slightly different permissions to view the directories required:

        docker run -itd \
            --name reseed \
            --user $(I2P_UID) \
            --group-add $(I2P_GID) \
            --publish 443:8443 \
            --restart=always \
            --volume /var/lib/i2p/i2p-config/netDb:/var/lib/i2p/i2p-config/netDb:z \
            --volume reseed-keyss:/var/lib/i2p/i2p-config/reseed \
            eyedeekay/reseed \
                --signer=user@example.com \
                --tlsHost=yourdomain.com

