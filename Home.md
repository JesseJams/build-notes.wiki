building aria2c 1.27 debian 8, install the following first:

libgnutls28-dev nettle-dev libsqlite3-dev libc-ares-dev libgmp-dev libxml2-dev zlib1g-dev


then configure the following:


./configure --with-ca-bundle='/etc/ssl/certs/ca-certificates.crt' --with-bashcompletiondir='/etc/bash_completion.d' --enable=static=yes