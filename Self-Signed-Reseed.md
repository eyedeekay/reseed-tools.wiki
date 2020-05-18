Setting up a self-signed reseed on a hosting provider is very simple, requiring nothing more than properly configured DNS and the Go reseed software. You should already have DNS configured on your hosting provider, most provide this via an administrative panel which is specific to their platform. You will also need I2P installed on the server, either as a system service, ```sudo apt-get install i2p i2p-router``` or via the Java installer, ```java -jar install.jar```.

## Running the reseed software

### If you are running I2P as a user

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

### If you are running I2P as a service

However, if you are running I2P as installed by a Linux package manager, such as Debian or Ubuntu's dpkg/apt, then it will be running as a user called i2psvc and you will need slightly different permissions to view the directories required:

        I2P_UID=$(id -u i2psvc)
        I2P_GID=$(id -g i2psvc)
        docker run -itd \
            --name reseed \
            --user $(I2P_UID) \
            --group-add $(I2P_GID) \
            --publish 443:8443 \
            --restart=always \
            --volume /var/lib/i2p/i2p-config/netDb:/var/lib/i2p/i2p-config/netDb:z \
            --volume reseed-keys:/var/lib/i2p/i2p-config/reseed \
            eyedeekay/reseed \
                --signer=user@example.com \
                --tlsHost=yourdomain.com

## Backing up your reseed keys

Your reseed keys are absolutely unique and if you lose them, they can never be reproduced, only replaced. So you will need to back them up from inside the docker volume. In order to do this, you can just copy the whole directory from within the docker container like so:

        docker cp reseed:/var/lib/i2p/i2p-config/reseed ./reseed-keys

Keep these safe! They are very important.

## Scheduling updates and re-starts

Using the command you used to run the reseed service earlier, create the following script:

### Running I2P as a User

        #! /usr/bin/env sh
        docker pull eyedeekay/reseed
        docker rm -f reseed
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

### Runninng I2P as a Service

        #! /usr/bin/env sh
        docker pull eyedeekay/reseed
        docker rm -f reseed
        I2P_UID=$(id -u i2psvc)
        I2P_GID=$(id -g i2psvc)
        docker run -itd \
            --name reseed \
            --user $(I2P_UID) \
            --group-add $(I2P_GID) \
            --publish 443:8443 \
            --restart=always \
            --volume /var/lib/i2p/i2p-config/netDb:/var/lib/i2p/i2p-config/netDb:z \
            --volume reseed-keys:/var/lib/i2p/i2p-config/reseed \
            eyedeekay/reseed \
                --signer=user@example.com \
                --tlsHost=yourdomain.com

## Testing your Reseed

### Fetch the Reseed

Testing a reseed is pretty easy, you will need to use wget with a specific user-agent to fetch the i2pseeds.su3 file from the reseed URL. Since you're using a self-signed certificate, you will also need to ignore the CA errors. Use this command to fetch your reseed bundle:

        wget --user-agent="Wget/1.11.4" --no-check-certificate https://yourdomain.com/i2pseeds.su3

### Evaluate the file

First check and make sure it's the right kind of file:

        file i2pseeds.su3

Next, check the signatures and unpack the bundle.

        java -jar ~/i2p/lib/i2p.jar su3file extract -k reseed-keys/user_at_example.com.crt i2pseeds.su3

Finally, unpack the bundle and verify the age of the files inside. They should always be less than a day old.

        unzip i2pseeds.zip
        stat *.dat

## Submitting your public keys to the project

If all that worked, you are now ready to tell the project about your public keys. To do this, look at the key files you backed up earlier and attach the ones that end in *.crt to an e-mail. These are the **public** parts, which are safe to share. Sign that e-mail with GPG and send it to [email-address-to-be-added]() along with your own e-mail address where you can be reached.