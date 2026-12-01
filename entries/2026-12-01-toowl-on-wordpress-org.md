# toowl Is on WordPress.org

The free toowl plugin is live at https://wordpress.org/plugins/toowl/: ten
light everyday tools (QR codes, prayer times, word counter, password generator
and more) as blocks and shortcodes. The first submission was rejected, so this
round was about fitting the directory's rules instead of fighting them.

- Split one source into separate free and Pro plugins. The free ZIP has no
  license code at all, because WordPress.org treats locked features as trialware
- **Moved the image optimizer out of the free plugin** after the reviewers
  rejected it under guideline 18; it is now a Pro feature
- Pro gets update notices from a JSON file on toowl.my.id, since it cannot use
  the wordpress.org updater
- Committed trunk to the plugin's SVN repository and tagged 1.0.0
- Claude Code did most of the build script and plugin code; I made the calls on
  what stays free, handled the review emails and ran the SVN release

**Lesson:** a store's rules are part of the product spec. Reading the guidelines
before the second submission would have saved me the first rejection.

**Next:** watch the first installs and support threads, then decide which free
tool to add in 1.1.
