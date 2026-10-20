# How to Create a Custom Image

A custom image is built on top of an official MOD **Open Image**. The `create-image` script:

- rebuilds the HMI (controller) firmware from source
- builds `mod-host` and the `mod-ui` native library (`libmod_utils.so`) inside a Docker build environment
- replaces `mod-ui`, `mod-host` and (on the Dwarf) the HMI firmware in the official image
- writes the new version information and checksums, then repacks everything as a new `.tar` image

Supported platforms:

| Platform       | Device    | HMI firmware sources                          | Example base image          |
|----------------|-----------|-----------------------------------------------|-----------------------------|
| `moddwarf-new` | MOD Dwarf | `mod-dwarf-controller` (git submodule)        | `moddwarf-v1.13.5.3315.tar` |
| `modduox-new`  | MOD Duo X | `mod-duox-controller` (cloned manually)       | `modduox-v1.13.5.3316.tar`  |
| `modduo-new`   | MOD Duo   | `mod-duo-controller` (cloned manually)        | `modduo-v1.13.5.3317.tar`   |

---

## 1. Prerequisites

You need a Linux host with:

- `git`, with an SSH key registered on GitHub (the submodules use `git@github.com:` URLs)
- `docker`
- `sudo` (the system image is extracted and repacked as root to keep file ownership and permissions)
- `tar`, `xz`, `sha1sum`, `uuidgen`
- the ARM bare-metal toolchain to build the HMI firmware, which is built **on the host**, not inside Docker:

```bash
sudo apt install gcc-arm-none-eabi libnewlib-arm-none-eabi
```

Note:
the controller firmware is compatible with **newlib**, not with **picolibc**, of the ARM GCC compiler.

See the respective repositories for more details:

