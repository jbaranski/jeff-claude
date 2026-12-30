# Angular Setup

Install Node with `jeff-skill-install-nodejs`. The versions you remember are usually older than the newest, so look them up: the Node LTS major from `nvm version-remote --lts` and any package version from `npm view <package> version`. Angular is 22.3 or newer.

1. Run `npm install -g @angular/cli` to install or update the CLI globally. For an existing app, update it with `ng update @angular/core @angular/cli`, following https://angular.dev/update-guide.
2. Confirm with `ng version` that the CLI is the latest release.
3. Create the app:

   ```bash
   ng new <project-name> --style=tailwind --ssr=false --ai-config=claude-code --interactive=false
   ```

   - The current defaults already give you what these projects require — don't pass flags for them: zoneless (no `zone.js`), `OnPush` change detection, Vitest as the test runner, standalone components and the 2025 file-naming style (`user-profile.ts` / `UserProfile`).
   - `--style=tailwind` installs `tailwindcss` and `@tailwindcss/postcss`, writes `.postcssrc.json` and puts `@import 'tailwindcss';` in `src/styles.css` — nothing else to set up.
   - `--ai-config=claude-code` writes a `CLAUDE.md` with the Angular team's best practices for this version. Keep it, but delete two things that contradict these projects: the "Accessibility Requirements" section (accessibility is opt-in) and "Use the async pipe to handle observables" (use `toSignal()`).
   - Delete the generated `.prettierrc` (`printWidth: 100`): Prettier reads it before the `.prettierrc.yaml` that `jeff-skill-install-prettier` adds, so ours would be ignored.
   - Existing app without Tailwind: `ng add tailwindcss`. Existing app that still has `zone.js`: remove `provideZoneChangeDetection()`, remove `zone.js` and `zone.js/testing` from `polyfills` in both the `build` and `test` targets of `angular.json`, then `npm uninstall zone.js`.
   - Add `"build:prod": "ng build --configuration production"` to `package.json` scripts (the Netlify skill's Makefile uses it).

4. Generate code with the CLI (`ng generate component|service|guard|interceptor ...`) so names and files follow the current style guide.

5. Set up Netlify deployment using the `jeff-skill-angular-netlify` skill.

6. Create `.nvmrc` at the repo root (not inside the Angular project directory if it is a subproject) with the current Node LTS major version:

   ```
   <NODE_LTS>
   ```

7. Add an `engines` field to `package.json` and create `.npmrc` to enforce the Node version:

   In `package.json`, add (replacing `<NODE_LTS>` with the current LTS major version):

   ```json
   "engines": {
     "node": ">= <NODE_LTS>.0.0"
   }
   ```

   Create `.npmrc` in the same directory as `package.json` (npm does not traverse up beyond the package root):

   ```
   engine-strict=true
   ```

   With `engine-strict=true`, any `npm` command on the wrong Node version will error immediately instead of silently corrupting the lock file.

Then add formatting with `jeff-skill-install-prettier`.
