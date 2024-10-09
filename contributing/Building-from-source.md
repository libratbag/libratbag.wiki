If your distributor doesn't provide *libratbag* or you want to stay bleeding edge you may want to build the program from source. You can either use the git `master` branch to have the latest updates or you can use the official releases by downloading the [latest release](https://github.com/libratbag/libratbag/releases). The following example assumes you want to use the `master` branch.

## Build system

The *libratbag* project uses the [meson build system](http://mesonbuild.com) which in turn uses [ninja](https://ninja-build.org) to invoke the compiler. Beside these two build systems *libratbag* relies on additional dependencies. Learn [here](http://mesonbuild.com/Getting-meson.html) how to obtain *meson*.

## Dependencies

To compile *libratbag* you will need the following dependencies, apart from the build system:
  - [swig](http://www.swig.org)
  - [GLib](https://wiki.gnome.org/Projects/GLib)
  - [JSON-GLib](https://wiki.gnome.org/Projects/JsonGlib)
  - [libudev.so](https://www.github.com/systemd/systemd) (provided by systemd; note that we only depend on this shared library, not on systemd itself)
  - [libunistring](http://www.gnu.org/software/libunistring)
  - [Python](http://www.python.org)
  - [python-evdev](https://python-evdev.readthedocs.io/en/latest)

Optional dependencies:
  - [Linux](https://www.kernel.org) >= 5.2 for Logitech wireless devices
  - [sphinx](http://www.sphinx-doc.org) and [sphinx_rdt_theme](https://github.com/rtfd/sphinx_rtd_theme) for generating documentation

You will also need some other dependencies if you want to run the test suite:
  - [check](https://libcheck.github.io/check)
  - [PyGObject](https://wiki.gnome.org/Projects/PyGObject)
  - [lxml](https://lxml.de)
  - [valgrind](http://valgrind.org)

```
sudo apt install cmake libudev-dev libevdev-dev libsystemd-dev libglib2.0-dev libjson-glib-dev libunistring-dev check valgrind swig
```

## Compiling

Run the following commands to clone *libratbag* and initialize the build:

    > git clone https://github.com/libratbag/libratbag.git
    > cd libratbag
    > meson builddir

And to build or re-build after code-changes, run:

    > ninja -C builddir
    > sudo ninja -C builddir install

Everything will be installed into `/usr/local` by default. Note that this also installs the required files for [DBus Activation](https://github.com/libratbag/libratbag/wiki/Usage#d-bus-activation)

To rebuild, simply `rm builddir` and re-run meson and ninja.

### Overwriting the system installation
If you want to use the git branch as your system installation, **remove your system package first** to avoid any 
potential heisenbugs. Run meson with `--prefix=/usr` and then proceed normally

    > meson builddir --prefix=/usr
    > ninja -C builddir
    > sudo ninja -C builddir install


## What if the build fails

Building on your system may fail due to the causes below:

* **UnicodeDecodeError: 'ascii' codec can't decode byte 0xe2 in position 7317: ordinal not in range(128)**

    Your system's locale is **not** set to a UTF-8 codepage. Before running `meson` change the locale temporarily by exporting `LANG`:

        > export LANG=en_US.utf8

* **Meson encountered an error in file meson.build, [...] Dependency "python3" not found**

    You need to install the python *development* headers, usually a package called `python3-devel` or `python3-dev`.

* **meson.build:50:0: ERROR: Native dependency 'foo' not found**
    
    See [this blog post](https://who-t.blogspot.com/2018/07/meson-fails-with-native-dependency-not-found.html) for advice.

If your problem is not listed, don't worry! Just create a [new issue](https://github.com/libratbag/libratbag/issues) and the *libratbag* team will try to help you.