# How to Create a Custom Image

A custom image is built on top of an official MOD **Open Image**. The `create-image` script:

- rebuilds the HMI (controller) firmware from source
- builds `mod-host` and the `mod-ui` native library (`libmod_utils.so`) inside a Docker build environment
- replaces `mod-ui`, `mod-host`, `mod-system-control` and (on the Dwarf and the Duo X) the HMI firmware in the official image
- adds the aLabs components: the [diagnostics report](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Diagnostics)
  (Dwarf only) and the [WiFi access point](https://github.com/sejerpz/alabs-mod-custom-images/wiki/WiFi), when released for the platform
- writes the new version information and checksums, then repacks everything as a new `.tar` image

No root password is needed: the system files of the image are handled with `fakeroot`.

Supported platforms:

| Platform       | Device    | HMI firmware sources                          | Example base image          |
|----------------|-----------|-----------------------------------------------|-----------------------------|
| `moddwarf-new` | MOD Dwarf | `mod-dwarf-controller` (git submodule)        | `moddwarf-v1.14.0.3370.tar` |
| `modduox-new`  | MOD Duo X | `mod-duox-controller` (git submodule)         | `modduox-v1.14.0.3370.tar`  |
| `modduo-new`   | MOD Duo   | `mod-duo-controller` (git submodule)        | `modduo-v1.14.0.3370.tar`   |

---

## 1. Prerequisites

You need a Linux host. On Debian or Ubuntu install:

```bash
sudo apt install docker.io gcc-arm-none-eabi libnewlib-arm-none-eabi make python3 python3-setuptools fakeroot kmod git curl uuid-runtime
```

| Package | Used for |
|---|---|
| `docker.io` | building mod-ui, mod-host and their libraries for the device, in the build container |
| `gcc-arm-none-eabi`, `libnewlib-arm-none-eabi` | the HMI firmware, built **on the host**, not inside Docker: compiler and C library of the microcontroller (newlib-nano) |
| `make` | the HMI firmware |
| `python3`, `python3-setuptools` | installing mod-ui in the image with its `setup.py` |
| `fakeroot` | changing the system files of the image and packing them owned by root, without being root |
| `kmod` | `depmod`, for the kernel module of the WiFi adapter |
| `git`, `curl` | submodules and dependencies, the alabs-mod-wifi release |
| `uuid-runtime` | `uuidgen`, the name of the build container |

`tar`, `xz` and the usual coreutils (`sha1sum`, `sha256sum`, `mktemp`...) are needed too: they are part of every installation.

Docker has to work without `sudo`: add your user to the `docker` group, then log in again.

```bash
sudo usermod -aG docker $USER
```

The submodules use `git@github.com:` URLs: you need an SSH key registered on GitHub.

Note:
the controller firmware is compatible with **newlib**, not with **picolibc**, of the ARM GCC compiler.
The bare-metal compiler has no C library of its own: the firmware links newlib-nano (`nano.specs`), the
empty system calls of `nosys.specs` and, in the debug build, the semihosting of `rdimon.specs`, all from
`libnewlib-arm-none-eabi`. Debian installs it as a recommended package of `gcc-arm-none-eabi`, but not
with `--no-install-recommends`.

See the respective repositories for more details:

- [mod-dwarf-controller](https://github.com/sejerpz/mod-dwarf-controller)
- [mod-plugin-builder](https://github.com/sejerpz/mod-plugin-builder)

---

## 2. Create the Docker build environment

`mod-host` and `libmod_utils.so` are cross compiled inside a Docker container created from the
`mod-plugin-builder` Docker image. The script expects one image per platform, named
`<platform>:latest` (for example `moddwarf-new:latest`).

The official MOD Audio documentation of the Docker images of mod-plugin-builder, with the commands for every
device and the expected result, is
[How build Plugins using Docker](https://wiki.mod.audio/wiki/How_build_Plugins_using_Docker) on the MOD wiki.
The steps below are what `create-image` needs from it.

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

To use another Docker image for a single build, for example one with more libraries, set `ALABS_DOCKER_IMAGE`:

```bash
ALABS_DOCKER_IMAGE=moddwarf-new-dev-complete:latest ./create-image moddwarf-new build images/templates/moddwarf-v1.14.0.3370.tar stls13
```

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

- updates the `mod-ui`, `mod-host`, `mod-system-control`, `mod-dwarf-controller`, `mod-duox-controller`,
  `mod-duo-controller` and `alabs-mod-diagnostics-logs` submodules to the latest commit of the branch set in
  `.gitmodules` (`devel`; `main` for `alabs-mod-diagnostics-logs`)
  (`git submodule update --init --remote --recursive`) and stages the new submodule revisions with `git add`
- clones [cc-master](https://github.com/mod-audio/cc-master) in `deps/cc-master`, if it is not already there

### MOD Duo X and MOD Duo

The Duo X controller is the `mod-duox-controller` submodule, branch `devel` of
[sejerpz/mod-duox-controller](https://github.com/sejerpz/mod-duox-controller): the HMI widgets on both displays.

The Duo controller is the `mod-duo-controller` submodule, branch `devel` of
[sejerpz/mod-duo-controller](https://github.com/sejerpz/mod-duo-controller).

### API keys (optional)

If a `keys/` directory exists in the repository root, its content is copied into `/usr/share/mod/keys/` of the image.
It is used, for example, for the `t3k_api_key.pub` file of the
[TONE3000 integration](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Tone3000-integration).
The directory is listed in `.gitignore` and is never committed.

### Settings in `config.sh`

- `ALABS_MOD_WIFI_VERSION` and `ALABS_MOD_WIFI_SHA256`: the release of
  [alabs-mod-wifi](https://github.com/sejerpz/alabs-mod-wifi) put in the image. The archive is downloaded once in `deps/`
  and used only if its sha256 matches; a platform with an empty sha256 gets an image without WiFi access point.
- `ALABS_FEEDBACK_URL`: the forum topic opened by the "Send feedback or report a problem" button of the web interface.
  It is written in the image as the `MOD_FEEDBACK_URL` environment variable of mod-ui, with a systemd drop-in
  (`/etc/systemd/system/mod-ui.service.d/feedback.conf`). Empty: mod-ui keeps its default, the Beta Testing category
  of the MOD forum.

---

## 4. Download the base image

Download the official Open Image for your device from the MOD website, in `images/templates` of the repository.
Your custom image will be built on top of it.

Available images:

- [MOD Open Images](https://wiki.mod.audio/wiki/Open_Images)

Example:

```bash
mkdir -p images/templates
wget -P images/templates https://download.mod.audio/releases/open/moddwarf-v1.14.0.3370.tar
```

Keep the original file name: the base version (for example `v1.14.0.3370`) is read from the file name
(`<device>-<version>.tar`) and is used to compose the version of the new image.

---

## 5. Build the custom image

Run the script from the repository root (the current directory is used as the source directory):

```bash
./create-image <platform> build <base-image> <custom-build-name>
```

Example:

```bash
./create-image moddwarf-new build images/templates/moddwarf-v1.14.0.3370.tar stls13
```

Where:

- **moddwarf-new** is the target platform (`moddwarf-new`, `modduox-new` or `modduo-new`)
- **images/templates/moddwarf-v1.14.0.3370.tar** is the official base image downloaded from the MOD website
- **stls13** is the name of your custom build

The script prints a summary of the configuration and waits for **ENTER** before starting.
It does not ask for a password.

The build steps are:

1. clean and rebuild the HMI firmware (`make clean && make <device>` in the controller directory)
2. start a temporary Docker container (`<platform>:latest`) with the repository mounted in `/root/source`, then:
   - build and install `cc-master` in the staging directory, if `cc_client` is not found
   - check that `cc_client`, `hylia` and `fftw3` are available
   - build `mod-ui/utils` (`libmod_utils.so`) and `mod-host`

   if this step fails the script stops, no image is made
3. extract the base image and its `system.tar.xz`, under `fakeroot`
4. replace in the system image:
   - `mod-ui`, installed by its `setup.py` as MOD does (see below): the `mod` and `modtools` Python packages and the
     web interface (`/usr/share/mod/html`)
   - `mod-host`: `mod-host`, `mod-host.so`, `fake-input.so` and `mod-monitor.so`
   - the alabs-mod-wifi release, if any for the platform, and `depmod` for its kernel module
   - on the Dwarf, the diagnostics report: `/usr/bin/diagnostics-logs` and its providers
   - the systemd drop-in with the feedback link, if `ALABS_FEEDBACK_URL` is set
   - the API keys from `keys/`, if present
   - the hardware descriptor drop-ins of the platform (`hardware-descriptor.d/<platform>/*.json`), in
     `/etc/mod-hardware-descriptor.d/`: mod-ui merges them over the descriptor of the image (the HMI widget areas)
   - on the Dwarf and the Duo X, the HMI firmware (`mod-dwarf-controller.bin`, `mod-duox-controller.bin`) and its
     debug symbols (`.dbg`), in the image and in `/usr/share/mod/controller/`
5. write the version information: `/etc/mod-release/release`, `/etc/mod-release/system`,
   `/etc/mod-release/controller` (Dwarf and Duo X) and the `VERSIONS` file of the image
6. repack `system.tar.xz`, regenerate `SHA1SUMS` and pack the new image in `images/<device>`

### How the system files are handled

The system files are extracted, changed and repacked as your user, through `fakeroot`: it keeps in a state file the
owners, modes and device nodes they would have as root, and the repacked `system.tar.xz` gets them. Every file of the
new image is owned by root, as in the official one, without `sudo`.

### How mod-ui is installed

mod-ui is installed with its `setup.py`, the way the official images do: a file that `setup.py` does not list is not in
the image either, so a missing entry shows up in the custom image before it reaches MOD. The script:

- runs `setup.py build_py`, not `build`: the `build` of `setup.py` runs `make -C utils` with the host compiler, while
  `libmod_utils.so` is already built for the device in the Docker container
- runs `setup.py install` in a temporary folder, without `.pyc` files (the host Python is not the 3.4 of the device),
  with every directory explicit (the Python of Debian turns `--prefix=/usr` into `/usr/local`)
- leaves out `/usr/bin/mod-ui` and the egg-info, which the image already has for its Python 3.4, and
  `default.pedalboard`, which the image has for its platform
- copies the result in the system image, owned by root

When you add a file to the web interface, add it to the `data_files` of `setup.py` too.

The result is created in `images/<device>` of the repository (`images/moddwarf`, `images/modduox` or
`images/modduo`), a directory ignored by git:

```
images/moddwarf/moddwarf-v1.14.0.3370-stls13.tar
images/moddwarf/moddwarf-v1.14.0.3370-stls13.tar.sha1
```

and the device reports the release `v1.14.0.3370-stls13`.

Note:
the **MOD Duo X** comes with two boards, and the update flashes the firmware of its own (`hmi-update-auto`, by
`RESTORE_HMI_BINARY` of `/etc/mod-hardware-descriptor.env`): the RK3399 board `mod-duox-controller.bin`, the i.MX8MQ
board `mod-duox-le-controller.bin`. The image replaces only the first: the i.MX8MQ board has no system line between
the controller and mod-system-control, the line the HMI widgets go through, and keeps the firmware of the base image.
On the **MOD Duo** the HMI firmware is compiled, but the image keeps the original firmware of the base image.

### Custom build name

I usually use the format `stls<version>`, for example:

- `stls1`
- `stls13`
- `stls14`

See the [Versioning](https://github.com/sejerpz/alabs-mod-custom-images#versioning) section of the README.

---

## 6. Release and tagging

The `release` command runs `update` and then `build`, so the image is built from the latest sources:

```bash
./create-image moddwarf-new release images/templates/moddwarf-v1.14.0.3370.tar stls13
```

The `tag` command creates an annotated tag (`aLabs release <version>`) on `mod-dwarf-controller`, `mod-ui`, `mod-host`,
`alabs-mod-diagnostics-logs` and on this repository. It does not need a platform:

```bash
./create-image tag stls13
```

Tags are only created locally. The Duo and Duo X controllers are not tagged.

A typical release flow:

1. build the image with `release`
2. commit the updated submodule revisions (`update` stages them, but does not commit them)
3. tag the repositories with `tag`
4. push the tags, for example `git push origin stls13` and `git -C mod-ui push origin stls13` (the same for `mod-host`,
   `mod-dwarf-controller` and `alabs-mod-diagnostics-logs`)
5. publish the `.tar` and `.tar.sha1` files of `images/<device>` in the [releases](https://github.com/sejerpz/alabs-mod-custom-images/releases)

---

## 7. Install the image

Install the new image with the standard MOD update procedure, as described in the
[README](https://github.com/sejerpz/alabs-mod-custom-images#how-to-install-the-starless-image)
and in the [official MOD Releases guide](https://wiki.mod.audio/wiki/Releases).
