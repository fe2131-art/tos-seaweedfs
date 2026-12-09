# SeaweedFS for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[SeaweedFS](https://github.com/seaweedfs/seaweedfs)
— an open-source distributed file and object storage
system — for TerraMaster NAS devices running TOS 7.0+.

Single container, no external database. Packaged from
the official SeaweedFS container image,
`chrislusf/seaweedfs:4.57`, running its single-node
"mini" mode (master, volume server, filer and S3
gateway in one process). All data lives in the TOS
data folder, and only the S3-compatible endpoint port
is published.

## License

SeaweedFS is licensed under the **Apache License
2.0**; see `upstream-LICENSE.txt`.

## First run

Point any S3 client at the app port on your NAS.
There is no authentication and the connection is
plain HTTP, so anyone reaching the port can read,
write and delete stored objects. Use it only on a
trusted LAN, never expose it to the internet. The
first download is about 297 MB.

## Package contents

The submitted package
(`seaweedfs-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `seaweedfs-fe2131art.lang`
and `seaweedfs-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both packages
deterministically; the resulting sha256 values match
the submitted release assets.

## Links

- Upstream: https://github.com/seaweedfs/seaweedfs
- Official site: https://seaweedfs.com/
