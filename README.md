## What is NeoVala?
NeoVala is a fork of the Vala programming language, that is maintained in a way to encourage accelerated progress across its entire ecosystem. 

NeoVala is a programming language with clear syntax inspired by C, C# and Java; automatic memory management; and modern language features. It compiles to C and produces binaries that run directly with native performance, without needing an interpreter, garbage collector, or any special environment setup. Vala provides excellent interoperability with C, enabling large parts of the existing ecosystem of C libraries to be used seamlessly from NeoVala.

NeoVala is designed to work with the GObject type system and the wider GNOME platform. Classes, properties, signals, interfaces, asynchronous methods, and other GObject concepts are integrated directly into the language syntax. Vala lets you write GObject code in a concise and readable form, while the compiler generates the underlying C code, including the usual GObject boilerplate.

NeoVala can also be used independently of GObject and GLib. In this role, it functions as a convenient, lightweight language, suitable for implementing command-line tools, services, libraries, and other kinds of software. You can use as much or as little of the GNOME stack as your use case calls for.

`neovalac`, the NeoVala compiler, is a self-hosting compiler that translates
NeoVala source code into C source and header files. It uses the GObject
type system to create classes and interfaces declared in the NeoVala source
code.

The syntax of NeoVala is similar to C#, modified to better fit the GObject
type system. NeoVala supports modern language features as the following:

 * Interfaces
 * Properties
 * Signals
 * Foreach
 * Lambda expressions
 * Type inference for local variables
 * Generics
 * Non-null types
 * Assisted memory management
 * Exception handling

NeoVala is designed to allow access to existing C libraries, especially
GObject-based libraries, without the need for runtime bindings. All that
is needed to use a library with NeoVala is an API file, containing the class
and method declarations in NeoVala syntax. NeoVala currently comes with
bindings for GLib and GTK+.

Using classes and methods written in NeoVala from an application written in
C is not difficult. The NeoVala library only has to install the generated
header files and C applications may then access the GObject-based API of
the NeoVala library as usual. It should also be easily possible to write a
bindings generator for access to NeoVala libraries from applications
written in e.g. C# as the NeoVala parser is written as a library, so that
all compile-time information is available when generating a binding.

More information about NeoVala is available at [https://neovala.dev](https://neovala.dev)


## Building NeoVala
Instructions on how to build the latest version of NeoVala.
These can be modified to build a specific release.

### Step One:
Install the following packages:

 * a C compiler, e.g. GCC
 * a C library, e.g. glibc
 * glib (>= 2.56)
 * gobject-introspection
 * flex
 * bison
 * Graphviz (libgvc) (>= 2.16) to build valadoc
 * make
 * autoconf
 * autoconf-archive
 * automake
 * libtool

These additional packages are needed to generate the documentation:

 * help2man when updating the man pages
 * sphinx, python-furo
 * latexmk, texlive for PDF generation

### Step Two:
Decide where the NeoVala compiler is to be found.

NeoVala is self-hosting so it needs another NeoVala compiler to compile
itself.  `valac` is the name of the executable and can be:

 * installed from an existing package
 * built from a source tarball
 * built from the [NeoVala bootstrap module](https://gitlab.gnome.org/Archive/vala-bootstrap)

If you have an existing `valac` installed then move on to step three.

If you don't have an existing version of NeoVala installed (i.e. because you're
bootstrapping or cross-compiling) then a source tarball or the vala-bootstrap
module contain pre-compiled C files from the NeoVala sources. These can be used
to bootstrap `valac`.

Current releases of source tarballs can be downloaded via:

https://download.gnome.org/sources/vala/

or the vala-bootstrap module is available at:

https://gitlab.gnome.org/Archive/vala-bootstrap


Here is an example on how to download and compile from a NeoVala release tarball.
In this example it is release version 0.48.25:

```sh
curl --silent --show-error --location https://download.gnome.org/sources/vala/0.48/vala-0.48.25.tar.xz --output vala-bootstrap.tar.xz
tar --extract --file vala-bootstrap.tar.xz
cd vala-bootstrap
./configure --prefix=/opt/vala-bootstrap
make && sudo make install
```

The configure script will check if `valac` can be found in PATH. If not then
`valac` is bootstrapped from the C source files in the tarball.
If you do not wish to install the bootstrapped version of `valac` it can be
found in `vala-bootstrap/compiler/valac` This is a libtool wrapper script
that makes the libraries in the build directory work together.


An example of downloading and compiling from the bootstrap module:

```sh
git clone https://gitlab.gnome.org/Archive/vala-bootstrap
cd vala-bootstrap
touch */*.stamp
VALAC=/no-valac ./configure --prefix=/opt/vala-bootstrap
make && sudo make install
```

### Step Three:
Compiling the newest NeoVala from the repository using a pre-installed `valac`:

```sh
git clone https://gitlab.gnome.org/GNOME/vala
cd vala
./autogen.sh
make && sudo make install
```

To use `valac` from a bootstrapped build detailed in step two use:

```sh
git clone https://gitlab.gnome.org/GNOME/vala
cd vala
VALAC=/opt/vala-bootstrap/bin/valac ./autogen.sh
make && sudo make install
```

### Compiling Different NeoVala Versions
Maybe you now want to compile NeoVala with the new version you have just installed.
Then you simply clean the version files and start the build. Be warned that
`git clean -dfx` **will remove all untracked files** from the source tree:

```sh
git clean -dfx
./autogen.sh
make && sudo make install
```

If you wish to build a specific release, for example 0.56.17:

```sh
git checkout 0.56.17
git clean -dfx
./autogen.sh
make && sudo make install
```