- [mod-dwarf-controller](https://github.com/sejerpz/mod-dwarf-controller)
- [mod-plugin-builder](https://github.com/sejerpz/mod-plugin-builder)

---

## 2. Create the Docker build environment

`mod-host` and `libmod_utils.so` are cross compiled inside a Docker container created from the
`mod-plugin-builder` Docker image. The script expects one image per platform, named
`<platform>:latest` (for example `moddwarf-new:latest`).

Build it from a `mod-plugin-builder` checkout:

```bash
git clone https://github.com/sejerpz/mod-plugin-builder.git
```

```bash
cd mod-plugin-builder
```

```bash
docker build --build-arg platform=moddwarf-new --build-arg target=full -t moddwarf-new docker/
```

Replace `moddwarf-new` with `modduox-new` or `modduo-new` for the other devices.
Building the image takes a long time (it builds the whole toolchain and the libraries), but you only need to do it once.

The image must provide `hylia`, `fftw3` and `fftw3f`. The `full` target includes all of them; the lighter `dev`
target does not include `fftw3`, so the build would stop with `fftw3.......: not found`.
`cc-master` (`cc_client`) is not needed in the image: it is built automatically the first time you build a custom image.

---

## 3. Setup `alabs-mod-custom-images`

Clone the repository:

```bash
git clone git@github.com:sejerpz/alabs-mod-custom-images.git
```

```bash
cd alabs-mod-custom-images
```

Update all submodules and dependencies:

```bash
./create-image moddwarf-new update
```

The `update` command:

- updates the `mod-ui`, `mod-host` and `mod-dwarf-controller` submodules to the latest commit of their `starless` branch
  (`git submodule update --init --remote --recursive`) and stages the new submodule revisions with `git add`
- clones [cc-master](https://github.com/mod-audio/cc-master) in `deps/cc-master`, if it is not already there

### MOD Duo and MOD Duo X

The Duo and Duo X controller sources are not submodules. Clone them in the repository root:

```bash
git clone --recursive https://github.com/mod-audio/mod-duox-controller.git
```

```bash
git clone --recursive https://github.com/mod-audio/mod-duo-controller.git
```

### API keys (optional)

If a `keys/` directory exists in the repository root, its content is copied into `/usr/share/mod/keys/` of the image.
It is used, for example, for the `t3k_api_key.pub` file of the
[TONE3000 integration](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Tone3000-integration).
The directory is listed in `.gitignore` and is never committed.

---

## 4. Download the base image

Download the official Open Image for your device from the MOD website.
Your custom image will be built on top of it.

Available images:

- [MOD Open Images](https://wiki.mod.audio/wiki/Open_Images)

Example:

```bash
wget https://download.mod.audio/releases/open/moddwarf-v1.13.5.3315.tar
```

Keep the original file name: the base version (for example `v1.13.5.3315`) is read from the file name
(`<device>-<version>.tar`) and is used to compose the version of the new image.

---

## 5. Build the custom image

Run the script from the repository root (the current directory is used as the source directory):

```bash
./create-image <platform> build <base-image> <custom-build-name>
```

Example:

```bash
./create-image moddwarf-new build moddwarf-v1.13.5.3315.tar alabs13
```

Where:

- **moddwarf-new** is the target platform (`moddwarf-new`, `modduox-new` or `modduo-new`)
- **moddwarf-v1.13.5.3315.tar** is the official base image downloaded from the MOD website
- **alabs13** is the name of your custom build

The script prints a summary of the configuration and waits for **ENTER** before starting.
During the build it asks for your `sudo` password.

The build steps are:

1. clean and rebuild the HMI firmware (`make clean && make <device>` in the controller directory)
2. start a temporary Docker container (`<platform>:latest`) with the repository mounted in `/root/source`, then:
   - build and install `cc-master` in the staging directory, if `cc_client` is not found
   - check that `cc_client`, `hylia` and `fftw3` are available
   - build `mod-ui/utils` (`libmod_utils.so`) and `mod-host`
3. extract the base image and its `system.tar.xz`
4. replace in the system image:
   - `mod-ui`: the `mod` and `modtools` Python packages and the web interface (`/usr/share/mod/html`)
   - `mod-host`: `mod-host`, `mod-host.so`, `fake-input.so` and `mod-monitor.so`
   - the API keys from `keys/`, if present
   - on the Dwarf, the HMI firmware (`mod-dwarf-controller.bin`) and its debug symbols (`mod-dwarf-controller.dbg`)
5. write the version information: `/etc/mod-release/release`, `/etc/mod-release/system`,
   `/etc/mod-release/controller` (Dwarf only) and the `VERSIONS` file of the image
6. repack `system.tar.xz`, regenerate `SHA1SUMS` and pack the new image

The result is created in the repository root:

```
moddwarf-v1.13.5.3315-alabs13.tar
moddwarf-v1.13.5.3315-alabs13.tar.sha1
```

and the device reports the release `v1.13.5.3315-alabs13`.

Note:
on the **MOD Duo** and **MOD Duo X** the HMI firmware is compiled, but the image keeps the original firmware
of the base image. Only on the **MOD Dwarf** is the custom HMI firmware installed.

### Custom build name

I usually use the format `alabs<version>`, for example:

- `alabs1`
- `alabs13`
- `alabs14`

with an optional quality letter: `a` for alpha (`alabs2a`), `b` for beta (`alabs3b`), none for a stable release.
See the [Versioning](https://github.com/sejerpz/alabs-mod-custom-images#versioning) section of the README.

---

## 6. Release and tagging

The `release` command runs `update` and then `build`, so the image is built from the latest sources:

```bash
./create-image moddwarf-new release moddwarf-v1.13.5.3315.tar alabs13
```

The `tag` command creates an annotated tag (`aLabs release <version>`) on `mod-dwarf-controller`, `mod-ui`, `mod-host`
and on this repository. It does not need a platform:

```bash
./create-image tag alabs13
```

Tags are only created locally. The Duo and Duo X controllers are not tagged.

A typical release flow:

1. build the image with `release`
2. commit the updated submodule revisions (`update` stages them, but does not commit them)
3. tag the repositories with `tag`
4. push the tags, for example `git push origin alabs13` and `git -C mod-ui push origin alabs13` (the same for `mod-host` and `mod-dwarf-controller`)
5. publish the `.tar` and `.tar.sha1` files in the [releases](https://github.com/sejerpz/alabs-mod-custom-images/releases)

---

## 7. Install the image

Install the new image with the standard MOD update procedure, as described in the
[README](https://github.com/sejerpz/alabs-mod-custom-images#how-to-install-the-mod-dwarf-alabs-image)
and in the [official MOD Releases guide](https://wiki.mod.audio/wiki/Releases).
