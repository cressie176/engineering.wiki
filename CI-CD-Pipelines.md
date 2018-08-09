## Continuous Integration
Continuous Integration is a solution for a hopefully bi-gone problem of integrating software in a Waterfall era. Developers worked independently for weeks or even months creating libraries which depended on each other according to specification documents. After development was complete, the applications had to be compiled, and surprise, surprise nothing worked. It took yet more weeks of painful effort to fix all the incompatibilities. Often when something is painful, you can reduce the pain, by doing it more frequently. This is what led to continuous integration. Early implementations were probably a combination of Makefiles and cron jobs. Automated testing made the process more robust. Eventually CI servers were developed. There are now many CI servers, but the fundamental steps of a good CI pipeline haven't changed.

1. Start with a clean environment
1. Get a known version of the source in a reproducible way
1. Build the artefacts
1. Test the artefacts
1. Version the artefacts
1. Publish the artefacts to a repository

Like with many things in software development, it is easy to get enamoured with tooling and over complicate this.

* Be suspicious of elaborate, multi-stage pipelines with checkpoints and gates. 
* Be conscious of the trade off between build speed and starting with a clean environment. 
* Minimise differences between your CI environment and local one to avoid server only build issues. 
* Take time to make build scripts short and extremely simple. 

## Continuous Deployment
Continuous deployment is an extension to continuous integration. It encourages small, frequent releases over big bang releases. Small releases are less is likely to go wrong and whey do easier to diagnose / fix (roll forward) or less painful to roll back.