# OB56 JWT API (fixed)

## Deploy (Vercel)
1. Zip extract karo, folder GitHub par daalo ya `vercel --prod` chalao.
2. Optional env vars: API_KEY (set karoge to ?key=... zaroori), RELEASE_VERSION (default OB56), LOGIN_HOST, HTTP_TIMEOUT.
3. Use: /token?uid=UID&password=PASSWORD   (Register chahiye to &register=1)

## Local
pip install -r requirements.txt
python api/index.py     # port 1080
