## custom private server

CDN Settings

```
# Origin http
aurora.web.yourdoman.com 149.154.175.100
flora.web.yourdoman.com	 149.154.171.5
pluto.web.yourdoman.com	 149.154.175.50
venus.web.yourdoman.com	 149.154.167.51
vesta.web.yourdoman.com	 149.154.167.91
# Origin https
api.yourdoman.com        api.telegram.org
```

CloudFlare Page Rules

```
# *.web.yourdoman.com/*
SSL: Flexible, Cache Level: Bypass
# api.yourdoman.com/*
SSL: Full, Cache Level: Bypass
```
