# Release Notes

## v6.17.5

### Bug fixes

- Fixed a regression in v6.17.4 that cause bad code to be generated for classes
  with non-public dtors.

### Testing

- Added the `cfg_no_protected_is_private` attribute to build test modules with
  the `--no-protected-is-private` option.
- The GitHub Windows CI is disabled because of an unexplained problem with
  pytest running the whole suite.


## v6.17.4

### ABI versions

The current ABI versions are now v12.20.2 and v13.13.2 and v14.0.0.

### `.pyi` stub files

- The support for
  [PEP 673 (Self Type)](https://peps.python.org/pep-0673/) has been
  revised so that `Self` is only used for the results of inplace slots.
- Enum members are now defined as simple `member = ...`.

### Bug fixes

- Fixed a reference leak in all ABI versions of the `sip` module when parsing a
  signature where an argument of the wrong type followed an argument with an
  overflowed value.
- The generated code that calls `sipConvertFromNewType()` now properly
  tidies up if the conversion fails to avoid a memory leak.  Resolves
  [#124](https://github.com/Python-SIP/sip/issues/124)
- Exception `catch` blocks are now generated in the correct order.

### Testing

- GitHub CI testing has been configured.
- The tests will now run on Python v3.11 and earlier.


## v6.17.3

### ABI versions

The current ABI versions are now v12.20.1 and v13.13.1 and v14.0.0.

### `.pyi` stub files

- The generation of `.pyi` stub files has been improved so that they pass the
  scrutiny of `flake8-pyi`.
- Support has been added for
  [PEP 526 (Syntax for Variable Annotations)](https://peps.python.org/pep-0526/)
  and [PEP 673 (Self Type)](https://peps.python.org/pep-0673/).

### Bug fixes

- The `build-backend` of v12 of the `sip` module is now set explicitly.
- `sipVisitWrappers()` is now much more resilient when visitors create or
  destroy wrappers so reducing the risk of crashes at exit.


## v6.17.2

### Reproduceable builds

Files are now added to wheels in a reproduceable order.

### Bug fixes

- Fixed the type hints for classes and mapped types with the `/Array/`
  argument annotation.
- Include `/` in the appropriate place in a callable's docstring.
- Fixed a regression in the handling of the `/NoTypeHint/` function annotation.


## v6.17.1

### Bug fixes

- Fixed a regression in SIP v6.17.0 that affected projects that created new
  buildables before the configuration was fully completed.  Resolves
  [#118](https://github.com/Python-SIP/sip/issues/118)
- Fixed the generated `.pyi` stubs for `__eq__` and `__ne__`.
- Fixed a regression in SIP v6.17.0 in the generation of `.pyi` stub files that
  only affects PyQt-based projects.


## v6.17.0

### ABI versions

The current ABI versions are now v12.20.0 and v13.13.0 and v14.0.0.

### Plugin API

A new plugin API has been added.  This allows bindings authors to extend SIP,
for example by adding new directives and annotations.

As a consequence all hard-coded support for PyQt has been removed.

Resolves [#6](https://github.com/Python-SIP/sip/issues/6)

### Support for porting to API v14.

Handwritten code is provided with a dummy `sipMS`.

When targeting ABI v12 `__hash__()` implementations are now allowed to return
`Py_hash_t` as well as `long`.

The following have been added to APIs v12 and v13 to aid in porting handwritten
code to v14.

- `sipGetAssignmentFunction()`
- `sipMakeAbsolute()`
- `sipGetModuleStateByType()`
- `sipGetPyTypeRef()`
- `sipGetVoidPtrType()`
- `sipObjectGuard`, `sipObjectGuard_New()`, `sipObjectGuard_GetModuleState()`,
  `sipObjectGuard_GetRef()` and `sipObjectGuard_Release()`
- `sipParseResultObject()`
- `sipTypePluginData()`

### API deprecations

- `sipParseResult()` has been deprecated, `sipParseResultObject()` should be
  used instead.
- `sipTypeAsPyTypeObject()` has been deprecated, `sipGetPyTypeRef()` should be
  used instead.

### Restore `sip` module v13.11.1

v13.11.1 of the `sip` module was mistakenly released from a branch that was
never merged.  Instead the changes were included in v13.12.0 of the module.
The timeline has now been fixed.

### Bug fixes

- Fixed a regression in reporting unsupported ABI versions.
- The `TransferThis` function annotation has been fixed so that `self` won't be
  garbage collected before the corresponding C++ instance is destroyed.
- Fixed a regression in SIP v6.16.1 that meant that bindings using legacy ABIs
  would not build if they didn't specify `%MinimumABIVersion`.  Resolves
  [#114](https://github.com/Python-SIP/sip/issues/114)
- Fixed a regression in SIP v6.16.1 in the handling of comparison operators
  defined in namespaces.
- Reverted a change in SIP v6.15.2 that broke methods with the `/Factory/`
  annotation that had an argument with the `/TransferThis/` annotation.
  Resolves [#117](https://github.com/Python-SIP/sip/issues/117)
- Methods with the `/Factory/` annotation can now return wrappers that were
  created by a Python reimplementation of a C++ virtual with any Python
  attributes intact.


## v6.16.1

### Support for GCC v16

The code generated for comparison operators was changed to satisfy GCC v16's
implementation of C++20.

### Support for multi-arch stable ABI filenames

Python v3.15 adds support for architecture-specific tags in the names of
extension modules that use the stable ABI.  SIP will generate these tags if
they are supported.

This also fixes a regression in SIP v6.16.0.  Resolves
[#112](https://github.com/Python-SIP/sip/issues/112)

### Bug fixes

- Reverted a change in SIP v6.16.0 that allowed options specified as arguments
  to a `sipbuild.Project` sub-class in a `project.py` file to be overridden on
  the command line or in a `pyproject.toml` file.


## v6.16.0

### ABI versions

The current ABI versions are now v12.19.0 and v13.12.0 and v14.0.0.

### ABI v14

ABI v14 has been added as an experimental ABI.  Bindings that target this
ABI can support multiple interpreters and free-threading.  Python v3.15 or
later is required.

### Typing improvements

- `__buffer__()` and `__release_buffer__()` are now generated as part of a
  class definition in a `.pyi` file where appropriate.

### `sipbuild` Module

`get_limited_abi_version()` was added to the `Project` class to give a
project complete control over the version of the Python ABI to be targeted.

### Support for PEP 803

Support was added for
[PEP 803 (Stable ABI for Free-Thread Builds)](https://peps.python.org/pep-0803/).
The `Py_TARGET_ABI3T` C preprocessor macro is defined and the `abi3.abi3t`
composite wheel tag is used when appropriate.

### Improved pickle support

The format used to pickle wrapped types has been changed to be more robust
and faster.  Pickles using the legacy format can still be read but the new
format will be used if they are rewritten.  All ABI versions can read the
new format.

### `/Factory/` not supported for non-pointers

The `/Factory/` annotation is not intended to be used for callables that
return non-pointers.  This is now enforced and will result in a build-time
error.

### Improved support for `/Movable/`

The `/Movable/` mapped type annotation is properly supported when an
instance is returned by a Python reimplemention of a virtual.

It is now a build error when it is known that a mapped type needs to be
copied and there is no assignment operator available.

Some mapped type annotations imply the setting of other mapped type
annotations.  These are now documented.

Resolves [#110](https://github.com/Python-SIP/sip/issues/110)

### Bug fixes

- It is now possible to override a setting in `pyproject.toml` from the
  command line
- Explicitly clean up temporary build directories to avoid a resource
  warning.
- It is now an error to specify `DisallowNone` for string types.
- Fixed bugs in ABI v12 and v13 that could cause crashes when memory is
  short.
- The /Capsule/ typedef annotation now behaves as documented.
- Virtual error handlers are now handled correctly.
- Ensure that the `--help` and `--version` command line options work when
  the `pyproject.toml` file is missing.
  Resolves [#109](https://github.com/Python-SIP/sip/issues/109)
- Ensure than the `--help` and `--version` command line options always
  work.  Resolves [#107](https://github.com/Python-SIP/sip/issues/107)
- A regression in v6.15.0 in the [PEP 604]((https://peps.python.org/pep-0604/)
  support for using the `|` operator
  instead of `Optional` in pointers to ordinary types was fixed.  Resolves
  [#108](https://github.com/Python-SIP/sip/issues/108)
- The type hints generated for output arguments is now correct.
- A number of other type hint fixes to make them more accurate.
- Generated type stub files no longer depend on import loader side effects.

### Testing

- Added tests for generating a C module.
- Added tests for the state of the GIL support.
- Added tests for for wrapped variables.
- Added tests for `%GetCode` and `%SetCode`.
- Added tests for exceptions.
- Added tests for sub-class convertor code.
- Added tests for errors in constructors and methods.
- Added tests for the `/Supertype/` class annotation.
- Added tests for attributes that are class instances.
- Added tests for pickling wrapped types.
- Added tests for pickling custom enum values.
- Added tests for the buffer protocol support.
- Added tests for abstract classes.
- Added tests for argument parsing.
- Added tests for `__dir__()` support.
- Added tests for slots.

### Documentation

- Remove warnings when building the documentation.
- Updated the documentation theme.


## v6.15.3

### Bug fixes

- Fixed the handling of virtuals that return enums with a non-`int` base type.
  Resolves [#105](https://github.com/Python-SIP/sip/issues/105)
- A regression in v6.15.2 that caused a crash if `MinimumABIVersion` was not
  specified was fixed.  Resolves
  [#106](https://github.com/Python-SIP/sip/issues/106)

### Deprecations

The use of the `%MinimumABIVersion` directive will be required in SIP v7.
Failing to use it now results in a deprecation warning.

### Testing

- The tests now amend `CXXFLAGS` instead of overwriting them.  This fixes
  `blhc` (build log hardening check) in Debian.  Pull request
  [#104](https://github.com/Python-SIP/sip/pull/104).


## v6.15.2

### Enhancements

- The way in which the parser checks for duplicate attributes in a scope is now
  quick and complete.

### Bug fixes

- Operators that take an enum as their first argument is now fixed in ABI v13.
  The latest ABI v13 version is v13.11.1.
- The handling of the wrapped instance result of a call to a method with the
  `/Factory/` annotation has been fixed in the case where result was created by
  a Python reimplementation of a C++ virtual.
- Fixed a warning about an unclosed file when generating code.
- Removed support for all remaining Python v2 exceptions.

### Testing

- The tests are now included in the sdist.  Resolves [#103](https://github.com/Python-SIP/sip/issues/103)
- The mixins test was fixed so that it will run on Python v3.12 and earlier.
  Resolves [#101](https://github.com/Python-SIP/sip/issues/101)
- Added tests including those related to enums and importing wrapped modules.
- Tests may now use separate `.h` files rather then code embedded in the `.sip`
  files.

### Documentation

- Added recommendations regarding the ways to specify the ABI version to use.


## v6.15.1

### Bug fixes

- A super-class of a disabled class was not ignored if it was disabled itself.
- Fixed a regression in the generation of class definitions when using old ABI
  versions that don't support arrays.
- Fixed a regression in the checking if a name clashed with the name of a class
  in the same scope.  Resolves
  [#99](https://github.com/Python-SIP/sip/issues/99)
- Fixed a regression in the code generated for static functions defined in
  hidden namespaces.


## v6.15.0

### Removal of support for Python v3.9

Python v3.9 is no longer supported.  As a consequence
[PEP 604](https://peps.python.org/pep-0604/) is now supported and type hints no
longer use `Optional` and `Union`.

The current ABI versions are now v12.18.0 and v13.11.0.

Resolves [#93](https://github.com/Python-SIP/sip/issues/93)

### Optimisations to improve the speed of code generation

A number of optimisations have been made to significantly reduce the time taken
to generate the bindings code. For example the generation of the QGIS Python
bindings (excluding the compilation of the generated code) is around 5x faster.

### Test framework

The test framework has been rewritten to use `pytest` instead of `unittest`.
Many tests have been added and the test suite can be run for each supported ABI
version.  See the `README.md` file in the `test` subdirectory for more details.

### `SIP_ABI` pseudo-timeline

The `SIP_ABI` pseudo-timeline was added to allow the ABI version to be tested
in `%If` directives.

### Support for `_Bool`

`_Bool` can now be used as a synonym for `bool`.

### `sip` Module Configuration

The `%SipModuleConfiguration` directive is used by ABI v14 to specify how the
`sip` module is expected to behave.  For example it can be configured to behave
like v12 or v13.

The `--option` option has been added to the `sip-module` command line tool
in order to configure a generated sdist to behave accordingly.

### Support for Multiple Interpreters and Free Threading

In anticipation of the support for multiple interpreters and free threading (to
be implemented in ABI v14), and `multi_interpreter_support` and `gil_use` have
been added as arguments to the `%Module` directive.

### Documentation

The documentation for `SIP_PYOBJECT` and similar types has been clarified to
state that callables returning objects of those types **must** return a **new**
reference.

Resolves [#96](https://github.com/Python-SIP/sip/issues/96)

### Bug fixes

- Global or static string pointers (of any encoding) and Python objects with
  `NULL` values are now interpreted as `None` rather than causing a crash.
- Global or static `void *` variables caused invalid code to be generated.
- Global or static explicitly signed or unsigned string pointers caused invalid
  code to be generated.
- Global or static `Py_hash_t` and `Py_ssize_t` variables were being completely
  ignored.
- The fully qualified names of `simplewrapper`, `wrapper` and `wrappertype` in
  an embedded `sip` module are now correct.
- Attempting to delete a wrapped class instance attribute will now raise an
  exception rather than crash.
- A regression that meant that generated wheels were not compressed has been
  fixed.


## v6.14.0

### Specification of target ABI version

`sip-sdist` now has a `--abi-version` command line option to be used if a value
is not specified in `pyproject.toml`.

### Bug fixes

- Bugs in the handling of the default target ABI have been fixed.
- Fixed a regression in v6.13.1 in the handling of composite modules.  Resolves
  [#95](https://github.com/Python-SIP/sip/issues/95)


## v6.13.1

### Bug fixes

Fixed a regression in v6.13.0 in the handling of mapped types for C++
templates with `typedef`ed arguments.


## v6.13.0

### `/ExportDerivedLocally/` class annotation

The new `/ExportDerivedLocally/` class annotation is similar to the
`/ExportDerived/` class annotation except that it only makes the derived
class declaration available to handwritten code in the module in which the
class was defined.

### `%TypeDerivedCode` directive

The new `%TypeDerivedCode` directive allows handwritten code to be specified
that is included at the start of the declaration of a derived class.

### Support for SBOMs

The `tools.sip.project.sbom-files` key in `pyproject.toml` is used to
specify a list of files (and glob-style patterns) that will be copied to
the `.dist-info/sboms` directory as described in
[PEP 770](https://peps.python.org/pep-0770/).

Resolves [#83](https://github.com/Python-SIP/sip/issues/83)

### Improved error reporting

When a build fails the last 100 lines of the build output will be
displayed.  As with previous versions the `--verbose` option must be
specified to see the full build output.

Resolves [#84](https://github.com/Python-SIP/sip/issues/84)

### Support for bool-based enums

Enums can now have `bool` as a base type.

Resolves [#88](https://github.com/Python-SIP/sip/issues/88)

### Non-public super-classes not supported

An attempt to use non-public super-classes will now result in a deprecation
message rather than being silently ignored.  The super-class should simply
be removed.

### Bug fixes

- Fixed the code generated for operator casts.
- Fixed the handling of mapped types for C++ templates with `typedef`ed
  arguments.
- Fixed the test for the `/Movable/` annotation so that it works with
  Python v3.14.  Resolves [#82](https://github.com/Python-SIP/sip/issues/82)
- A mis-named enum member was corrected.  Resolves [#86](https://github.com/Python-SIP/sip/issues/86)
- Specifying `%Docstring` as a sub-directive of the `%Module` directive
  generated invalid code.  Resolves [#81](https://github.com/Python-SIP/sip/issues/81)


## v6.12.0

### Support for C++11 enum base types

Support was added for C++11 enum base types.  At the moment this is limited
to base types no larger than `int`s.  Prior to this support, all enums were
assumed to be `int` which breaks on big-endian systems.

Resolves [#75](https://github.com/Python-SIP/sip/issues/75)

### Bug fixes

- Fixed a regression in v6.11.0 affecting class names as template
  arguments.  Resolves [#77](https://github.com/Python-SIP/sip/issues/77)


## v6.11.1

### Bug fixes

- The [PEP 517](https://peps.python.org/pep-0517/) `build_wheel()` hook has
  been fixed after it regressed in v6.11.0.  Resolves
  [#73](https://github.com/Python-SIP/sip/issues/73)
- The handling of calls where `self` is passed as an argument in ABI v13 was
  fixed.  Resolves [#74](https://github.com/Python-SIP/sip/issues/74)


## v6.11.0

### Added the `/Movable/` mapped type annotation

When the `/Movable/` annotation is specified for a mapped type, values of that
type are wrapped in calls to `std::move()` when passing them as arguments to a
C++ callable.  In addition the `/Transfer/` argument annotation is
automatically applied.

Resolves [#60](https://github.com/Python-SIP/sip/issues/60)

### Support for template arguments in super-classes

It is now possible to invoke a class template as a super-class in a class
template.

Resolves [#12](https://github.com/Python-SIP/sip/issues/12)

### Determining the version of the limited API to use

The version of the limited API to use is now taken from the `requires-python`
field of the metadata in a project's `pyproject.toml` file.  If this is not
specified then (as with previous versions of SIP) the version of the oldest
supported version of Python is used.

Resolves [#58](https://github.com/Python-SIP/sip/issues/58)

### `%Docstring` support for namespaces

The `%Docstring` directive can now be specified for C++ namespaces.

Resolves [#11](https://github.com/Python-SIP/sip/issues/11)

### Support for `operator~()` in the global scope

`operator~()` can now be specified in the global scope.

Resolves [#9](https://github.com/Python-SIP/sip/issues/9)

### Use consistent timestamps when creating wheel files

The value of the environment variable `SOURCE_DATE_EPOCH`, if defined, will be
used as the timestamp for all files included in a wheel.  This ensures wheel
building is repeatable.

Pull request [#70](https://github.com/Python-SIP/sip/pull/70)

### Bindings support for [PEP 639](https://peps.python.org/pep-0639/)

- The `project` section of `pyproject.toml` files may now use `license` to
  specify a valid SPDX license expression.  `license-files`, if specified, is a
  list of glob patterns describing the files containing licensing information.
  The old style of `license` is deprecated.
- The metadata format of the generated `PKG-INFO` file of an sdist will
  normally be v2.4.  If the deprecated form of `license` is used in
  `pyproject.toml` then it will be v2.2.
- License files will be installed in the `licenses` sub-directory of the
  generated `.dist-info` directory of a wheel.
- `packaging` v24.2 is now required.

Resolves [#69](https://github.com/Python-SIP/sip/issues/69)

### Normalised wheel names

The names of wheel files (both those generated by `sip-wheel` and indirectly
from the sdists created by `sip-module`) now conform to current PyPA standards.

Resolves [#68](https://github.com/Python-SIP/sip/issues/68)

### `pyproject.toml` now conforms to [PEP 639]((https://peps.python.org/pep-0639/)

The licensing information in SIP's `pyproject.toml` now conforms to
[PEP 639](https://peps.python.org/pep-0639/).
This means that the minimum `setuptools` version is v77.

### Bug fixes

- The handling of unknown `%Timeline` tags in `%If` directives has been fixed.
  An unknown tag is assumed to refer to a later version than all the known
  tags.  Therefore `(unknown -)` will always be false, and `(- unknown)` will
  always be true.
- Generated code will not contain digraphs.  This usually affects C++
  extensions being built with the default `setuptools` builder.
- Long deprecation messages are now handled correctly.  Pull request
  [#67](https://github.com/Python-SIP/sip/pull/67)

### Documentation fixes

- Fixed the documentation for `SIP_ABI_MAJOR_VERSION` and
  `SIP_ABI_MINOR_VERSION` for both v12 and v13 of the ABI.

### Improved unit tests

The support for writing unit tests for SIP has been improved and documented.
In particular, test cases that require multiple test modules to be built are
now supported.


## v6.10.0

### Introspection of the `sip` module ABI version

`SIP_ABI_VERSION` has been added as a module attribute of the `sip` module.
This is an integer that represents the ABI version that the module implements
as a 3 part hexadecimal number.

This has been implemented in ABIs v12.17 and v13.10.

Resolves [#62](https://github.com/Python-SIP/sip/issues/62)

### `sip-module` support for older ABI versions

The ability of `sip-module` to generate sdists for older ABI versions has been
restored.  The oldest that can be generated are v12.9 and v13.1 which are the
oldest non-deprecated versions.

The documentation now contains brief histories of these versions.

Resolves [#61](https://github.com/Python-SIP/sip/issues/61)

### Default ABI version

The default minor ABI version to use is now the latest minor version for a
particular major version (rather than `0` as it was previously).

Resolves [#63](https://github.com/Python-SIP/sip/issues/63)

### Specify the ABI version on the command line

The `--abi-version` command line option has been added to `sip-build`,
`sip-install` and `sip-wheel` to specify the ABI version of the `sip` module to
generate code for.

Resolves [#64](https://github.com/Python-SIP/sip/issues/64)

### Added the `%MinimumABIVersion` directive

The `%MinimumABIVersion` directive is used to specify the minimum `sip` module
ABI to target in order to ensure that all calls to the public API from
handwritten code are available.

A consequence of this change is that passing string values to the
`/Deprecated/` annotation no longer requires an ABI version that supports them
to be targeted.  If the targeted ABI version does not support them they are
simply ignored.

Resolves [#65](https://github.com/Python-SIP/sip/issues/65)

### Escaping special characters in string annotations

The value of a string annotation uses the `;` and `:` characters to allow
platform- and feature-specific values to be defined.  These special characters
can now be escaped using a leading `\\`.  This capability has now been
documented.

Resolves [#59](https://github.com/Python-SIP/sip/issues/59)

### Bug fixes

- The license designator in `setup.py` for the latest versions of the `sip`
  module are now correctly specified as `BSD-2-Clause`.
- The code generation has been fixed for classes created by instantiating
  mapped type templates using a `typedef` with the `/NoTypeName/` annotation.
  Resolves [#66](https://github.com/Python-SIP/sip/issues/66)


## v6.9.1

### `sip-sdist` creates PEP 625 compatible file names

The sdists created by `sip-sdist` are now compatible with
[PEP 625](https://peps.python.org/pep-0625/) in that they have lower case
names.  This ensures that they will still be able to be uploaded to PyPI.

Resolves [#23](https://github.com/Python-SIP/sip/issues/23)

### Update the minimum version of `setuptools`

The minimum version of `setuptools` used by SIP and by the generated `sip`
module sdists has been set to v69.5.  This is the oldest version that
supports [PEP 625](https://peps.python.org/pep-0625/).

Resolves [#55](https://github.com/Python-SIP/sip/issues/55)

### `sip` module sdist `Requires-Python` is incorrect

The minimum Python version in the generated `sip` module metadata is now
set to v3.9.

Resolves [#56](https://github.com/Python-SIP/sip/issues/56)


## v6.9.0

### Removal of support for Python v3.8

- Generated bindings now require Python v3.9 or later.
- Type hints now conform to [PEP 585](https://peps.python.org/pep-0585/).
- The latest `sip` module ABI versions are v12.16 and v13.9.

Resolves [#37](https://github.com/Python-SIP/sip/issues/37)

### Added support for the `deprecated()` decorator in `.pyi` files

- `.pyi` files now use the `deprecated()` decorator when the `/Deprecated/`
  annotation is specified.
- The `/Deprecated/` annotation may now specify an optional string which will
  be appended to the default deprecation warning.

Resolves [#8](https://github.com/Python-SIP/sip/issues/8)

### PyQt-specific support for registering `QFlags` types

Calls to `qMetaTypeId()` for all `QFlags` mapped types are now automatically
generated for PyQt using ABI v13.

Resolves [#43](https://github.com/Python-SIP/sip/issues/43)

### Bug fixes

- The handling of the SIP versions timeline was fixed.  Resolves
  [#47](https://github.com/Python-SIP/sip/issues/47)
- Annotations are now only validated if they are known to be needed.
- The buffer protocol support for byte objects was fixed.  Resolves
  [#36](https://github.com/Python-SIP/sip/issues/36)
- All outstanding compiler warnings were eliminated when building the `sip`
  module.  Resolves [#32](https://github.com/Python-SIP/sip/issues/32)
- Redundant `%` in trace output of `this` pointer in were removed.  Pull
  request [#33](https://github.com/Python-SIP/sip/pull/33)


## v6.8.6

### Handle single number macOS deployment targets

If the macOS deployment target (as returned by `sysconfig.get_platform()`)
was just a major version number then SIP would crash.

Resolves [#31](https://github.com/Python-SIP/sip/issues/31)

### Support for architectures where `char` is unsigned

Conversions to and from `char` and Python integer objects on architectures
where `char` was unsigned (eg. Linux on ARM) have been fixed.

The latest `sip` module ABI versions are v12.15 and v13.8.

Resolves [#29](https://github.com/Python-SIP/sip/issues/29)

### Support for building from git archives

`.git_archival.txt` and `.gitattributes` were added so that git archives
contain the necessary metadata for [setuptools-scm](https://setuptools-scm.readthedocs.io/en/stable/usage#git-archives).

Pull request [#30](https://github.com/Python-SIP/sip/pull/30)

### Run the tests using the current Python version

The tests are run using the current Python version instead of the default
one to make it easier to test using multiple Python versions.

Pull request [#27](https://github.com/Python-SIP/sip/pull/27)


## v6.8.5

### Missing dependency in `pyproject.toml`

Added `setuptools` as a project dependency.

Resolves [#26](https://github.com/Python-SIP/sip/issues/26)

### V6.8.4 release notes are incorrect

The incorrect entries in the v6.8.4 release notes regarding the latest ABI
version numbers were removed.

Resolves [#24](https://github.com/Python-SIP/sip/issues/24)


## v6.8.4

### Added support for Python v3.13

Python v3.13 raises the minimum macOS version to 10.13.  Ensure that this
minimum is used for wheel names for projects where all modules use the limited
ABI, no matter what the minimum requirement of the version of Python being used
to build the wheel is.

Eliminated all compiler warnings on all platforms when building the `sip`
module.

Removed calls to all deprecated parts of the Python API.

Resolves [#22](https://github.com/Python-SIP/sip/issues/22)

### Make all tools accessable using `python -m`

`sip-distinfo` can now also be run using `python -m sipbuild.tools.distinfo`.

`sip-module` can now also be run using `python -m sipbuild.tools.module`.

Resolves [#21](https://github.com/Python-SIP/sip/issues/21)

### Assume C99 support

`_Bool` and `stdbool.h` are assumed to be available on all supported platforms.

`va_copy` is assumed to be available on all supported platforms.

Resolves [#13](https://github.com/Python-SIP/sip/issues/13)

### Object map incorrect size assumptions for Windows 64

`uintptr_t` is now used as the hash key in the object map rather than
`unsigned long`.

Resolves [#14](https://github.com/Python-SIP/sip/issues/14)

### `%MappedType` documentation error

The documentation for the `MappedType` directive incorrectly stated that the
type was `type` rather than `base-type`.

Resolves [#10](https://github.com/Python-SIP/sip/issues/10)

### Missing import affecting XML generation

The generation of XML (used by PyQt documentation) failed because of a missing
import.

Resolves [#18](https://github.com/Python-SIP/sip/issues/18)

### Fixed the generation of module-level attributes

This is a regression in SIP v6.8 and only affects attributes defined in hidden
namespaces.

Resolves [#19](https://github.com/Python-SIP/sip/issues/19)

### Documentation updates

The documentation is now hosted at
[Read the Docs](https://python-sip.readthedocs.io).

Resolves [#2](https://github.com/Python-SIP/sip/issues/2)

### Completion of the migration from Mercurial

SIP is now licensed under the BSD-2-Clause license.

`README.md` now reflects the state of the migration.

The project has now been migrated from `setup.py` to `setuptools_scm` and
`pyproject.toml`.

Resolves [#1](https://github.com/Python-SIP/sip/issues/1)
