`build dist` does everything `build full` does and writes a dist package beside the signed OTA. The dist package is a
folder named after the release in the product output directory. It contains the files of the build that are free to
publish, a `manifest.json` and a `sbom.json`, which lists the commit checked out in every repository of the source tree
when the build ran. For every file that contains proprietary content, the manifest lists the public source of the stock
file (for example the full OTA or firmware archive published by the phone maker) and the edits the build applied to it.
The web installer downloads those public sources in the browser and builds the signed, flashable OTA zip from them.

```
build dist <product>-cp2a-userdebug
```

Add `noclean` for a dirty build. The command fails at the start when the devshell does not provide the web installer. It
needs a source tree checked out with repo, since repo lists the commits for `sbom.json` from `.repo`.

Two lines appear at the end:

```
Dist package: <dist package folder>
Test it in the web installer: nix run <web installer flake>#test-release -- <dist package folder>
```

## Testing the dist package

The second line serves the web installer on `http://localhost:8090` with that dist package as its only release.
`--port <port>` picks another port.

Open the address in a browser and pick the build under "Choose a release". The page lists the hosts it will download
from and starts after the click. It downloads the stock files, checks each against the SHA-256 declared in the
manifest, builds the images and writes the zip.

This verifies that the dist package turns into the same signed OTA package the build produced: the page checks the zip
against the SHA-256 recorded in the dist package. This is the same path a person takes through the published installer,
run on the build machine before anything is published. The zip can then be installed in recovery with `adb sideload`.
