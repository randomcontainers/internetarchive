# internetarchive

Container images with [internetarchive](https://github.com/jjjake/internetarchive), a Python package for the Internet Archive ([archive.org](https://archive.org/)), and its command `ia`, which searches, downloads and uploads items and edits their metadata. internetarchive is installed from PyPI into a virtual environment on Ubuntu or Alpine, for `linux/amd64` and `linux/arm64`, and the images are rebuilt when internetarchive publishes a release and when the base image changes.

This is an unofficial build, not affiliated with or endorsed by the internetarchive project or the Internet Archive. Report problems with the image in this repository and problems with `ia` itself in the [internetarchive issue tracker](https://github.com/jjjake/internetarchive/issues).

## Quick start

Download the JPEG files of the item `nasa` into a directory `nasa` in the current directory:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/internetarchive download nasa --glob '*.jpg'
```

Without `--glob`, `ia` downloads every file of the item. Commands that only print something need no mount:

```sh
# The files of an item
docker run --rm ghcr.io/randomcontainers/internetarchive list nasa

# Its metadata as JSON
docker run --rm ghcr.io/randomcontainers/internetarchive metadata nasa

# The identifiers of the items a search finds
docker run --rm ghcr.io/randomcontainers/internetarchive search 'collection:nasa AND mediatype:image' --itemlist
```

`ia --help` lists the commands and `ia <command> --help` their options. The [upstream documentation](https://archive.org/developers/internetarchive/cli.html) has examples for each.

## Keys

Uploading and editing metadata need the S3 keys of an archive.org account, which its [keys page](https://archive.org/account/s3.php) shows. Pass them from variables in your shell, so that they do not end up in the command line:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work:ro" \
  -e IA_ACCESS_KEY_ID -e IA_SECRET_ACCESS_KEY \
  ghcr.io/randomcontainers/internetarchive upload my-item scan.pdf \
  --metadata title:"My scan" --metadata mediatype:texts
```

Set both variables or neither; with one of them `ia` stops with an error. The mediatype of an item cannot be changed after its first upload, and is `data` when you leave it out.

`ia` also reads the keys from a configuration file. If you have run `ia configure` outside the container, the file is in `~/.config/internetarchive`. Mount that directory read-only and name the file in `IA_CONFIG_FILE`:

```sh
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$HOME/.config/internetarchive:/config:ro" -e IA_CONFIG_FILE=/config/ia.ini \
  ghcr.io/randomcontainers/internetarchive metadata my-item --modify title:"My first scan"
```

To write the file yourself, put this in `ia.ini` and make it readable only for you (`chmod 600`):

```ini
[s3]
access = <access key>
secret = <secret key>
```

`ia configure` creates the file from your email address and password and adds the login cookies, which downloads of access-restricted files need. In a container it needs a terminal (`-it`) and the directory mounted without `:ro`. When both variables are set, they are used instead of the keys in the file. `ia` ignores a file it cannot read, without a message, so run the container as the user who owns it.

## Downloads

- To continue an interrupted download, run the same command again. `ia` skips the files whose size and date match, fetches the missing end of an incomplete file and compares the MD5 sum of the result with the one on archive.org. If they differ, it deletes the file, and the next run fetches all of it.
- A file that arrives in one piece is not compared. Run the command a second time with `--checksum` to compare every file and fetch the ones that differ again.
- Downloaded files get the date they have on archive.org. `--no-change-timestamp` keeps the time of the download.
- When a file still fails after five retries (`--retries`), `ia` deletes what it has of that file, goes on with the others and exits with 1. It exits with 0 when the item does not exist, when nothing matches, and when it cannot read the item's metadata, for example because archive.org is down (it then prints `failed to retrieve item metadata`); `ia metadata --exists <identifier>` exits with 1 for a missing item.
- `--dry-run` prints the URLs without downloading. `--itemlist <file>` reads identifiers from a file, one per line.
- Progress goes to standard error, `--quiet` turns it off. With `--stdout` the file goes to standard output and needs no mount.

## What is in the image

- `ia`, in `/usr/local/bin`, linked from a virtual environment in `/usr/local/lib/internetarchive` that uses the distro's `python3`.
- The Python packages it needs, installed from `requirements.lock`: Requests, urllib3, certifi, charset-normalizer, idna, tqdm, jsonpatch and jsonpointer.
- pip and the commands of these packages, which stay in the virtual environment.

`ia` checks the certificate of archive.org against certifi's list of certificate authorities, not the distro's.

## Default or slim

internetarchive's default image adds no other tools, so `latest` and `slim` are the same image, with the contents listed above. Use `latest` to run it and the `slim` tags as a base for your own image.

## Tags

`<version>` is an internetarchive release such as `5.13.0`. `<minor>` and `<major>` are its shorter forms, `5.13` and `5`, and follow the newest release in that series. Each row lists the default tag and its `slim` twin, which point to the same image.

| Tags | Base |
|---|---|
| `latest`, `slim` | Ubuntu |
| `<version>`, `<version>-slim` | Ubuntu |
| `<minor>`, `<minor>-slim`, `<major>`, `<major>-slim` | Ubuntu |
| `ubuntu`, `slim-ubuntu` | Ubuntu |
| `<version>-ubuntu`, `<version>-slim-ubuntu` | Ubuntu |
| `<minor>-ubuntu`, `<minor>-slim-ubuntu`, `<major>-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04`, `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `slim-alpine` | Alpine |
| `<version>-alpine`, `<version>-slim-alpine` | Alpine |
| `<minor>-alpine`, `<minor>-slim-alpine`, `<major>-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24`, `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current internetarchive version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are built natively on GitHub-hosted runners, without emulation. The same `requirements.lock` is installed on all four combinations of distro and architecture. charset-normalizer comes as a glibc (`manylinux`) wheel on Ubuntu and a musl (`musllinux`) wheel on Alpine; the other packages are pure Python.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. `ia download` creates a directory named after the item, so run it as your own user:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

Uploads only read your files, so their mount can be read-only (`-v "$PWD:/work:ro"`), except with `--delete`, which removes each file after its upload.

## Extending the slim image

Use a `slim` tag as the base for your own image. `slim`, `slim-ubuntu` and `slim-alpine` follow new internetarchive releases and are rebuilt when its locked Python dependencies or the distro change. The distro packages internetarchive needs are listed in `/usr/local/share/randomcontainers/internetarchive/runtime-deps`. Switch to root to install more, then back:

```dockerfile
FROM ghcr.io/randomcontainers/internetarchive:slim-ubuntu@sha256:...
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends jq \
 && rm -rf /var/lib/apt/lists/*
USER 1000:1000
```

On Alpine, use `apk add --no-cache jq`. The entrypoint is `["tini", "--", "ia"]`; set your own `ENTRYPOINT` if your image runs a script. To pick up new internetarchive releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

The `python3` on `PATH` is the distro's interpreter and cannot import internetarchive. For scripts that use its Python API, call `/usr/local/lib/internetarchive/bin/python3`.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/internetarchive:latest \
  --repo randomcontainers/internetarchive --signer-repo randomcontainers/ci
```

Each image also has a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures:

```sh
cosign verify ghcr.io/randomcontainers/internetarchive:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/internetarchive
```

Each platform image also carries an SPDX SBOM that lists the distro and Python packages in it with their versions:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/internetarchive:latest --format '{{ json .SBOM }}'
```

internetarchive and its Python dependencies are installed from [`requirements.lock`](requirements.lock), which pins every package to a version and its SHA-256 hashes, and pip refuses anything else. The URL and hash of each installed wheel are in `/usr/local/share/randomcontainers/internetarchive/source`, and the installed versions in `buildinfo` next to it.

## Updates

The project checks [internetarchive on PyPI](https://pypi.org/project/internetarchive/) several times a day. A release is picked up once it is 24 hours old and PyPI holds a provenance attestation showing it was published from the [jjjake/internetarchive](https://github.com/jjjake/internetarchive) repository. The new version and a regenerated `requirements.lock` are then committed together and the images are rebuilt. Only the newest release is built; tags of older versions stay as they were last built. Dependency versions in the lock must have been on PyPI for at least a day. The lock is also regenerated weekly at the same internetarchive version, so new releases of certifi, urllib3 and the other dependencies reach the current tags between internetarchive releases.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes and at least every 7 days, so distro security fixes reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim --build-arg VERSION=<version> -t internetarchive:local .
```

Use `Dockerfile.alpine` for the Alpine image. `<version>` must be the version pinned in `requirements.lock`; the build stops otherwise.

The command that produced `requirements.lock` is on its second line; it resolves for Python 3.14, the version on both bases. To regenerate the lock at the version in `package.yml`, run `rc lock requirements.lock` in this directory. `rc` is the command-line tool of [randomcontainers/ci](https://github.com/randomcontainers/ci), and it needs uv on `PATH`.

## Licenses

internetarchive is licensed under the [GNU Affero General Public License, version 3](https://github.com/jjjake/internetarchive/blob/master/LICENSE) (AGPL-3.0-only). It is pure Python, so the installed files are its source, and the wheel it was installed from is named in `/usr/local/share/randomcontainers/internetarchive/source`.

The image adds its Python dependencies: Requests (Apache-2.0), certifi (MPL-2.0), tqdm (MPL-2.0 and MIT), charset-normalizer (MIT), urllib3 (MIT, with one file from Python under PSF-2.0), and idna, jsonpatch and jsonpointer (BSD-3-Clause). It also has pip (MIT), which includes packages under the Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, MIT, MPL-2.0 and PSF-2.0 licenses. The complete SPDX expression is in the image's `org.opencontainers.image.licenses` label, and each package's license files are in `/usr/local/share/randomcontainers/internetarchive/licenses/`.

The files in this repository are available under the MIT license, see [LICENSE](LICENSE).

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
