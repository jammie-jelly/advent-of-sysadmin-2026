Problem:

Description: Two Docker containers are running: a small web app (app) on port :80 and a Redis cache (redis). The app is supposed to use Redis, but the page shows it cannot connect.

curl -s http://127.0.0.1/ returns:
Error: cannot connect to Redis

Redis itself is running. The app configures its Redis connection with the REDIS_HOST environment variable (see /home/admin/algodones).

Root (sudo) Access: True

Test: curl -s http://127.0.0.1/ returns OK. From inside the app container, Redis is reachable by the hostname redis.


Solution:

- Put both containers in the same docker network for the inter-container dns resolution the app relies on to work.

```
docker network create app-network

docker network connect app-network redis

docker stop app
docker rm app

docker run -d \
  --name app \
  --restart unless-stopped \
  --network app-network \
  -p 80:80 \
  -e REDIS_HOST=redis \
  algodones-app:1.0
```

Time:
- Given 15m, Solved in 10m!
- Clue button not used.
