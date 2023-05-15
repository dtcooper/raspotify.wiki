All that's required is [Docker](https://www.docker.com/) on a \*nix system with
[git](https://git-scm.com/) and [Make](https://www.gnu.org/software/make/). Packages
can be built on any amd64 platform that runs docker.

On Debian/Ubuntu you can install git and Make with:
```bash
sudo apt-get install git build-essential

```

`clone` and `cd` in.

```bash
git clone https://github.com/dtcooper/raspotify
cd raspotify
```

Build just the `armhf` package.
```bash
make armhf
```

Build just the `arm64` package.
```bash
make arm64
```

Build just the `amd64` package.
```bash
make amd64
```

Build all packages.
```bash
make
```

The `.deb` file(s) will be in your project directory.
### With the exception of fixing typos please do **NOT** edit this or any other Wiki page without at least opening a discussion.