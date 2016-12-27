Cache settings can be defined in .simpleci.yml file in cache section.

Example of cache settings:
```
cache:
    key: php_$PHP_VERSION
    push: false
    directories:
      - $HOME/.composer/cache
```
_Key_ defined a unique cache name - by default cache is shared between all branches and tools versions but you can specify, e.g. separated caches for each php version. ALL env vars can be used in key name.

If _push_ is a true then cache will be stored if there are changes in cached files. For deploy jobs you can set push to false and cache will be only downloaded but not uploaded.

When cache downloaded, it will extracted to _directories_. If build finished successfully then cache changes will detect, if there are changes in cache files then cache will be pack and uploaded to cache store.

## Cache storage

SimpleCI now supports 2 type of cache storage - S3-like storage and Google storage. If you run builds on Google compute then use Google storage - traffic between Google compute and google storage is free. 
You can also use [Minio](https://github.com/minio/minio) as S3-compatible storage.
