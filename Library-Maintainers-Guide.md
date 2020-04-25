# Library Maintainers Guide & Notes.

## Writing code
### Code Lint and Style
All of the code in this library (including examples and tools) tries to comply with various style guides. We also have a automated zero-tolerance for lint errors. All commits are subjected to automated style guide & lint checks as part of the Travis checks. You should run these checks prior to committing or sending a PR etc.

#### General
* Spaces, not tabs. Indents with two spaces.
* Limit line lengths to 80 characters. URLs are exempt.
* For overall style consistency, if there is an available ''Google'' code style guide, follow that.
* Use meaningful identifiers. Single letter variables etc are really only acceptable for iterators on small loops.
* Write your code so that it can be unit tested.
* Write unit tests.
* These are a guide only, not rules. They can be broken when appropriate. The universe will not end. ;-)

#### C++
* Style guide: [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
* Linter: [cpplint](https://github.com/cpplint/cpplint)
* Checks enforced for: [*.{h,c,cc,cpp,hpp,ino}](https://github.com/markszabo/IRremoteESP8266/blob/master/.travis.yml#L47)
* All internal library code _must_ use [c99 exact-width type definitions](https://en.wikipedia.org/wiki/C_data_types#Fixed-width_integer_types).
e.g. `uint16_t` instead of `unsigned int` etc.

#### Python
* Style guide: [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
* Linter: [ pylint](https://www.pylint.org/) with [pylintrc](https://github.com/markszabo/IRremoteESP8266/blob/master/pylintrc ) config.
* Automatic code style formatting: [yapf](https://github.com/google/yapf) with a [ .style.yapf](https://github.com/markszabo/IRremoteESP8266/blob/master/.style.yapf) config. e.g. Google and two-space indents.
* Checks enforced for: [*.py](https://github.com/markszabo/IRremoteESP8266/blob/master/.travis.yml#L48)

### Testing
* Please write unit tests for your code. They are preferred, not a requirement. However it is good engineering practice to write them.
* Indicate in your commits/PR if you have/haven't actually tested the code, especially if there are no Unit Tests for it.
* Run _all_ the existing unit tests before you commit/create a PR. Travis will also do it but it will email everyone saying something broke. It will save you some embarrassment. ;-)

### Code review
* It is "best practice" to have your code reviewed by someone else prior to submission. Do it, but it's not a hard requirement.
* If no changes have been requested by a reviewer after a week or so (including no response) you can submit the code.
* You only need a single review approval before merging.
* As a reviewer, try to offer constructive advice and if it is trivial, make the change required in the PR if you can.
* Be kind to first-time or novice contributors, but don't compromise the library to accommodate them obviously.
* Emergency non-reviewed commits & PRs are fine. Use your common sense. i.e. A trivial change that fixes a bug. Typos etc. 

## Unit Tests
The [Unit Tests](https://en.wikipedia.org/wiki/Unit_testing) which are under the [test/](https://github.com/markszabo/IRremoteESP8266/tree/master/test) & [tools/](https://github.com/markszabo/IRremoteESP8266/tree/master/tools) directories are for a Unix machine, **not** the micro-controller (ESP8266). e.g. For [Travis](https://travis-ci.org/) & the developer's workstation.

All internal library code _must_ use [c99 exact-width type definitions](https://en.wikipedia.org/wiki/C_data_types#Fixed-width_integer_types).
e.g. uint16_t etc.
You _must_ disable any Arduino/ESP8266 specific code _(e.g. `Serial.print()` etc.)_ using something like:
```
#ifndef UNIT_TEST
<Arduino specific code ...>
#endif
```

The Unit Tests & Test Coverage are not perfect as we can not emulate hardware specific features and differences. e.g. Interrupts, GPIOs, CPU instruction timing etc, etc.

The example code has no unit tests.

To run the tests yourself, try the following:
```
$ cd test
$ make install-googletest  # Only ever needs to be run once.
$ make run_tests
```

## New version release checklist
1. `git checkout master; git pull`  Make sure your _master_ branch is up-to-date
1. `git checkout -b vXX.YY.ZZ` Where vXX.YY.ZZ is the new version string. e.g. _v2.3.2_
1. Change the library version in the code:
    1. Update `_IRREMOTEESP8266_VERSION_` in `src/IRremoteESP8266.h` to the new version number.
    1. Update `version` in `library.json` & `version=` in `library.properties` accordingly.
    1. All three **must** be the same.
1. Update the version information in the documentation:
    1. Update _"Now Available"_ sections in `README.md` & `README_??.md`.
    1. Update `ReleaseNotes.md` and add a new section for the new release.
        - `git log` should show you the change history.
        - Update the date to today's date for the new release.
1. Run `tools/mkkeywords > keywords.txt` from the top directory. (Requires a Linux machine etc)
1. Run `tools/scrape_supported_devices.py` from the top directory. (Requires Python3)
1. `git diff` and review the changes are what you expect.
1. `git commit -a` and create an appropriate entry. e.g. "v2.3.2 release"
1. `git push --set-upstream origin vXX.YY.ZZ`
1. Wait for the [Travis build](https://travis-ci.org/markszabo/IRremoteESP8266) to complete _successfully_.
1. Create a _Pull Request_ to the _'master'_ branch:
    - Set appropriate reviewers as needed.
    - Copy in the new section of the `ReleaseNotes.md` as the PR comment.
1. **Wait** for:
    1. Approval (or not, all the substantial commits should have already been done)
    1. Travis to pass
    1. **Only** then, merge to master.
1. Go to the [Releases tab](https://github.com/markszabo/IRremoteESP8266/releases) in github.
    1. Click _"Draft a new release"_.
    1. `Tag Version`: _vXX.YY.ZZ_
    1. `Target`: _Master_
    1. `Release title`: _IRremoteESP8266_ _vXX.YY.ZZ_
    1. `Notes`: _Cut & paste from the `ReleaseNotes.md` update._
    1. Make sure the _pre-release_ checkbox is un-checked.
    1. Click the _Preview_ tab and check it looks okay.
    1. _Publish Release_
1. The new release is now **live**. Arduino IDE's Library Manager should pick up the new version within 24 hours.
1. Update any reported bugs that were fixed by changes that happened between this new version and the now previous one.
1. Relax. Grab a cold beverage. It's all done.