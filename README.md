# Actcast Raspberry Pi アプリベースイメージ

Actcast アプリケーションとして作成されるDockerイメージを作成する上で, ベースとなるイメージを提供します。

## 種類

`idein/actcast-rpi-app-base`
: RaspberryPi用アプリ作成のための最低限の設定をしたイメージ

## Build

dockerをインストールしてmultiarch対応させた上で，

```console
$ make
```

すると，`idein/actcast-rpi-app-base-bullseye` イメージが作成される．
bookworm と trixie は `make FIRMWARE_TYPE=bookworm`，`make FIRMWARE_TYPE=trixie` で作成する．
GUI 用のイメージは `make FIRMWARE_TYPE=gui-bookworm`，`make FIRMWARE_TYPE=gui-trixie` で作成する．

```console
$ docker images
REPOSITORY                          TAG        IMAGE ID       CREATED          SIZE
idein/actcast-rpi-app-base-bullseye latest     4413af65372d   57 minutes ago   87.5MB
```


## Upgrade

Raspberry Pi OS のアップグレードに応じて新たなバージョンのベースイメージを作成する場合，
`builder` の `RASPBIAN_VERSION` と `Makefile` のターゲットなどを更新する．
`Dockerfile.builder` はdebootstrapやQEMUを提供するビルド環境であり，
生成するrootfsと同じDebianバージョンである必要はない．
ビルド環境にはbookwormを使用し，bullseyeのrootfsは引き続き `RASPBIAN_VERSION=bullseye` で生成する．

## Release

バージョンコードネームのタグを打ってpushするとCircleCI上でイメージがビルドされ，
`idein/actcast-rpi-app-base:[codename]` がhubにアップロードされる．

```console
$ git tag [codename]
$ git push origin [codename]
(wait...)
$ docker pull idein/actcast-rpi-app-base:[codename]
```

## Patch Release

同バージョンコードネームでもベースイメージにパッチを当てて(≒何らかの変更をして)リリースする必要が生じた場合，
tag名を [codename]-1, [codename]-2, … としてリリースする．


## actdkが作成するアプリベースイメージの変更

[`RPI_BASE_IMAGE_NAME`](https://github.com/Idein/actdk-package/blob/bc2b38c9ee6e46a95e86637cfb05894878bd7666/actdk/src/target_type.rs#L5)を差し替える．
