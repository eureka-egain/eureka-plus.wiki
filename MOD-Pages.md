This file lists the files where modifications have been made to playwright for extending or customizing functionality.

`.github/workflows/release.yml`
* Setup to run semantic-release when any push is made to release branch.

`release.config.js`
* Packages, versions and publishes releases triggered from release.yml.
* IMPORTANT: Update `repository` URL which is used by semantic release to access branches.

`package.json`
* Install dev dependencies: `npm i -D @semantic-release/changelog @semantic-release/exec @semantic-release/git @semantic-release/github @semantic-release/release-notes-generator semantic-release @semantic-release/commit-analyzer`.

`utils/update-package-version.js`
* Used to update the main package.json file with the next release version. This will then be propagated to all other sub-packages when the build runs.

`utils/workspace.js`
* Modify paths to packages as per eureka structure.
* IMPORTANT: Comment out the `child_process.execSync('npm i')` to avoid running npm install since the dependencies are not published yet.
* IMPORTANT: Comment out `die(`\n  ERROR: workspace is inconsistent!...` to avoid failing our custom build process.

`packages/playwright-core/src/server/codegen/javascript.ts`
* Add handling for placing the HAR file using dynamic path structure.

`packages/playwright-core/src/server/harBackend.ts`
* Skip HAR entries after they are called once.
* Normalize URL by excluding the dynamic timestamp URL parameter.

`packages/playwright-core/src/utils/isomorphic/urlMatch.ts`
* Remove support for GLOB patterns and only directly support RegExp

`packages/playwright-core/src/server/har/harRecorder.ts`
* Only store Fetch/XHR requests.

`packages/playwright-core/src/server/har/harTracer.ts`
* Add request resource type into the harEntry so we can use it to only store XHR requests later.

***
## Error Handling:
### E2BIG error due to large number of commits during first release
```js
 [
            "@semantic-release/release-notes-generator",
            {
                writerOpts: {
                    // Custom release notes template
                    mainTemplate: `
                        # Release Notes for Version {{version}}

                        ## Custom Message
                        This is a custom release note message for version {{version}}.

                        {{#each commits}}
                        - {{this.subject}}
                        {{/each}}
                    `,
                },
            },
        ],
```
