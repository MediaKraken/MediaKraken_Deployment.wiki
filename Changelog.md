 <ul style="color:white;">
        <li><b>dev - minor fixes, redo of how media classes work to shrink db and number of db calls, media match cleanup reducing calls, Alpine 1.11.3 base image, FFmpeg 4.2.1, pgbouncer 1.12.0, swarm bouncer fix, Postgresql 11.6</b>
        <li><i>dev (2019/08/21) - haproxy before pgbouncer for load balancing, set session for pgbouncer, Twisted 19.7.0, Docker Swarm implementation, Postgresql 11.5, bug fixes
        <li>dev (2019/07/28) - upgrade pgbouncer, move to debian 11.4 Postgresql release, move to static volumes
        <li>dev (2019/07/06) - NodeJS upgrade, ELK upgrade to 7.2.0, pypy upgrade, pgadmin upgrade, split Pika from reactor, proxy build option, Alpine 3.10 base image, remove flask-pika, alot of Cron fixes, misc bug fixes, PostgreSQL 11.4, RabbitMQ 3.7.15, numeric formatting via Flask-Pagination fork, grab latest libretro cores, improved ssl security for webapp, security lint/test/etc stack
        <li>dev (2019/06/17) - device scan, py3 fixes, remove jquery UI, fontawesome 5.6.1 and glyphicons, vdpau and vaapi compiled into FFMPEG, x264 20181217, basic Crestron discovery, http2 from Nginx, PostgreSQL 11.2, Bootstrap 4.3.1, FFMPEG 4.1.3, x265 3.0, x264 20190312, Nginx 1.15.9, Videojs 7.4.1, Alpine 3.9 base added, remove OpenSMTP, added some adult lookup and Pornhub search, DosBox via web, RetroArch via web
        <li>dev (2018/11/25) - base inotify, mount containers read only when possible, dlna discovery and some playback, lots of bug fixes, Nginx 1.15.6, x265 2.9, x264 20181023, RabbitMQ 3.7.8, Redis 4.0.11, FFMPEG 4.1, PostgreSQL 11.1, MusicBrainz 2018-08-14, videojs 7.3, Jquery UI 1.12.1
        <li>metadataformat - Sonos discovery, new metadata layout, new debugging containers, sql dump fixes, more Proxmox interfacing, pdf to speech, text to speech, Chromecast image, initial Dirble interface, Twitch record user, web comic base, Packtpub base, isbn support, Manami fetch and process xml, Pornhub api and fetch, HD44780 support, pi 16x2 LCD support, upnp base code, ebook code, Docker volume cleanup, Python3 osrandom fix, readd sigterms, Bootstrap 4.1.3, NGinx fix for serving static content, updated blacklist for ssl proxy, Fix NGinx logging locations, put Twisted reactor in dedicated containter, fixup Phillips Hue config files, better Phillips Hue control, layouts now in Pencil, fix some coalesce reads in tv shows metadata, fix 30 char limit for Docker names, shlex for little bobby tables, misc bug fixes
        <li>playback - alot of fixes, mv and music search code, Postgresql 10.5
        <li>webplay - Alot of fixes, Roku bif generation
        <li>alpine38 - Upgrade most images to Alpine 3.8
        <li>mkdev - Base Apple TV code, alot of web fixes for paths, FFMPEG/x264/x265 version bumps, fix up rabbit consumers, update node/yarn, rabbit que fixes
        <li>mkdev - Added base Sonos code, DLNA FS read, DMS, base comic code, base PI camera code, owm code and images, new lirc wrapper, base Tidal code, container for Tvheadend
        <li>quart - Replaced Flask with Quart. - Backed out changes!
        <li>py3 - Moved to Python3.
        <li>mkdev - redid internet speed test, improved chromecast playback, fixed Twitch
        playback, much improved search, misc fixes, Lightgallery 1.6.11, Nginx 1.14.0
        <li>castnow - improved Chromecast device discovery, PostgreSQL 10.4, FFMPEG 4.0
        <li>videojs - 6.8 and update other plugins, letter navigation start, alot of misc fixes
        <li>dev - Redis 4.0.9, FFMPEG version bumps, base images on 3.7 Alpine, RabbitMQ 3.7.4, Lightgallery 1.6.9, JQuery 3.3.1, Bootstrap 4.1, Wireshark container
        <li>0.7.11 - PostgreSQL 10.3, ELK cleanup, more Jenkins build, redid how docker compose and "one-off" containers are built/launched
        <li>0.7.10 - pyspeedtest, better automated testing, Jenkins CI, PGAdmin4, PostgreSQL 9.6.7
        <li>0.7.9/elk - Clean up disc read, basic videojs resume, base SoundCloud videojs, base Frame by Frame videojs, background videojs, base chapter videojs, libnfs support, scanning support via Sane, WebOS control, basic Samsung TV control via SOAP, basic pioneer control, basic Discogs support, basic TheSubDB support
        <li>0.7.8 - Base Excel code, Base Xbox Live code, lazy load images, base Soundcloud code, base Instragram code, base BeautifulHue code, ID3 tagging, base OpenSubtitles search, base Twilio support, YT api v3
        <li>0.7.7 - Redis 3.2.11, Nginx 1.13.6, PostgreSQL 9.6.6, different theaters (controller, thin, etc), bad bot blocker, base lms code, base weather code, base translation code
        <li>0.7.6 - Playback in client, control Samsung tv
        <li>0.7.5 - Listview for Kivy media list, parallel queries in PostgreSQL
        <li>0.7.4 - Read DVD/Bluray info, PostgreSQL 9.6.5
        <li>0.7.3 - Tasks instead of cron, Youtube playback, basic Youtube support, alot of search code, base LCD code
        <li>0.7.2 - Mail server, Calibre, base search code, PostgreSQL 9.6.4
        <li>0.7.1 - Better url link support, NVidia Cuda base code, basic control of Marantz equipment over network
        <li>0.7.0 - NGINX SSL Proxy to webserver, code cleanup, pika to metadata programs, ssl key reuse for server and website
        <li>0.6.x - Kivy update, use Twisted line reactor in server and client via Crochet, many metadata view fixes, use json for Twisted messages
        <li>0.5.0 - Fixes
        <li>0.4.x - More pika code and playback of media via Chromecast
        <li>0.3.x - Tons of fixes and network refactor along with Docker swarm and RabbitMQ
        <li>0.2.1 - Lots of metadata fixes
        <li>0.2.0 - Full blown Docker instances
        <li>0.1.13 - Many docker fixes, admin user
        <li>0.1.12 - Docker build
        <li>0.1.11 - TV limiter, autobuild of lxc in Proxmox for distribution builds, more build scripts
        <li>0.1.10 - Finish movie limiter
        <li>0.1.9 - Image proxy begin
        <li>0.1.8 - Complete movie limiter refactor
        <li>0.1.7 - More PEP8 compliance, merge build code
        <li>0.1.6 - Rebranding, thousands of changes for PEP8 compliance, movie api limiter code
        <li>0.1.5 - Refactor movie and tv metadata match, TwitchTV stream playback
        <li>0.1.4 - Begin automated test suite (400+ unit tests), dictcursor, cleanup, basic TwitchTV support
        <li>0.1.3 - Ubuntu 16.04, begin proper limiter for API calls to metadata providers, different thread pool
        <li>0.1.1 - and 0.1.2 Lots of code fixes and cleanup
        <li>0.1.0 - Hundreds of fixes, better logging, sync/conversion support, more metadata providers, db upgrade to Postgresql 9.5
        <li>0.0.9 - Youtube, vimeo and HLS streaming, server linking
        <li>0.0.8 - UNC/SMB scanning support, progress indicators, many fixes, synology and chromecast discovery, hdhomerun basic support, API engine
        <li>0.0.7 - TV metadata
        <li>0.0.6 - Movie metadata, movie matching and sports metadata
        <li>0.0.5 - Fetch and process of metadata
        <li>0.0.3 - Tons of fixes
        <li>0.0.2 - Alot of base code
        <li>0.0.1 - New beginings...</i>
        </ul>