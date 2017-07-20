******* Redis Tutorial *********
Author: Carlos Guisao
********************************

1. Set up the web config file.

  a. Add the following two lines of code in the '<appSettings>' xml tag

`    <add key="IsClusterEnabled" value="True" />`
    `<add key="aspnet:UseHostHeaderForRequestUrl" value="True" />`

  b. Replace the <sessionState> <Providers> <add name> to the following:

`<add name="PXSessionStateStore" type="PX.Data.PXSessionStateStore, PX.Data" ignoreUrl="/Frames/Menu.aspx,/Frames/GetFile.ashx" internalProviderType="Harbour.RedisSessionStateStore.RedisSessionStateStoreProvider" internalProviderConfig="host=127.0.0.1:6379; clientType=pooled;" internalProviderName="Local" serializeItems="true" /> `

2. Download Redis and save them in the C drive from https://redis.io/download

3. Run the following query:

`set ANSI_NULLS ON`
`set QUOTED_IDENTIFIER OFF`
`GO
ALTER PROCEDURE [dbo].[TempGetAppID]
@appName tAppName,
@appId int OUTPUT
AS
SET @appName = LOWER('Global Session State Application')
SET @appId = 1
SELECT @appId = AppId
FROM [ASPNET Session State].dbo.ASPStateTempApplications
WHERE AppId = 1
IF @appId IS NULL BEGIN
        INSERT [ASPNET Session State].dbo.ASPStateTempApplications
VALUES
(@appId, @appName)
END
RETURN 0`

4. Open the Redis config file and replace it with the following:

`################################ GENERAL  #####################################`
`port 6379`
`tcp-backlog 511`
`bind 127.0.0.1`
`timeout 0`
`tcp-keepalive 60`
`loglevel verbose`
`logfile "logs/redis_log.txt"`
`syslog-enabled no`
`databases 16`
`################################ SNAPSHOTTING  ################################`
`save 900 1`
`save 300 10`
`save 60 10000`
`stop-writes-on-bgsave-error no`
`rdbcompression yes`
`rdbchecksum yes`
`dbfilename redis_db.rdb`
`dir ./`
`################################# REPLICATION #################################`
`slave-serve-stale-data yes`
`slave-read-only yes`
`repl-diskless-sync no`
`repl-diskless-sync-delay 5`
`# repl-ping-slave-period 10`
`# repl-timeout 60`
`repl-disable-tcp-nodelay no`
`# repl-backlog-size 1mb`
`# repl-backlog-ttl 3600`
`slave-priority 100`
`# min-slaves-max-lag is set to 10.`
`################################## SECURITY ###################################`
`# requirepass foobared`
`################################### LIMITS ####################################`
`maxclients 10000`
`maxheap 150mb`
`# persistence-available [(yes)|no]`
`maxmemory 100mb`
`maxmemory-policy volatile-ttl`
`maxmemory-samples 3`
`############################## APPEND ONLY MODE ###############################`
`appendonly no`
`appendfilename "appendonly.aof"`
`appendfsync everysec`
`no-appendfsync-on-rewrite no`
`auto-aof-rewrite-percentage 100`
`auto-aof-rewrite-min-size 64mb`
`aof-load-truncated yes`
`################################ LUA SCRIPTING  ###############################`
`lua-time-limit 5000`
`################################## SLOW LOG ###################################`
`slowlog-log-slower-than 10000`
`slowlog-max-len 128`
`################################ LATENCY MONITOR ##############################`
`latency-monitor-threshold 0`
`############################# Event notification ##############################`
`notify-keyspace-events ""`
`############################### ADVANCED CONFIG ###############################`
`hash-max-ziplist-entries 512`
`hash-max-ziplist-value 64`
`list-max-ziplist-entries 512`
`list-max-ziplist-value 64`
`set-max-intset-entries 512`
`zset-max-ziplist-entries 128`
`zset-max-ziplist-value 64`
`hll-sparse-max-bytes 3000`
`activerehashing yes`
`client-output-buffer-limit normal 0 0 0`
`client-output-buffer-limit slave 256mb 64mb 60`
`client-output-buffer-limit pubsub 32mb 8mb 60`
`hz 10`
`aof-rewrite-incremental-fsync yes`

5. Go to the Redis folder in the command line and run this line of code:

`redis-server.exe`

6. When you run it, you should see the following:

[12600] 20 Jul 14:13:35.347 # Warning: no config file specified, using the default config. In order to specify a config file use redis-server.exe /path/to/redis.conf
                _._
           _.-``__ ''-._
      _.-``    `.  `_.  ''-._           Redis 2.8.2101 (00000000/0) 64 bit
  .-`` .-```.  ```\/    _.,_ ''-._
 (    '      ,       .-`  | `,    )     Running in stand alone mode
 |`-._`-...-` __...-.``-._|'` _.-'|     Port: 6379
 |    `-._   `._    /     _.-'    |     PID: 12600
  `-._    `-._  `-./  _.-'    _.-'
 |`-._`-._    `-.__.-'    _.-'_.-'|
 |    `-._`-._        _.-'_.-'    |           http://redis.io
  `-._    `-._`-.__.-'_.-'    _.-'
 |`-._`-._    `-.__.-'    _.-'_.-'|
 |    `-._`-._        _.-'_.-'    |
  `-._    `-._`-.__.-'_.-'    _.-'
      `-._    `-.__.-'    _.-'
          `-._        _.-'
              `-.__.-'

[12600] 20 Jul 14:13:35.351 # Server started, Redis version 2.8.2101
[12600] 20 Jul 14:13:35.352 * DB loaded from disk: 0.000 seconds
[12600] 20 Jul 14:13:35.352 * The server is now ready to accept connections on port 6379