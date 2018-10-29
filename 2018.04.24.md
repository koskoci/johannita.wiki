Meeting 24.04.2018

Digital Ocean legkisebb droplet -> Linux gep (5$/ho)
* App(NGINX)
* Postgres
* Kepeket

Deployment script
* captain?
* Github webhook -> triggers endpoint on another app on the same server -> that pulls repo (which will include the built FE), migrate db, restarts NGINX

Picture upload
* OPTION A Uploader -> save locally -> return url -> Krisz will include url in content
* OPTION B Uploader -> need list of pics on server (Paperclip can provide?) -> select one or upload new -> etc.