# Releasing a Plugin on WordPress.org

The free toowl plugin is on https://wordpress.org/plugins/toowl/ and the Pro
edition is sold on Gumroad. Both ZIPs come from one source,
`node packages/_wordpress/build.mjs [optimizer|free|pro]`. The first submission
was rejected; these are the steps and rules that got the second one approved.

## The approach

1. **Build the free ZIP** and run the official **Plugin Check** plugin on a
   test site. Fix every error; explain any false positive in the submission.
2. **Submit** the ZIP at wordpress.org/plugins/developers/add/. The slug comes
   from the plugin name and can be changed only once, before review, by asking
   the reviewers. Then wait for the review email and answer from the same
   account.
3. **After approval** you get an SVN repository:
   `https://plugins.svn.wordpress.org/<slug>/` with `trunk/`, `tags/` and
   `assets/`. Install SVN (`brew install subversion` on a Mac).
4. **First upload:** check out the repo, copy the plugin files into `trunk/`,
   the banners, icons and screenshots into `assets/`, `svn add` everything, set
   `svn:mime-type image/png` on the images, and
   `svn ci -m "1.0.0" --username <wp.org user>` (the password is the SVN
   password from the wordpress.org profile, not the login one).
5. **Tag the release:** `svn cp ^/<slug>/trunk ^/<slug>/tags/1.0.0 -m "Tag
   1.0.0"`. `Stable tag` in `readme.txt` must match the tag name.
6. **Next version:** bump the version in the plugin header and `readme.txt`,
   commit `trunk`, copy it to a new tag. The directory listing updates within
   minutes.

Screenshots are `assets/screenshot-1.png`, `-2.png`…, captioned by the numbered
`== Screenshots ==` list in `readme.txt`. Banners are 772×250 and 1544×500,
icons 128×128 and 256×256.

## Gotchas
- **No trialware.** A free plugin may not contain locked features or license
  checks. The free edition ships only free tools and no license code at all; Pro
  is a separate plugin.
- **Guideline 18 sank the first version.** The reviewers did not accept the
  image optimizer in the free plugin, so it moved to Pro only.
- Credit links must be opt-in, and the plugin must be GPL-2.0-or-later.
- Plugin Check flags bundled React 19 as "inlined React DOM" because the bundle
  contains the string `react.element`. I left the code alone and explained it in
  the submission note instead of hiding the string.
- Pro cannot use the wordpress.org updater. It reads a small JSON file on my
  site to show an update notice; buyers download the new ZIP from their Gumroad
  library.
- A long `svn cp` command pasted into a terminal can arrive cut off and fail
  with "Not enough arguments". The `^/` short form avoids that.

## When to use it
WordPress.org is worth it for reach and trust when the free plugin is useful on
its own. It does not work as a demo for a paid product: anything that looks like
a locked feature gets rejected.
