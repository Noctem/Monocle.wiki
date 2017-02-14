Installing Requirements in FreeBSD.
When you try to do pip install -r requiremenst.txt in freebsd you will get a long error that comes back to alloca.h
Its a dependency that cannot be met due to the fact that alloca.h is not a part of free bsd. But luckily it is not needed either.
What you do is you download pycryptodomex and remove the #include alloca.h.

`sudo pip3 download pycryptodomex`

`tar zxvf pycryptodomex-3.4.3.tar.gz`

`rm pycryptodomex-3.4.3.tar.gz`

`cd pycryptodomex-3.4.3/src`

`vi pycrypto_common.h`

remove the line with #include "\<alloca.h\>" (in my case line 48)
save and exit. (:wq)

Repack the pycryptodomex-3.4.3 folder.

`tar -zcvf pycryptodomex-3.4.3.tar.gz pycryptodomex-3.4.3/`

now you should be all set to install pycryptodomex using the following command

`sudo pip3 install pycryptodomex-3.4.3.tar.gz`

After this you should be able to do sudo pip3 install -r requirements.txt and get the rest of the dependencies.