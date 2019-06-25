To publish new releases

1. Check out a branch
1. Edit version in `package.json` 
1. Add an entry in `CHANGELOG.md`
1. Run `npm install` again to update package-lock.json
1. Open PR and merge into `master`
1. `git checkout master && git pull origin master`
1. Ensure `npm run build:demo` completes.
1. Make sure everything is 👌
1. Run the `release.ts` script via `npm run release`
1. Build and publish the demo app `npm run build:demo && npm run gh-pages`
1. Update all the official StackBlitz demos
1. Edit release on Github
