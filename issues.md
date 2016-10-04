incoming torrent from irssi-autodl is handled by bash script that loads it in to aria2 via xmlrpc. iptable prioritizes the port aria2 is running on over all other ports, including rtorrent. 

Once the torrent is loaded, call --on-download-start which will execute the following tasks:

create torrent for xsite
create torrent for localhost
copy the original torrent to the correct directory

once aria has completed downloading, execute --on-bt-download-complete or --on-download-complete (*bt* seeds first, --seedtime should be 0) 

which will then:

- add fast resume data via fast_resume.pl to torrents for xsite, localhost and the original torrent
- check xsite to see if file has been posted already (wget, bash check for file name upper/lower)
 - if not yet available upload .torrent and post it to the correct thread (thread ID determined as $2 stored in autodl.cfg)
- upload to local tracker via hefurctl
- load all three torrents in rtorrent for seeding (set priority for xsite higher than original site)
- possible: load urlseed data via chtor
