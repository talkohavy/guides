# Getting Started

<font size="5">Redis is NOT a database!</font>

## 1. Installing & running a Redis server

Run the following command:

```bash
docker run -d --name redis -p 6379:6379 redis
```

---

## 2. Connect to redis server

We now want to check that the installation worked.

We can check in 1 of 2 ways:

1. `exec` into the container, where you have `redis-cli` already installed.
2. install `redis-cli` locally on your machine and connect to the redis server from outside the container.

### - A. Test connectivity from inside the container

Run the following command:

```bash
docker exec -it redis redis-cli
```

You should see the following terminal being opened:

```
127.0.0.1:6379>
```

### - B. Test connectivity from localhost

There is no installation for `redis-cli` only.  
To this day, all we can do is:

```bash
brew install redis
```

which bundles together both `redis-server` (used to run the redis server itself), and `redis-cli`. You just don't run the redis server using the `redis-server` tool, and only use `redis-cli` to connect to our dockerized redis server.

Immediately after installing `redis`, I saw that it ran the server automatically. But we want the docker one, so we'll need to stop the `redis-server`:

```bash
brew services stop redis
```

Now that the redis server on our localhost stopped, and the redis server on our docker runs, let's connect to it:

```bash
redis-cli
```

The above command is flagless, which assumes you're running a redis server on localhost, on the default port of **6379**, with no authentication.

if you need a more detailed way, then:

```bash
redis-cli -h 127.0.0.1 -p 6379 -a pass123
```

The following also works:

```bash
redis-cli -u redis://username:password@host:port
redis-cli -u redis://host:port
```

Upon successful login you should see the following terminal being opened:

```
127.0.0.1:6379>
```
