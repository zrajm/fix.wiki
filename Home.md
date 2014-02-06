### Wiki Pages

* [[Selling Points]] (In More Detail)
* [[Inspiration and References]]

### What Is the Purpose of Fix?

My main reasons for writing fix is that I wanted a build system that was:

* **Small, self-contained and fast** – Everything (including basic
  documentation) contained in a single program file, easy to copy wherever you
  need it.

* **Without dependencies** – Everything you need is already installed a
  standard GNU/Linux system. (Perl is the only thing required).

* **[[Git-like]] in behavior** – Fix will automatically find it's
  configuration, whether its in the current directory, or any of the parent
  directories (just like git does). – So you don't have to change dir to where
  your `Makefile` is before rebuilding.
