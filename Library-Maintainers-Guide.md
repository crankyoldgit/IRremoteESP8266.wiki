# Library Maintainers Guide & Notes.

## New version release checklist
1. `git checkout master; git pull`  Make sure your _master_ branch is up-to-date
1. `git checkout -b vXX.YY.ZZ` Where vXX.YY.ZZ is the new version string. e.g. _v2.3.2_
1. Change the library version in the code:
    1. Update `_IRREMOTEESP8266_VERSION_` in `src/IRremoteESP8266.h` to the new version number.
    1. Update `version` in `library.json` & `version=` in `library.properties` accordingly.
    1. All three **must** be the same.
1. Update the version information in the documentation:
    1. Update _"Now Available"_ section in `README.md`.
    1. Update `ReleaseNotes.md` and add a new section for the new release.
        - `git log` should show you the change history.
        - Update the date to today's date for the new release.
1. Run `tools/mkkeywords > keywords.txt` from the top directory. (Requires a Linux machine etc)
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
    1. `Release title`: _IRremoteESP8266_
    1. `Notes`: _Cut & paste from the `ReleaseNotes.md` update._
    1. Make sure the _pre-release_ checkbox is un-checked.
    1. Click the _Preview_ tab and check it looks okay.
    1. _Publish Release_
1. The new release is now **live**. Arduino IDE's Library Manager should pick up the new version within 24 hours.
1. Update any reported bugs that were fixed by changes that happened between this new version and the now previous one.
1. Relax. Grab a cold beverage. It's all done.